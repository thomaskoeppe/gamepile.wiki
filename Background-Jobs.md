Everything that talks to Steam at volume runs in the **worker**, never in a request
handler. That is a hard rule of the project: a request handler may verify an OpenID
response and fetch one profile; anything that iterates over a library or the catalog is
enqueued as a `Job`.

---

## Two representations of every job

| Representation | Where      | Holds                                                             |
| -------------- | ---------- | ----------------------------------------------------------------- |
| **BullMQ job** | Redis      | Transport, retries, priority, concurrency                         |
| **`Job` row**  | PostgreSQL | Durable state, progress, logs, per-item failures, claiming worker |

The database row is the source of truth for the UI and for recovery. `enqueueJob()`
(`packages/web/lib/jobs.ts`) creates the row first, then adds the BullMQ job carrying its
`jobId`. It is deliberately **not** a server action — it must never be directly invokable
from a client.

---

## Queues

| Queue                   | Concurrency env                   | Default | Carries                                          |
| ----------------------- | --------------------------------- | ------- | ------------------------------------------------ |
| `gamepile.jobs`         | `WORKER_JOBS_CONCURRENCY`         | `3`     | All top-level job types                          |
| `gamepile.game-details` | `WORKER_DETAILS_CONCURRENCY`      | `3`     | Batched per-game detail fetches (≤ 50 apps)      |
| `gamepile.achievements` | `WORKER_ACHIEVEMENTS_CONCURRENCY` | `1`     | Batched per-user achievement fetches (≤ 10 apps) |

Top-level jobs **fan out** into the two child queues. Batch sizes are
`WORKER_DETAILS_BATCH_SIZE` (default 50, max 50) and `WORKER_ACHIEVEMENTS_BATCH_SIZE`
(default 10, max 50).

### Priorities

Lower is more urgent (`src/lib/job/priority.ts`):

| Level    | Value | Used for                                         |
| -------- | ----- | ------------------------------------------------ |
| `HIGH`   | `1`   | User-initiated library imports                   |
| `NORMAL` | `5`   | Connected games during a catalog sync or refresh |
| `LOW`    | `10`  | Unconnected catalog games                        |

"Connected" means a game referenced by at least one user library, collection or vault. This
is what stops a full 200 000-app catalog sync from starving a user who just signed up.

---

## Job types

| Type                       | Trigger                                    | What it does                                                                                 |
| -------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------- |
| `SYNC_STEAM_GAMES`         | Cron `0 3 * * 0`, first boot, admin        | Paginates Steam's `IStoreService/GetAppList`, upserts catalog stubs, fans out detail fetches |
| `SYNC_STEAM_TAGS`          | Cron `0 2 * * 0`, admin                    | Refreshes the `Tag` lookup table                                                             |
| `SYNC_STEAM_CATEGORIES`    | Cron `0 2 * * 0`, admin                    | Refreshes the `Category` lookup table                                                        |
| `IMPORT_USER_LIBRARY`      | Signup, manual resync, housekeeping, admin | Imports owned games and playtime, fans out detail fetches at `HIGH`                          |
| `IMPORT_USER_ACHIEVEMENTS` | After a library import, admin              | Fans out per-app achievement schema + unlock fetches                                         |
| `REFRESH_GAME_DETAILS`     | Cron `0 0 * * *`, admin                    | Re-fetches details for connected games that have gone stale                                  |
| `INTERNAL_SCHEDULED_TASK`  | Cron `0 0 * * *` (fixed)                   | Housekeeping: schedules library re-imports, resolves unmatched vault keys                    |

### `SYNC_STEAM_GAMES` in detail

1. Paginate `IStoreService/GetAppList`.
2. Upsert a minimal `Game` stub for every app in the page.
3. Identify games needing details (never fetched, or `steamLastModified` moved).
4. Split into priority tiers — connected games get `NORMAL`, the rest `LOW`.
5. Enqueue batched child jobs on `gamepile.game-details`.
6. **Checkpoint** progress after each page.

Supports incremental mode via `ifModifiedSince` (only recently changed apps) and a full
mode when no previous sync exists. `ignoreLastModified` forces a re-fetch of everything.

### `IMPORT_USER_LIBRARY` in detail

1. Fetch owned games from the Steam Web API.
2. Upsert a catalog stub for every owned app.
3. Upsert `UserGame` rows (ownership + playtime) in batches.
4. Identify games with stale or missing details.
5. Enqueue detail-fetch children at `HIGH` priority.
6. Evaluate parent completion.

### `INTERNAL_SCHEDULED_TASK` in detail

Runs daily and does two things:

- **Scheduled library re-imports.** Enqueues `IMPORT_USER_LIBRARY` for users whose last
  import is older than `LIBRARY_AUTO_RESYNC_INTERVAL_HOURS` (app setting, default 168 h),
  falling back to `WORKER_IMPORT_USER_LIBRARY_INTERVAL_MS` when the setting is unset.
- **Key resolution.** Matches `KeyVaultGame` rows whose `originalName` never resolved to a
  catalog game, and links them now that the catalog has grown.

---

## Job lifecycle

```mermaid
stateDiagram-v2
    [*] --> QUEUED: row created + BullMQ add
    QUEUED --> ACTIVE: worker claims (claimedBy = hostname)
    ACTIVE --> COMPLETED: all children done, none failed
    ACTIVE --> PARTIALLY_COMPLETED: all children done, some failed
    ACTIVE --> FAILED: handler threw
    ACTIVE --> CANCELED: admin cancel
    QUEUED --> CANCELED: admin cancel
    ACTIVE --> QUEUED: stale recovery (worker died)
    COMPLETED --> [*]
    PARTIALLY_COMPLETED --> [*]
    FAILED --> [*]
    CANCELED --> [*]
```

**`PARTIALLY_COMPLETED`** is the interesting state: the parent finished, but some child
items failed and were recorded in `FailedChildJob` with their `appId`, error message and
attempt count. A single unavailable Steam app does not fail an entire library import.

### Completion evaluation

A parent is only closed out when **both**:

1. `allItemsQueued` is `true` — fan-out is finished, so more children cannot appear; and
2. `processedItems + failedItems >= totalItems`.

It runs inside a transaction with optimistic locking on the status, so concurrent children
finishing at the same moment cannot double-complete a job.

### Staleness rule

Used both when deciding what to fetch and when refreshing:

- never fetched (`detailsFetchedAt` is null) → **stale**;
- fetched within the last **24 hours** (the freshness floor) → **never stale**, whatever
  else is true;
- otherwise stale once older than `WORKER_GAME_DETAILS_REFRESH_DAYS` (default 30 days).

---

## Resilience

### Checkpointing

Long paginating jobs (`SYNC_STEAM_GAMES`, `REFRESH_GAME_DETAILS`) write a checkpoint to
Redis after each page: `{ cursor, queuedItems }` at `checkpoint:sync:<jobId>`, TTL 24 h. A
worker restart resumes from the cursor instead of restarting a 200 000-app walk.

### Cooperative cancellation

An admin cancel sets `cancel:parent:<jobId>` in Redis (TTL 2 h). Long loops and in-flight
child batches check the flag and abort at their next boundary. The worker also sets it
itself when a job fails, so children of a dead parent stop rather than grinding on.

### Stale-job recovery

On startup a worker acquires the Redis lock
`gamepile:worker:recover-active-jobs:lock` (TTL `WORKER_ACTIVE_RECOVERY_LOCK_TTL_MS`,
default 60 s) so only one replica recovers at a time. It then finds jobs that are `ACTIVE`
in the database, older than `WORKER_STALE_ACTIVE_RECOVERY_DELAY_MS` (default 30 min), and
**not** present among BullMQ's active jobs — the signature of a worker that crashed without
failing its job — and resets them to `QUEUED`.

### Steam rate limiting

`src/lib/steam/ratelimiter.ts` enforces both a rolling window and a minimum gap:

| Setting                                   | Default          | Meaning                                    |
| ----------------------------------------- | ---------------- | ------------------------------------------ |
| `WORKER_STEAM_RATE_LIMIT_MAX`             | `200`            | Requests per window                        |
| `WORKER_STEAM_RATE_LIMIT_WINDOW_MS`       | `300000` (5 min) | Window length                              |
| `WORKER_STEAM_RATE_LIMIT_MIN_INTERVAL_MS` | `1100`           | Minimum gap between calls                  |
| `WORKER_STEAM_RATE_LIMIT_SCOPE`           | `local`          | `distributed` shares the counter via Redis |

> **Running more than one worker replica?** Set
> `WORKER_STEAM_RATE_LIMIT_SCOPE=distributed`. With `local`, each replica keeps its own
> counter and the effective request rate multiplies by the replica count.

A Steam `429` or `403` raises `SteamRateLimitError`, which triggers a back-off rather than
being recorded as a permanent item failure.

### Startup delay

`WORKER_STARTUP_DELAY_MS` (default **5 minutes**) holds processing while web and migrate
settle. A newly started stack that looks idle for a few minutes is behaving correctly.
Lower it in development.

---

## Scheduling

The worker registers BullMQ **job schedulers** (cron repeatables) on startup and persists
the desired configuration at `gamepile:worker:scheduler-config:v2` in Redis. If another
replica registered a different configuration, the mismatch is logged as a warning and the
current worker's values are written. Keep cron values identical across replicas.

| Scheduler id                              | Cron variable                       | Default     |
| ----------------------------------------- | ----------------------------------- | ----------- |
| `gamepile.schedule.sync-steam-tags`       | `WORKER_SYNC_STEAM_TAGS_CRON`       | `0 2 * * 0` |
| `gamepile.schedule.sync-steam-categories` | `WORKER_SYNC_STEAM_CATEGORIES_CRON` | `0 2 * * 0` |
| `gamepile.schedule.sync-steam-games`      | `WORKER_SYNC_STEAM_GAMES_CRON`      | `0 3 * * 0` |
| `gamepile.schedule.refresh-game-details`  | `WORKER_REFRESH_GAME_DETAILS_CRON`  | `0 0 * * *` |
| internal scheduled task                   | fixed                               | `0 0 * * *` |

On first ever boot the worker also calls `ensureInitialSyncQueued()`, so a fresh deployment
starts populating its catalog without waiting for Sunday.

---

## Observability

- Every job execution is wrapped in an **OpenTelemetry span**.
- **Queue status** — active, delayed, waiting, failed, completed and per-priority counts for
  every queue — is logged every **2 minutes**.
- A **heartbeat** keyed by hostname and PID is published to Redis and removed on graceful
  shutdown.
- `JobLog` rows are appended throughout and are what the admin job page streams.

### Watching a job live

| Surface                            | Who       | Notes                                        |
| ---------------------------------- | --------- | -------------------------------------------- |
| `/admin/jobs`                      | admin     | List, filter by status and type              |
| `/admin/jobs/<id>`                 | admin     | Detail plus live log stream                  |
| `GET /api/admin/jobs/<id>/stream`  | admin     | SSE: snapshot + log tail                     |
| `GET /api/jobs/<id>/status/stream` | job owner | SSE: own job only, 2 s poll, 15 s keep-alive |

The SSE streams poll the database every 2 seconds and emit keep-alive comments every 15
seconds, closing themselves after 30 minutes. The abort signal from the request is wired
into the poller — without it, an abruptly disconnected client would leave an interval
querying the database forever.

---

## Triggering jobs manually

**As a user:** the library page's resync control calls the `resyncLibrary` action. It is
refused while a sync is already `QUEUED` or `ACTIVE` for that user, and during the
`LIBRARY_MANUAL_RESYNC_COOLDOWN_MINUTES` window (default 60) after the last _successful_
import. A failed import starts no cooldown, so retrying after an error works immediately.

**As an admin:** `/admin/jobs` offers `invokeAdminJob` for any job type and
`cancelAdminJob` for anything queued or running.

---

## Graceful shutdown

On `SIGTERM`/`SIGINT` the worker clears its status and heartbeat intervals, closes all
three BullMQ workers (letting in-flight jobs drain), removes its heartbeat from Redis,
disconnects Prisma, quits Redis, and flushes buffered logs before exiting.

---

## Troubleshooting

| Symptom                        | Likely cause                                                            |
| ------------------------------ | ----------------------------------------------------------------------- |
| Nothing happens for ~5 minutes | `WORKER_STARTUP_DELAY_MS`. Expected.                                    |
| Job stuck `ACTIVE`             | Worker died. Recovery reclaims it after 30 min — or restart the worker. |
| Many `PARTIALLY_COMPLETED`     | Inspect `FailedChildJob`; usually delisted apps or Steam rate limiting. |
| Steam 429s in the logs         | Lower `WORKER_STEAM_RATE_LIMIT_MAX`, or switch scope to `distributed`.  |
| Catalog sync never starts      | Check `STEAM_API_KEY` and that Redis is reachable.                      |
| Cron change had no effect      | Restart the worker; check for a scheduler-config mismatch warning.      |
| Duplicate work across replicas | `WORKER_STEAM_RATE_LIMIT_SCOPE=local` with more than one worker.        |

More in **[Troubleshooting](Troubleshooting)**.