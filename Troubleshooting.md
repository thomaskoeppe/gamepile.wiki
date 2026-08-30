Symptoms, causes and fixes, grouped by where they show up. Start with the two probes:

```bash
curl <host>/api/v1/heartbeat     # process alive + running version
curl <host>/api/health/ready     # dependencies; 503 names the failing one
```

---

## Startup

### The stack comes up but nothing syncs for ~5 minutes

**Expected.** `WORKER_STARTUP_DELAY_MS` defaults to 300 000 ms so the worker waits for web
and migrate to settle. Set it to `0` in development.

### A container exits immediately with a variable error

The Zod environment schema rejected something. The message names the variable and the
constraint. Common causes:

- `WEB_VAULT_TOKEN_SECRET` shorter than 32 characters;
- `STEAM_API_KEY` not a 32-character hex string;
- `DATABASE_URL` missing when using `docker-compose.worker.remote.yml`.

### `WARN The "X" variable is not set` / defaults appear silently

Compose did not pick up your `.env`. It auto-loads `.env` only from the compose file's own
directory. In the repo layout, pass it explicitly:

```bash
docker compose --env-file ../../.env up -d
```

`upgrade.sh` and `backup.sh` handle this for you.

### `migrate` fails and web/worker never start

By design — `depends_on: service_completed_successfully`. Read the failure:

```bash
docker compose logs migrate
```

Each migration runs in a transaction, so a failure leaves the schema at the previous
version. Fix the cause (usually connectivity or permissions) and re-run; applied migrations
are checksummed in `schema_migrations` and skipped.

### Two migrate containers started at once

Fine. A PostgreSQL advisory lock serialises them; the second waits and then finds nothing
to do.

---

## Authentication

### "Sign in with Steam" returns `?error=verification_failed`

Steam rejected the OpenID replay. Almost always a `WEB_APP_URL` mismatch: the `return_to`
URL must be the URL the browser actually used, including scheme and port. Behind a TLS
proxy, `WEB_APP_URL` must be the `https://` public URL, not the internal one.

### `?error=profile_fetch_failed`

The Steam Web API call failed. Check `STEAM_API_KEY`, and that the container has outbound
access to `api.steampowered.com`.

### `?error=no_invite_code` / `invite_codes_disabled` / `invalid_invite_code`

Registration is closed. See **[Getting Started](Getting-Started#registration-modes)**:

- `invite_codes_disabled` — signup off and invite codes off; nobody can register.
- `no_invite_code` — invite-only mode, no `?invite_code=` supplied.
- `invalid_invite_code` — unknown, expired, or all uses consumed.

### Server Actions fail with an origin error

`WEB_APP_URL` must match the browser's `Origin` header exactly. Serving from several
hostnames? List them all in `WEB_ALLOWED_ORIGINS`.

### Everyone is logged out after a deploy

Only if you changed `WEB_SESSION_COOKIE_NAME`. Session rows survive restarts; the cookie
name is what finds them.

### No admin account exists

The admin is whoever registered **first**. If that account was deleted, promote someone
directly:

```sql
UPDATE "User" SET role = 'ADMIN' WHERE "steamId" = '<steam id>';
```

---

## Vaults

### "Too many failed attempts. Try again in N minute(s)."

The lockout, keyed per user **and** per vault. Defaults: 3 attempts, 5 minutes. Adjust with
`VAULT_BLOCK_AFTER_ATTEMPTS` / `VAULT_BLOCK_DURATION_SECONDS`, or clear the Redis key
`vault-lockout:<userId>:<vaultId>`.

### Every vault asks for its passphrase again

`WEB_VAULT_TOKEN_SECRET` changed — every signed access cookie is now invalid. The vaults
themselves are fine; their key material lives in the database. Users just unlock again.

### "Vault not found" for a vault that exists

Ownership and membership are checked in the same query, so a non-member gets "not found"
rather than a permission error — the vault's existence is not disclosed. Confirm the caller
is the owner or has a `KeyVaultUser` row.

### A passphrase is lost

Use the recovery key shown at vault creation. Without either, the ciphertext cannot be
decrypted by anyone — including administrators. That is the design.

### "This key has already been claimed."

Two people raced for the same key. Redemption is a conditional update on
`redeemed = false`; whoever lost gets this message. Working as intended.

### Sharing is unavailable

Check `DISABLE_VAULT_SHARING` at `/admin/configuration`, and that the sharer is the owner
or has `canShare`.

---

## Jobs and syncing

### A job is stuck in `ACTIVE`

The worker processing it died. Recovery reclaims jobs that have been `ACTIVE` longer than
`WORKER_STALE_ACTIVE_RECOVERY_DELAY_MS` (default 30 min) and are absent from BullMQ's
active set, resetting them to `QUEUED`. Restart the worker to trigger a recovery pass
sooner.

### Lots of `PARTIALLY_COMPLETED` jobs

The parent finished; some children failed. Inspect `FailedChildJob` — or the job detail
page — for the `appId` and error. Usually delisted apps or Steam rate limiting. Not
inherently a problem.

### Steam `429` / `403` in the worker logs

Rate limiting. Either lower `WORKER_STEAM_RATE_LIMIT_MAX` / raise
`WORKER_STEAM_RATE_LIMIT_MIN_INTERVAL_MS`, or — if you run more than one worker — set
`WORKER_STEAM_RATE_LIMIT_SCOPE=distributed`. With `local`, every replica keeps its own
counter and the effective rate multiplies by the replica count.

### The catalog sync never starts

Check `STEAM_API_KEY`, that Redis is reachable, and that the startup delay has elapsed. On
a first ever boot the worker queues an initial sync itself; otherwise trigger one from
`/admin/jobs`.

### A cron change had no effect

Restart the worker — schedulers are registered at startup. Look for a scheduler-config
mismatch warning; replicas must agree on cron values.

### "A library sync is already queued or running."

One sync per user at a time, by design.

### "You can resync again in N minutes."

The `LIBRARY_MANUAL_RESYNC_COOLDOWN_MINUTES` window (default 60) after the last
**successful** import. A failed import starts no cooldown, so retrying after an error works
immediately.

### Games appear without art or descriptions

They are stubs. A detail-fetch child job has not run yet — expected right after an import
of a large library, since detail fetching is rate limited. Watch the `gamepile.game-details`
queue depth in the worker's status log.

---

## Performance

### Slow query warnings

`PRISMA_LOG_QUERIES` (default `true`) logs queries over 500 ms. Check that migrations
applied cleanly — a missing GIN index on `Game.search_vector` will make search crawl.

### The library table stutters while scrolling

Raise `UI_GAME_LIBRARY_PRERENDERED_ROWS` (default 2) at `/admin/configuration`. More
pre-rendered rows means fewer visible gaps and more DOM nodes.

### The worker cannot keep up

Raise `WORKER_JOBS_CONCURRENCY` and `WORKER_DETAILS_CONCURRENCY`, or add replicas — and
switch the Steam rate limiter to `distributed` when you do.

### High database connection usage

Something is constructing `PrismaClient` directly instead of importing the singleton. That
is a hard-rule violation; grep for `new PrismaClient`.

---

## SSE and real-time

### Progress bars never update

1. Behind nginx? The route sets `X-Accel-Buffering: no`, but a proxy that strips it will
   buffer the stream. Disable proxy buffering for `/api/**/stream`.
2. Streams close themselves after 30 minutes — the client should reconnect.
3. The user stream filters on `userId`; you cannot watch someone else's job.

### A stream closed and nothing reconnects

Check for a terminal job status — the stream ends deliberately when a job completes,
fails, or is cancelled.

---

## Observability

### Nothing arrives at the collector

1. Is the endpoint reachable from **inside** the container?
   `docker compose exec web sh -c 'curl -v $OTEL_EXPORTER_OTLP_ENDPOINT'`
2. Check `OTEL_EXPORTER_OTLP_HEADERS` for stray spaces or quotes.
3. `OTEL_LOG_LEVEL=debug` for SDK detail.
4. The logs exporter appends `/v1/logs` to the base endpoint — do not include it yourself.
5. The **worker** defaults to `http://localhost:4318`; configuring only web leaves the
   worker pointed at a local collector.

### Log files are not written

`LOG_FILE_ENABLED=true` and `LOG_FILE_DIR` writable by uid **1001** (the container user).

### "App settings read before load completed — serving defaults"

The settings store had not finished loading. Harmless once, at startup. Persistent means
the database is unreachable — check `/api/health/ready`, whose body reports settings status
separately (and deliberately does not fail readiness for it).

---

## Development

### `Cannot find module '@/prisma/generated/...'`

Run `npm run db:generate`. Both clients are generated; both are gitignored.

### Type errors after a schema change

Regenerate, then typecheck:

```bash
npm run db:generate && npm run typecheck
```

### Tests fail with Redis connection errors

`test/setup.ts` mocks `ioredis` globally. A suite that imports a module constructing its own
client before the mock applies will break — check the import order and mock Prisma per suite.

### `server-only` throws in a test

The Vitest config aliases `server-only` to a no-op stub. If a new entry point is added
outside the existing aliases, extend `resolve.alias`.

### CI fails on format but the code looks fine

`npm run format:check` is a gate. Run `npm run format` and commit.

### knip reports unused files but CI passes

Deliberate. The knip step is `continue-on-error` while a pre-existing backlog is worked
down; it is reported, not enforced.

---

## Still stuck?

1. Raise the verbosity: `LOG_LEVEL=debug`.
2. Grab the `x-request-id` from the failing response and grep the logs for it — it
   correlates the whole request.
3. Check `/admin/jobs` for background failures.
4. Check `/api/health/ready` for dependency state.
5. Search or open an issue: <https://github.com/thomaskoeppe/gamepile/issues>

Include the version from `/api/v1/heartbeat`, the relevant logs, and your deployment layout
(Compose standalone, Compose repo layout, worker-remote, or Kubernetes).