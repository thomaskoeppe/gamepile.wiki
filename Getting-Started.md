Three ways to run GamePile, from fastest to most involved:

1. **[Docker Compose](#docker-compose-recommended)** — the published images, one command.
2. **[Worker-only](#worker-only-against-external-postgresql--redis)** — a worker against your own PostgreSQL and Redis.
3. **[Local development](#local-development)** — run from source with hot reload.

Kubernetes manifests live in [`deployment/k8s/`](https://github.com/thomaskoeppe/gamepile/tree/main/deployment/k8s); see **[Deployment & Operations](Deployment-and-Operations)**.

---

## Prerequisites

| Requirement       | Notes                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Docker Compose    | **v2.24 or newer** — the compose files use `service_completed_successfully` dependencies.         |
| Steam Web API key | 32-character hex key from [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey). |
| A hostname        | Can be `localhost:8080` for a local trial.                                                        |

For local development you also need **Node.js 22+**, plus a PostgreSQL 17 and Redis 7 you
can reach.

---

## Docker Compose (recommended)

### 1. Download the Compose file

```bash
curl -O https://raw.githubusercontent.com/thomaskoeppe/gamepile/main/deployment/docker/docker-compose.yml
```

### 2. Create `.env` next to it

Compose auto-loads `.env` from the directory containing the compose file, so keep the two
together.

```env
STEAM_API_KEY=<your-32-char-steam-api-key>
WEB_VAULT_TOKEN_SECRET=<random string, at least 32 chars>
DOMAIN=localhost:8080
```

Generate the vault secret with:

```bash
openssl rand -hex 32
```

Those three variables are all the bundled HTTP deployment needs. `WEB_APP_URL` defaults to
`http://${DOMAIN}` and `WEB_ALLOWED_ORIGINS` defaults to `DOMAIN`. `DATABASE_URL` and the
Redis connection are assembled by the compose file from the `POSTGRES_*` / `REDIS_*`
variables, which have defaults you should override in production:

```env
POSTGRES_USER=gamepile          # default: gamepile
POSTGRES_PASSWORD=changeme      # default: gamepile_secret  ← change this
POSTGRES_DB=gamepile            # default: gamepile
REDIS_PASSWORD=changeme         # default: redis_secret     ← change this
```

Terminating TLS elsewhere, or serving from a different public URL? Set both explicitly:

```env
WEB_APP_URL=https://gamepile.example.com
WEB_ALLOWED_ORIGINS=gamepile.example.com
```

`WEB_APP_URL` must match exactly what the browser sends in the `Origin` header — it is
both the OpenID return URL and the Server Action origin check.

### 3. Pull and start

```bash
docker compose pull
docker compose up -d
```

The app is at **http://localhost:8080** (or your `DOMAIN`).

### What happens on first boot

```mermaid
flowchart LR
    PG[postgres<br/>healthy] --> MIG[migrate<br/>runs, exits 0]
    RD[redis<br/>healthy] --> MIG
    MIG --> WEB[web]
    MIG --> WRK[worker]
    WRK --> SYNC[initial Steam<br/>catalog sync queued]
```

- PostgreSQL and Redis start and pass their health checks.
- The `migrate` container applies every pending SQL migration and exits.
- `web` and `worker` start only after migrations complete successfully
  (`depends_on: migrate: service_completed_successfully`).
- The worker queues an initial `SYNC_STEAM_GAMES` job on first startup.
- `caddy` fronts everything on port 8080.

You never run a migration command by hand.

> **Note** The worker deliberately waits `WORKER_STARTUP_DELAY_MS` (default **5 minutes**)
> before it begins processing, giving the web service room to come up first. A freshly
> started stack that looks idle for a few minutes is behaving correctly — lower the value
> if you are impatient in development.

---

## First login and admin assignment

**The first account created on the platform automatically becomes the admin.** This is
decided atomically inside the Steam OpenID callback transaction: if the user count is
exactly `1` immediately after the account is created, the role is promoted to `ADMIN` in
that same transaction.

1. Open `http://<your-domain>` and click **Sign in with Steam**.
2. Steam authenticates you and redirects back to `/api/auth/callback`.
3. Your account is created, a Steam library import is queued, and you land on your library.
4. As the first user you have the **Admin Panel** at `/admin`.

Everyone after you signs up as `USER`. Promote them from `/admin/users`.

### Registration modes

Signup is open by default. Two admin settings control it:

| Scenario                 | `ALLOW_USER_SIGNUP` | `ALLOW_INVITE_CODE_GENERATION` |
| ------------------------ | ------------------- | ------------------------------ |
| Anyone can register      | `true` (default)    | any                            |
| Registration closed      | `false`             | `false`                        |
| Invite-only registration | `false`             | `true`                         |

In invite-only mode the admin generates codes at `/admin/invite-codes`. A new user
registers by appending the code to the sign-in URL:

```
https://gamepile.example.com/api/auth/signin?invite_code=<code>
```

Codes can carry an expiry and a maximum number of uses; both are checked inside the same
transaction that creates the user, so a code cannot be over-redeemed by concurrent
signups.

---

## Worker-only against external PostgreSQL + Redis

Use `docker-compose.worker.remote.yml` when the database and Redis are already managed
elsewhere and you only want to run the job processor.

```env
DATABASE_URL=postgresql://user:password@db.example.com:5432/gamepile?schema=public
REDIS_HOST=redis.example.com
REDIS_PORT=6379
REDIS_PASSWORD=<your-redis-password>
STEAM_API_KEY=<your-32-char-steam-api-key>
```

```bash
docker compose -f docker-compose.worker.remote.yml up -d
```

Two one-shot readiness services gate the worker's start until:

1. PostgreSQL accepts connections,
2. the `schema_migrations` table exists, and
3. Redis answers `PING`.

---

## Local development

```bash
# 1. Install dependencies (npm workspaces — run at the repo root)
npm install

# 2. Configure environment
cp .env.example .env
#    At minimum set DATABASE_URL, REDIS_HOST and STEAM_API_KEY

# 3. Generate both Prisma clients (web + worker)
npm run db:generate

# 4. Apply migrations
npm run db:migrate:dev

# 5. Run web and worker together
npm run dev
```

Individually:

```bash
npm run dev:web      # Next.js dev server on :3000
npm run dev:worker   # BullMQ worker with tsx hot reload
```

To build the images from source instead of pulling them:

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml up --build
```

See **[Development](Development)** for the full script reference and coding conventions.

---

## Verifying the install

| Check               | Command / URL                          | Expected                                   |
| ------------------- | -------------------------------------- | ------------------------------------------ |
| Process is alive    | `curl localhost:8080/api/v1/heartbeat` | `{"message":"Heartbeat OK","version":"…"}` |
| Dependencies are up | `curl localhost:8080/api/health/ready` | `200` — `503` names the failing dependency |
| Migrations applied  | `docker compose logs migrate`          | migration list, exit 0                     |
| Worker is consuming | `docker compose logs -f worker`        | queue status lines every 2 minutes         |
| Catalog syncing     | `/admin/jobs`                          | a `SYNC_STEAM_GAMES` job, progressing      |

---

## Next steps

- Tune anything: **[Configuration](Configuration)**
- Understand what the worker is doing: **[Background Jobs](Background-Jobs)**
- Point traces and logs somewhere: **[Observability](Observability)**
- Plan for upgrades and backups: **[Deployment & Operations](Deployment-and-Operations)**