Everything is configured through **environment variables** (deployment-time) and
**App Settings** (runtime, from the admin panel).

Both packages validate their environment at startup with a Zod schema —
`packages/web/env.ts` and `packages/worker/src/lib/env.ts`. A missing or invalid required
variable exits the process with an error naming exactly what is wrong, rather than failing
later in a request.

> **Hard rule for contributors** Every new environment variable must be added to the Zod
> schema with a `.describe()` string. Undeclared variables are not read.

**Contents**

- [Web environment variables](#web-environment-variables)
- [Worker environment variables](#worker-environment-variables)
- [Logging variables](#logging-variables-web--worker)
- [Docker Compose variables](#docker-compose-variables)
- [App Settings](#app-settings-runtime-feature-flags)

---

## Web environment variables

### Required

| Variable                 | Type                 | Description                                                                                                                                                                      |
| ------------------------ | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `STEAM_API_KEY`          | 32-char hex          | Steam Web API key from [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey). Used for profile lookups and owned-game fetches.                                  |
| `WEB_VAULT_TOKEN_SECRET` | string, min 32 chars | HMAC secret signing per-vault access cookies. Changing it invalidates every active vault session. `openssl rand -hex 32`.                                                        |
| `DOMAIN`                 | hostname             | Public hostname, no protocol or path (`gamepile.example.com`, `localhost:8080`). The full compose file derives `WEB_APP_URL` and `WEB_ALLOWED_ORIGINS` from it.                  |
| `WEB_APP_URL`            | URL                  | Full public URL including protocol. OpenID return URL **and** Server Action origin — must match the browser's `Origin` header exactly. The full compose file supplies a default. |

With the full `docker-compose.yml`, `DATABASE_URL` is assembled from the `POSTGRES_*`
variables. With `docker-compose.worker.remote.yml` you must set it explicitly.

### Optional — application

| Variable                    | Type                              | Default       | Description                                                                              |
| --------------------------- | --------------------------------- | ------------- | ---------------------------------------------------------------------------------------- |
| `WEB_ALLOWED_ORIGINS`       | comma-separated hostnames         | —             | Extra hostnames permitted to submit Server Actions (multi-domain or CDN setups).         |
| `WEB_SESSION_COOKIE_NAME`   | string                            | `__session`   | Name of the authentication session cookie.                                               |
| `WEB_SESSION_DURATION_DAYS` | integer 1–365                     | `7`           | Days a session stays valid without activity.                                             |
| `DATABASE_URL`              | PostgreSQL URL                    | —             | `postgresql://user:password@host:5432/db?schema=public`                                  |
| `REDIS_HOST`                | string                            | `localhost`   | Redis host.                                                                              |
| `REDIS_PORT`                | integer                           | `6379`        | Redis port.                                                                              |
| `REDIS_PASSWORD`            | string                            | —             | Redis password; empty for an unauthenticated local Redis.                                |
| `REDIS_USERNAME`            | string                            | —             | Redis ACL username, if required.                                                         |
| `PRISMA_LOG_QUERIES`        | `true` \| `false`                 | `true`        | Prisma query-event logging for slow queries (>500 ms).                                   |
| `NODE_ENV`                  | `development`/`production`/`test` | `development` | Controls the Prisma singleton and cookie security flags. Use `production` when deployed. |

### Optional — observability

Omit them all and OTLP export is simply disabled.

| Variable                             | Type                          | Default         | Description                                                 |
| ------------------------------------ | ----------------------------- | --------------- | ----------------------------------------------------------- |
| `OTEL_EXPORTER_OTLP_ENDPOINT`        | URL                           | —               | Base OTLP endpoint; the logs exporter appends `/v1/logs`.   |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | URL                           | —               | Explicit traces endpoint; falls back to the base endpoint.  |
| `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL` | `http/protobuf` \| `grpc`     | `http/protobuf` | Wire protocol for traces.                                   |
| `OTEL_EXPORTER_OTLP_HEADERS`         | comma-separated `key=value`   | —               | Headers on every export — this is where auth tokens go.     |
| `OTEL_LOG_LEVEL`                     | `debug`/`info`/`warn`/`error` | `info`          | Verbosity of the OTel SDK's own logging.                    |
| `NEXT_OTEL_VERBOSE`                  | `0` \| `1`                    | `0`             | Verbose OTel output from the Next.js instrumentation layer. |

---

## Worker environment variables

### Required

| Variable        | Type           | Description                                                   |
| --------------- | -------------- | ------------------------------------------------------------- |
| `DATABASE_URL`  | PostgreSQL URL | Same format as web.                                           |
| `STEAM_API_KEY` | 32-char hex    | Used directly for catalog, library and achievement API calls. |
| `REDIS_HOST`    | string         | Redis host.                                                   |
| `REDIS_PORT`    | integer        | Redis port.                                                   |

### Optional — connection

| Variable             | Type              | Default       | Description                        |
| -------------------- | ----------------- | ------------- | ---------------------------------- |
| `REDIS_PASSWORD`     | string            | —             | Redis password.                    |
| `REDIS_USERNAME`     | string            | —             | Redis ACL username.                |
| `PRISMA_LOG_QUERIES` | `true` \| `false` | `true`        | Slow-query event logging.          |
| `NODE_ENV`           | enum              | `development` | Set to `production` when deployed. |

### Optional — concurrency and batching

| Variable                                 | Type         | Default              | Description                                                                                           |
| ---------------------------------------- | ------------ | -------------------- | ----------------------------------------------------------------------------------------------------- |
| `WORKER_JOBS_CONCURRENCY`                | integer      | `3`                  | Parallel jobs from the main `gamepile.jobs` queue. Each can fan out many children.                    |
| `WORKER_DETAILS_CONCURRENCY`             | integer      | `3`                  | Parallel batches from `gamepile.game-details`.                                                        |
| `WORKER_DETAILS_BATCH_SIZE`              | integer 1–50 | `50`                 | Apps per game-details child batch.                                                                    |
| `WORKER_ACHIEVEMENTS_CONCURRENCY`        | integer      | `1`                  | Parallel batches from `gamepile.achievements`.                                                        |
| `WORKER_ACHIEVEMENTS_BATCH_SIZE`         | integer 1–50 | `10`                 | Apps per achievements child batch.                                                                    |
| `WORKER_STARTUP_DELAY_MS`                | ms           | `300000` (5 min)     | Delay before processing begins, so web/migrate settle first. Lower it in development.                 |
| `WORKER_STALE_ACTIVE_RECOVERY_DELAY_MS`  | ms           | `1800000` (30 min)   | How long a job may sit in `ACTIVE` before recovery reclaims it.                                       |
| `WORKER_ACTIVE_RECOVERY_LOCK_TTL_MS`     | ms           | `60000` (1 min)      | TTL of the Redis lock held during stale-job recovery.                                                 |
| `WORKER_IMPORT_USER_LIBRARY_INTERVAL_MS` | ms           | `604800000` (7 days) | Fallback re-import interval, used when the `LIBRARY_AUTO_RESYNC_INTERVAL_HOURS` app setting is unset. |

### Optional — scheduled jobs

| Variable                            | Type | Default     | Description                                            |
| ----------------------------------- | ---- | ----------- | ------------------------------------------------------ |
| `WORKER_SYNC_STEAM_GAMES_CRON`      | cron | `0 3 * * 0` | Full Steam catalog sync — 03:00 every Sunday.          |
| `WORKER_SYNC_STEAM_TAGS_CRON`       | cron | `0 2 * * 0` | Steam tag lookup-table sync — 02:00 every Sunday.      |
| `WORKER_SYNC_STEAM_CATEGORIES_CRON` | cron | `0 2 * * 0` | Steam category lookup-table sync — 02:00 every Sunday. |
| `WORKER_REFRESH_GAME_DETAILS_CRON`  | cron | `0 0 * * *` | Refresh stale game details — daily at midnight.        |
| `WORKER_GAME_DETAILS_REFRESH_DAYS`  | int  | `30`        | A game's details are stale after this many days.       |

The daily internal housekeeping task runs on a fixed `0 0 * * *` schedule and is not
configurable.

> **Changing a cron** The worker stores the active scheduler configuration in Redis
> (`gamepile:worker:scheduler-config:v2`). Change a value and restart: the new schedule is
> applied and a mismatch across replicas is logged as a warning. All replicas must use the
> same cron values.

### Optional — Steam API rate limiting

Conservative defaults that keep you well inside Steam's limits.

| Variable                                  | Type                     | Default          | Description                                                                                              |
| ----------------------------------------- | ------------------------ | ---------------- | -------------------------------------------------------------------------------------------------------- |
| `WORKER_STEAM_RATE_LIMIT_MAX`             | integer                  | `200`            | Maximum requests per window.                                                                             |
| `WORKER_STEAM_RATE_LIMIT_WINDOW_MS`       | ms                       | `300000` (5 min) | Rolling window for the counter.                                                                          |
| `WORKER_STEAM_RATE_LIMIT_MIN_INTERVAL_MS` | ms                       | `1100`           | Minimum gap between calls, independent of the window.                                                    |
| `WORKER_STEAM_RATE_LIMIT_SCOPE`           | `local` \| `distributed` | `local`          | `distributed` shares the counter in Redis across replicas. Use it whenever you run more than one worker. |

### Optional — observability

| Variable                      | Type                        | Default                 | Description                                                 |
| ----------------------------- | --------------------------- | ----------------------- | ----------------------------------------------------------- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | URL                         | `http://localhost:4318` | Note: unlike web, the worker defaults to a local collector. |
| `OTEL_EXPORTER_OTLP_HEADERS`  | comma-separated `key=value` | —                       | Auth headers.                                               |
| `OTEL_SERVICE_NAME`           | string                      | `gamepile-worker`       | Service name in traces and logs.                            |
| `WORKER_LOG_TO_STDOUT`        | `true` \| `false`           | `true`                  | Write structured lines to stdout as well as OTLP.           |

---

## Logging variables (web + worker)

Both runtimes share the logger from `@gamepile/shared`, so these apply to either service.

| Variable             | Type                          | Default             | Description                                                                 |
| -------------------- | ----------------------------- | ------------------- | --------------------------------------------------------------------------- |
| `LOG_LEVEL`          | `debug`/`info`/`warn`/`error` | `info`              | Minimum severity emitted. Lower-severity records are dropped before export. |
| `LOG_SERVICE`        | string                        | —                   | Service name attached to records; also the default log filename.            |
| `LOG_FILE_ENABLED`   | `true` \| `false`             | `false`             | Also write rotating log files to disk.                                      |
| `LOG_FILE_DIR`       | path                          | `./logs`            | Output directory. Must be writable by the container user (uid **1001**).    |
| `LOG_FILE_NAME`      | string                        | `<LOG_SERVICE>.log` | Active file name — defaults keep web and worker from sharing a file.        |
| `LOG_FILE_MAX_SIZE`  | size (`10M`, `512K`, `1G`)    | `10M`               | Rotate once the active file exceeds this.                                   |
| `LOG_FILE_INTERVAL`  | interval (`1d`, `12h`, `30m`) | `1d`                | Also rotate on this fixed interval.                                         |
| `LOG_FILE_MAX_FILES` | integer 1–365                 | `14`                | Rotated files retained before the oldest is pruned.                         |
| `LOG_FILE_COMPRESS`  | string                        | `gzip`              | Compression for rotated files; `false` to keep them plain.                  |
| `LOG_FILE_FORMAT`    | `json` \| `text`              | `json`              | `json` writes newline-delimited JSON records.                               |

---

## Docker Compose variables

Two entry points ship in `deployment/docker/`:

- `docker-compose.yml` — full stack: `postgres`, `redis`, `migrate`, `web`, `worker`, `caddy`
- `docker-compose.worker.remote.yml` — worker only, against external PostgreSQL + Redis

For the full stack these are read from `.env` and used to configure the internal services.
Do not set `DATABASE_URL` there — Compose builds it from `POSTGRES_*`.

| Variable            | Default                | Description                                                                         |
| ------------------- | ---------------------- | ----------------------------------------------------------------------------------- |
| `DOMAIN`            | `gamepile.example.com` | Defaults `WEB_APP_URL` to `http://${DOMAIN}` and `WEB_ALLOWED_ORIGINS` to `DOMAIN`. |
| `GAMEPILE_VERSION`  | `latest`               | Image tag for `web`, `worker` and `migrate`. **Pin this in production.**            |
| `POSTGRES_USER`     | `gamepile`             | PostgreSQL user created on first start.                                             |
| `POSTGRES_PASSWORD` | `gamepile_secret`      | **Change this in production.**                                                      |
| `POSTGRES_DB`       | `gamepile`             | Database name.                                                                      |
| `REDIS_PASSWORD`    | `redis_secret`         | **Change this in production.**                                                      |
| `LOG_LEVEL`         | `info`                 | Forwarded to both `web` and `worker`.                                               |

Always run the **same tag** for `web`, `worker` and `migrate` — they are built from one
commit and share schema expectations.

---

## App Settings (runtime feature flags)

App Settings live in the `AppSetting` table, keyed by the `AppSettingKey` enum, and are
edited at **`/admin/configuration`**. Changes take effect immediately — no restart.

Each process keeps an in-memory copy. Reads never throw: a key absent from the database
falls back to the built-in default below, and a store that has not finished loading serves
defaults and logs a warning.

### Registration and accounts

| Key                            | Default | Effect                                                                                             |
| ------------------------------ | ------- | -------------------------------------------------------------------------------------------------- |
| `ALLOW_USER_SIGNUP`            | `true`  | New accounts via Steam login. With `false` plus invite codes enabled, only invited users register. |
| `ALLOW_INVITE_CODE_GENERATION` | `false` | Admins can generate invite codes and users can redeem them. Required for invite-only mode.         |
| `ALLOW_USER_ACCOUNT_DELETION`  | `true`  | Users may delete their own account from `/settings`.                                               |

### Sessions

| Key                       | Default        | Effect                                                                                                      |
| ------------------------- | -------------- | ----------------------------------------------------------------------------------------------------------- |
| `SESSION_TIMEOUT_SECONDS` | `43200` (12 h) | Idle lifetime of a session. Separate from `WEB_SESSION_DURATION_DAYS`, which sets the cookie and DB expiry. |

### Library sync

| Key                                      | Default     | Effect                                                                                                          |
| ---------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------- |
| `LIBRARY_AUTO_RESYNC_INTERVAL_HOURS`     | `168` (7 d) | How often the daily housekeeping task re-imports each user's library.                                           |
| `LIBRARY_MANUAL_RESYNC_COOLDOWN_MINUTES` | `60`        | Cooldown after a _successful_ import before a user may trigger another. Failed imports do not start a cooldown. |

### Key vaults

| Key                                      | Default       | Effect                                                                   |
| ---------------------------------------- | ------------- | ------------------------------------------------------------------------ |
| `VAULT_DEFAULT_AUTH_TYPE`                | `NONE`        | Auth method preselected when creating a vault (`NONE`/`PIN`/`PASSWORD`). |
| `VAULT_AUTH_ALLOW_PIN`                   | `true`        | PIN-protected vaults are offered.                                        |
| `VAULT_AUTH_ALLOW_PASSWORD`              | `true`        | Password-protected vaults are offered.                                   |
| `VAULT_ALLOW_PASSWORD_CHANGE`            | `true`        | Owners may change a vault's PIN/password after creation.                 |
| `VAULT_PIN_MIN_LENGTH`                   | `4`           | Minimum PIN length.                                                      |
| `VAULT_PIN_MAX_LENGTH`                   | `8`           | Maximum PIN length.                                                      |
| `VAULT_PASSWORD_MIN_LENGTH`              | `8`           | Minimum vault password length.                                           |
| `VAULT_PASSWORD_MAX_LENGTH`              | `16`          | Maximum vault password length.                                           |
| `VAULT_BLOCK_USER_ON_INCORRECT_PASSWORD` | `true`        | Lock a user out of a vault after repeated failures.                      |
| `VAULT_BLOCK_AFTER_ATTEMPTS`             | `3`           | Failed attempts before the lockout applies.                              |
| `VAULT_BLOCK_DURATION_SECONDS`           | `300` (5 min) | Lockout duration.                                                        |
| `ALLOW_VAULT_DELETION`                   | `true`        | Owners may delete their own vaults.                                      |
| `DISABLE_VAULT_SHARING`                  | `false`       | Blocks adding other users to a vault.                                    |
| `MAX_VAULTS_PER_USER`                    | `10`          | Vault ownership cap per user.                                            |

### Collections

| Key                        | Default | Effect                                                            |
| -------------------------- | ------- | ----------------------------------------------------------------- |
| `ALLOW_PUBLIC_COLLECTIONS` | `true`  | Public visibility is offered; when off, collections stay private. |
| `MAX_COLLECTIONS_PER_USER` | `10`    | Collection ownership cap per user.                                |

### Admin permissions

| Key                               | Default | Effect                                                  |
| --------------------------------- | ------- | ------------------------------------------------------- |
| `ADMIN_CAN_DELETE_ANY_VAULT`      | `false` | Admins may delete other users' vaults.                  |
| `ADMIN_CAN_DELETE_ANY_COLLECTION` | `false` | Admins may delete other users' collections.             |
| `ADMIN_CAN_CHANGE_RESOURCE_OWNER` | `true`  | Admins may transfer ownership of a vault or collection. |

### UI

| Key                                | Default | Effect                                                                                                      |
| ---------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| `UI_GAME_LIBRARY_PRERENDERED_ROWS` | `2`     | Rows rendered outside the viewport in the virtualized library table. Higher = fewer visible gaps, more DOM. |

---

## Related pages

- **[Getting Started](Getting-Started)** — the minimum you must set
- **[Deployment & Operations](Deployment-and-Operations)** — where to put these in Compose and Kubernetes
- **[Observability](Observability)** — the OTLP side in detail
- **[Background Jobs](Background-Jobs)** — what the concurrency and cron values actually control