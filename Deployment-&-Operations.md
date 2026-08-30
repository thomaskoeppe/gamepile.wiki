Running GamePile in production: images, deployment layouts, upgrades, backups, rollback,
scaling and health checks.

---

## Images

Three images, published to GHCR on every release:

| Image                                   | Role                            |
| --------------------------------------- | ------------------------------- |
| `ghcr.io/thomaskoeppe/gamepile/web`     | Next.js app (standalone output) |
| `ghcr.io/thomaskoeppe/gamepile/worker`  | BullMQ job processor            |
| `ghcr.io/thomaskoeppe/gamepile/migrate` | One-shot SQL migration runner   |

Tags:

| Tag      | Meaning                                       |
| -------- | --------------------------------------------- |
| `2.4.0`  | Exact release — **use this in production**    |
| `2.4`    | Latest patch of a minor — auto-receives fixes |
| `latest` | Newest release                                |
| `<sha>`  | Exact commit build                            |

> **Always run the same tag for all three.** They are built from one commit and share
> schema expectations.

---

## Releases

semantic-release on `main` with Conventional Commits:

- `fix:` / `perf:` / `refactor:` / `revert:` → **patch**
- `feat:` → **minor**
- `BREAKING CHANGE:` → **major**

Each release produces a git tag, a `CHANGELOG.md` entry and a GitHub Release, which in turn
triggers the Docker publish workflow.

---

## Docker Compose

### Two layouts

| Layout         | Files                                                       | `.env` handling                       |
| -------------- | ----------------------------------------------------------- | ------------------------------------- |
| **Standalone** | `docker-compose.yml` + `.env` in the same directory         | Auto-loaded by Compose                |
| **Repo**       | `deployment/docker/docker-compose.yml`, `.env` at repo root | **Must** pass `--env-file ../../.env` |

Compose does not auto-load a `.env` outside the compose file's own directory. If variables
silently fall back to defaults, or you see `WARN The "X" variable is not set`, that is
almost always why. `upgrade.sh` and `backup.sh` detect the right `.env` and pass it for you.

The compose file pins the project name (`name: gamepile`), so containers, networks and
volumes get stable names (`gamepile_postgres_data`, …) regardless of the working directory.

### Never hand-edit the compose file

It ships as part of each release and an upgrade may replace it. Put local changes in a
`docker-compose.override.yml` beside it — Compose merges it automatically and upgrades
leave it alone:

```yaml
# docker-compose.override.yml
services:
  worker:
    environment:
      WORKER_DETAILS_CONCURRENCY: "10"
      WORKER_STEAM_RATE_LIMIT_SCOPE: "distributed"
```

Refresh the base file after a release, and validate before using it:

```bash
curl -o docker-compose.yml https://raw.githubusercontent.com/thomaskoeppe/gamepile/v2.4.0/deployment/docker/docker-compose.yml
docker compose config -q
```

### Pin a version

```dotenv
GAMEPILE_VERSION="2.4.0"
```

Pinning makes upgrades deliberate — edit `.env`, run `./upgrade.sh` — and
`docker compose config --images` shows exactly what would run before anything is recreated.

---

## Upgrading

### The script

```bash
cd deployment/docker
./upgrade.sh                    # to GAMEPILE_VERSION from .env (or latest)
./upgrade.sh --version 2.4.0    # to a specific release
```

It performs the safe order automatically:

```mermaid
flowchart TB
    A[pg_dump → ./backups/] --> B[pull migrate, web, worker]
    B --> C[run migrate<br/>old version still serving]
    C -->|migration failed| X[abort — deployment untouched]
    C -->|ok| D[recreate web, worker, caddy]
    D --> E[verify: compose ps + heartbeat version]
```

`--skip-backup` is there for externally managed databases; the script also detects the
absence of the bundled Postgres container and skips its built-in backup step by itself.

Verify afterwards:

```bash
curl http://<host>:8080/api/v1/heartbeat
# {"message":"Heartbeat OK","version":"2.4.0"}
```

### Manually

```bash
cd deployment/docker
docker compose --env-file ../../.env exec -T postgres \
  sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB"' | gzip > backups/pre-upgrade.sql.gz

GAMEPILE_VERSION=2.4.0 docker compose --env-file ../../.env pull migrate web worker
GAMEPILE_VERSION=2.4.0 docker compose --env-file ../../.env run --rm migrate
GAMEPILE_VERSION=2.4.0 docker compose --env-file ../../.env up -d --remove-orphans web worker caddy
```

(In the standalone layout, drop `--env-file`.)

---

## Migrations

Plain SQL files in `packages/web/prisma/migrations/`, applied by
`packages/migrate/run-sql-migrations.mjs`:

- applied files are tracked in `schema_migrations` with a **SHA-256 checksum** each;
- each migration runs in **one transaction** — a failure rolls back cleanly and leaves the
  schema at the previous version;
- a **PostgreSQL advisory lock** guarantees a single migrate process at a time, even if
  several containers start together;
- databases created with Prisma's own `_prisma_migrations` history are bootstrapped on
  first run;
- **forward-only** — there are no down-migrations.

Re-running the migrate step is always safe and idempotent. App containers gate on it:
Compose uses `depends_on: migrate: service_completed_successfully`; Kubernetes runs the
migration Job before the rollouts.

---

## Backups

`deployment/docker/backup.sh` produces the same gzipped `pg_dump` as the upgrade script and
is cron-friendly:

```bash
0 4 * * * /opt/gamepile/deployment/docker/backup.sh --retention-days 14
```

Restore into a fresh database:

```bash
gunzip -c backups/gamepile-<timestamp>.sql.gz \
  | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

For an **external database**, use your provider's tooling or `pg_dump` against
`DATABASE_URL`.

> **Back up `.env` and the compose files alongside the SQL dumps.** Together they are
> enough to rebuild the stack on new hardware. Note especially that losing
> `WEB_VAULT_TOKEN_SECRET` invalidates every active vault session — the vaults themselves
> survive, since their key material is in the database, but everyone must unlock again.

---

## Rollback

Two cases, and they differ sharply:

**The release shipped no migration.** Check the release notes or the
`packages/web/prisma/migrations/` diff. Set `GAMEPILE_VERSION` back and
`docker compose up -d web worker caddy`. The schema is unchanged, so the old images run
fine.

**The release shipped a migration.** Images can still be rolled back _if_ the schema change
was backwards-compatible — additive columns and tables usually are, since old code simply
ignores them. If the old version genuinely cannot run against the new schema, restore the
pre-upgrade backup first:

```bash
cd deployment/docker
docker compose stop web worker
gunzip -c backups/gamepile-<timestamp>.sql.gz \
  | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
GAMEPILE_VERSION=<previous> docker compose up -d web worker caddy
```

> Restoring discards everything written after the dump was taken. That is the price of a
> schema rollback — prefer a forward fix where possible.

---

## Kubernetes

Manifests in [`deployment/k8s/`](https://github.com/thomaskoeppe/gamepile/tree/main/deployment/k8s). Non-sensitive settings go in `configmap.yaml` (`gamepile-config`), secrets in
`secrets.yaml` (`gamepile-secrets`), one workload per file. The ingress is written for
Traefik.

### Rollout order

```bash
kubectl apply -f deployment/k8s/namespace.yaml
kubectl apply -f deployment/k8s/configmap.yaml -f deployment/k8s/secrets.yaml
kubectl apply -f deployment/k8s/postgres-service.yaml -f deployment/k8s/postgres.yaml
kubectl apply -f deployment/k8s/redis-service.yaml -f deployment/k8s/redis.yaml
kubectl apply -f deployment/k8s/migrate-job.yaml
kubectl apply -f deployment/k8s/web-service.yaml -f deployment/k8s/deployment.yaml
kubectl apply -f deployment/k8s/worker-deployment.yaml
kubectl apply -f deployment/k8s/ingress.yaml
```

The order matters: PostgreSQL and Redis first, then migrations, then the app — `web` and
`worker` pods carry init containers that wait for migration state.

### Checks after deploy

```bash
kubectl -n gamepile get pods
kubectl -n gamepile get job sql-migrate
kubectl -n gamepile logs job/sql-migrate
kubectl -n gamepile get ingress
```

### Upgrading

1. Take a backup.
2. Update image tags in `migrate-job.yaml`, `deployment.yaml` and `worker-deployment.yaml`
   — pin a release, not `latest`.
3. Re-run the migration job — **Jobs are immutable, so delete and re-apply**:

   ```bash
   kubectl -n gamepile delete job sql-migrate --ignore-not-found
   kubectl -n gamepile apply -f deployment/k8s/migrate-job.yaml
   kubectl -n gamepile wait --for=condition=complete --timeout=300s job/sql-migrate
   ```

4. Roll out `deployment.yaml` and `worker-deployment.yaml`.

Re-running the migration job with nothing pending is expected and safe — applied
migrations are tracked in `schema_migrations` and skipped.

---

## Health checks

| Endpoint            | Use           | Behaviour                                                                                                          |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------ |
| `/api/v1/heartbeat` | **liveness**  | Process is accepting connections; also reports the running version.                                                |
| `/api/health/ready` | **readiness** | Exercises PostgreSQL (`SELECT 1`) and Redis (`PING`) under a 3 s timeout each. `503` names the failing dependency. |

Both bypass the middleware entirely — no rate limit, no session check, no redirect.

App settings falling back to defaults is reported in the readiness body but does **not**
fail readiness: the app still serves, so it is degraded rather than down.

---

## Scaling

**Web** scales horizontally without ceremony — sessions live in PostgreSQL, rate-limit
counters in Redis. Put replicas behind your proxy.

**Worker** scales too, but read this first:

| Concern              | What to do                                                                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Steam rate limiting  | Set `WORKER_STEAM_RATE_LIMIT_SCOPE=distributed`. With `local`, each replica keeps its own counter and the effective request rate multiplies. |
| Scheduler config     | Use identical cron values on every replica, or you get a mismatch warning and last-writer-wins.                                              |
| Stale-job recovery   | Already coordinated by a Redis lock — only one replica recovers at a time.                                                                   |
| Per-queue throughput | Tune `WORKER_JOBS_CONCURRENCY`, `WORKER_DETAILS_CONCURRENCY`, `WORKER_ACHIEVEMENTS_CONCURRENCY`.                                             |

**PostgreSQL and Redis** are single instances in the bundled stack. For a serious
deployment, point `DATABASE_URL` and `REDIS_*` at managed services and use
`docker-compose.worker.remote.yml` for worker-only nodes.

---

## Security checklist

- [ ] `POSTGRES_PASSWORD` and `REDIS_PASSWORD` changed from their defaults
- [ ] `WEB_VAULT_TOKEN_SECRET` is ≥ 32 random characters (`openssl rand -hex 32`)
- [ ] `NODE_ENV=production` — this is what makes session cookies `secure`
- [ ] TLS terminated, with `WEB_APP_URL` on `https://`
- [ ] `WEB_ALLOWED_ORIGINS` lists exactly the hostnames you serve
- [ ] `GAMEPILE_VERSION` pinned to an exact release
- [ ] Backups scheduled **and a restore tested**
- [ ] Registration mode deliberate (`ALLOW_USER_SIGNUP` / invite codes)
- [ ] PostgreSQL and Redis not exposed to the public internet
- [ ] Admin accounts reviewed at `/admin/users`

---

## Operational runbook

| Task                      | How                                                                       |
| ------------------------- | ------------------------------------------------------------------------- |
| Check the running version | `curl <host>/api/v1/heartbeat`                                            |
| Check dependencies        | `curl <host>/api/health/ready`                                            |
| Tail logs                 | `docker compose logs -f web worker`                                       |
| Inspect the queues        | Worker logs a queue status line every 2 minutes                           |
| See job state             | `/admin/jobs`                                                             |
| Force a catalog sync      | `/admin/jobs` → invoke `SYNC_STEAM_GAMES`                                 |
| Cancel a runaway job      | `/admin/jobs` → cancel (sets the Redis cancel flag)                       |
| Change a feature flag     | `/admin/configuration` — immediate, no restart                            |
| Rotate the vault secret   | Change `WEB_VAULT_TOKEN_SECRET`, restart web — **all vault sessions end** |
| Emergency stop            | `docker compose stop worker` — the web app keeps serving                  |

---

## Related pages

- **[Getting Started](Getting-Started)** — first install
- **[Configuration](Configuration)** — every variable
- **[Observability](Observability)** — traces and logs
- **[Troubleshooting](Troubleshooting)** — when something is wrong
- **[Background Jobs](Background-Jobs)** — what the worker is doing