GamePile is a four-package npm workspace deployed as three containers against PostgreSQL
and Redis. The split is deliberate: anything that talks to the Steam API at volume runs in
the worker, never in a request handler.

---

## Components

| Component    | Package            | Responsibility                                                                       |
| ------------ | ------------------ | ------------------------------------------------------------------------------------ |
| **web**      | `packages/web`     | Next.js 16 app — UI, Server Actions, typed queries, API routes, Steam auth, SSE      |
| **worker**   | `packages/worker`  | BullMQ processor — catalog sync, library/achievement imports, detail refresh         |
| **migrate**  | `packages/migrate` | One-shot SQL migration runner; runs and exits before web/worker start                |
| **shared**   | `packages/shared`  | Logger, log sinks, file logger, Redis helper, worker metrics — used by both runtimes |
| **postgres** | —                  | Primary data store, including the full-text search index                             |
| **redis**    | —                  | BullMQ broker, rate-limit counters, distributed locks, settings/scheduler state      |
| **caddy**    | —                  | Bundled reverse proxy on port 8080                                                   |

---

## System diagram

```mermaid
flowchart TB
    subgraph Client
        B[Browser]
    end

    B -->|HTTPS| CAD[caddy :8080]
    CAD --> WEB

    subgraph WEB[web · Next.js 16]
        MW[proxy.ts middleware<br/>rate limit · session · CSP]
        RSC[Server Components<br/>+ typed queries]
        SA[Server Actions<br/>next-safe-action]
        API[Route handlers<br/>/api/*]
        SSE[SSE streams]
    end

    subgraph WRK[worker · BullMQ]
        JW[jobs worker]
        DW[game-details worker]
        AW[achievements worker]
        SCH[scheduler]
        REC[stale-job recovery]
    end

    WEB -->|Prisma| PG[(PostgreSQL 17)]
    WRK -->|Prisma| PG
    WEB -->|enqueue| RD[(Redis 7)]
    WRK <-->|consume / schedule| RD
    WEB -->|rate limits · locks| RD

    WRK -->|Steam Web API<br/>Store API| STEAM[(Steam)]
    WEB -->|OpenID verify<br/>profile fetch| STEAM

    WEB -.->|OTLP traces + logs| OTEL[(Collector)]
    WRK -.->|OTLP traces + logs| OTEL

    MIG[migrate] -->|SQL migrations| PG
```

---

## Startup ordering

Compose health checks enforce the order; Kubernetes uses a migration `Job` plus init
containers on both deployments.

```
postgres (healthy) ─┐
                    ├─→ migrate (exits 0) ─→ web + worker
redis (healthy) ────┘
```

The worker adds its own soft delay on top (`WORKER_STARTUP_DELAY_MS`, default 5 minutes)
before it begins consuming, then:

1. runs **stale-job recovery** under a Redis lock,
2. **registers scheduled jobs** (cron-based BullMQ job schedulers),
3. ensures an **initial catalog sync** is queued if none has ever run,
4. starts publishing a **heartbeat** and periodic queue-status logs.

---

## Request lifecycle (web)

```mermaid
sequenceDiagram
    participant U as Browser
    participant M as proxy.ts (middleware)
    participant R as RSC / Action / Route
    participant D as PostgreSQL
    participant Q as Redis

    U->>M: request
    M->>Q: consume global rate limit (anon 30/min · auth 300/min)
    alt over limit
        M-->>U: 429
    end
    M->>D: validate session cookie
    alt protected route, no session
        M-->>U: redirect to /
    end
    M->>R: forward with request-id + CSP headers
    R->>D: Prisma query
    R-->>U: RSC payload / JSON / SSE frames
```

Health and readiness routes (`/api/health/ready`, `/api/v1/heartbeat`) bypass the
middleware entirely — a probe must never be redirected to a login page or throttled to a
429 and mark a healthy container as failing.

### Three ways the browser reaches server logic

| Mechanism          | Where                 | Use                                                                      |
| ------------------ | --------------------- | ------------------------------------------------------------------------ |
| **Server queries** | `server/queries/*.ts` | Reads. Zod-validated, auth-gated, rate-limited, return `QueryResult<T>`. |
| **Server Actions** | `server/actions/*.ts` | Mutations. `next-safe-action` clients in three auth tiers.               |
| **Route handlers** | `app/api/**/route.ts` | Auth callbacks, SSE streams, search, health, browser log ingest.         |

See **[Server Actions & Queries](Server-Actions-and-Queries)** and **[HTTP API](HTTP-API)**.

---

## Job lifecycle (worker)

Every background task is represented twice: a **BullMQ job** (transport) and a **`Job`
database row** (durable state, progress, logs, failures). The database row is what the UI
reads and what recovery inspects.

```mermaid
sequenceDiagram
    participant W as web
    participant Q as Redis / BullMQ
    participant K as worker
    participant D as PostgreSQL

    W->>D: create Job row (QUEUED)
    W->>Q: enqueue on gamepile.jobs
    K->>Q: consume
    K->>D: Job → ACTIVE, claimedBy = <hostname>
    K->>K: run handler (traced span)
    K->>Q: fan out child batches<br/>(game-details / achievements)
    K->>D: append JobLog lines, bump progress
    Note over K,D: children report per-item failures<br/>into FailedChildJob
    K->>D: Job → COMPLETED / PARTIALLY_COMPLETED / FAILED
    W-->>W: SSE stream polls the Job row for the UI
```

Fan-out jobs mark `allItemsQueued` once every child batch is enqueued, so completion
evaluation can distinguish "still queuing" from "waiting on children".

---

## Data flow: from Steam to the UI

```mermaid
flowchart LR
    A[Steam GetAppList] -->|SYNC_STEAM_GAMES| B[Game stubs upserted]
    B --> C{needs details?}
    C -->|yes| D[gamepile.game-details<br/>batched child jobs]
    D --> E[Steam Store browse API]
    E --> F[Game details, media,<br/>tags, categories]
    G[Steam GetOwnedGames] -->|IMPORT_USER_LIBRARY| H[UserGame rows]
    H --> C
    I[Steam achievement schema<br/>+ player stats] -->|IMPORT_USER_ACHIEVEMENTS| J[Achievement<br/>UserGameAchievement]
    F --> K[(PostgreSQL)]
    H --> K
    J --> K
    K --> L[RSC pages · Explorer<br/>full-text search]
```

The catalog is **shared** — one `Game` row serves every user. `UserGame` is the per-user
overlay carrying playtime; `UserGameAchievement` carries unlocks.

---

## Key architectural decisions

### Dual Prisma clients from one schema

`prisma/schema.prisma` declares two generator blocks, emitting
`packages/web/prisma/generated` and `packages/worker/src/prisma/generated`. Each package
ships and deploys independently while sharing one source of truth for the schema. Generated
directories are never edited by hand.

### Plain-SQL migrations, not `prisma migrate deploy`

The `migrate` image runs `packages/migrate/run-sql-migrations.mjs` against the SQL files in
`packages/web/prisma/migrations/`. It tracks applied files in a `schema_migrations` table
with a SHA-256 checksum per file, wraps each migration in a transaction, and serialises
concurrent runs with a PostgreSQL advisory lock. Re-running is always safe. Migrations are
forward-only — rollback means restoring a backup.

### Never block a request on Steam

A request handler may verify an OpenID response and fetch one profile. Anything that
iterates over a library or the catalog is enqueued as a `Job`. This is one of the
project's hard rules.

### Full-text search in PostgreSQL

`Game.search_vector` is a native `tsvector` with a GIN index, queried through
`lib/search-query.ts`. No Elasticsearch, no Meilisearch, no extra container.

### Fan-out with priorities

Detail fetching is split across three BullMQ priority tiers so user-visible work overtakes
bulk catalog work: `HIGH (1)` for user-initiated imports, `NORMAL (5)` for connected games
during a sync, `LOW (10)` for everything else.

### Settings in the database, cached in memory

The ~26 admin feature flags live in the `AppSetting` table and are loaded into an
in-memory store per process. Reads never throw — a cold store serves compiled-in defaults
and logs a warning. Saving from the admin panel reloads the store.

### Encryption at the vault boundary

Game keys in `PIN`/`PASSWORD` vaults are encrypted with AES-256-GCM under a random vault
key, which is itself wrapped with a PBKDF2-SHA512 (600k iterations) key derived from the
passphrase. See **[Key Vaults & Sharing](Key-Vaults-and-Sharing)**.

---

## Where things live

| Concern               | Path                                                    |
| --------------------- | ------------------------------------------------------- |
| Middleware            | `packages/web/proxy.ts`                                 |
| Env validation        | `packages/web/env.ts`, `packages/worker/src/lib/env.ts` |
| Auth                  | `packages/web/lib/auth/`                                |
| Vault crypto          | `packages/web/lib/auth/crypto.ts`                       |
| Server action clients | `packages/web/server/actions.ts`                        |
| Server query clients  | `packages/web/server/query.ts`                          |
| Worker entry          | `packages/worker/src/index.ts` → `src/worker.ts`        |
| Job handlers          | `packages/worker/src/jobs/`                             |
| Steam API clients     | `packages/worker/src/lib/steam/`                        |
| Queues                | `packages/worker/src/lib/job/queue.ts`                  |
| Shared logger         | `packages/shared/src/logger.ts`                         |