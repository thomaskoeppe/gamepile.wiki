**Self-hosted Steam game library manager.** Import your Steam library, curate collections, store activation keys in encrypted vaults, and share them — all on infrastructure you control.

> This wiki documents GamePile **v2.4.0**. It is generated from the source tree at
> [`thomaskoeppe/gamepile`](https://github.com/thomaskoeppe/gamepile) and reflects
> the code as it exists on `main`.

---

## What GamePile is

GamePile is a multi-user, self-hostable platform built around a single idea: your Steam
library, collections and spare game keys should live somewhere you own. It authenticates
users against **Steam OpenID 2.0**, imports their owned games and achievements in the
background, and layers social features (collections, key vaults, sharing) on top of a
shared, locally-cached Steam catalog.

It ships as three container images — `web`, `worker`, `migrate` — plus PostgreSQL and
Redis, and comes up with a single `docker compose up -d`.

---

## Start here

| I want to…                                      | Go to                                                                       |
| ----------------------------------------------- | --------------------------------------------------------------------------- |
| Get it running in five minutes                  | **[Getting Started](Getting-Started)**                                      |
| Understand how the pieces fit together          | **[Architecture](Architecture)**                                            |
| Look up an environment variable or admin toggle | **[Configuration](Configuration)**                                          |
| Understand the database                         | **[Data Model](Data-Model)**                                                |
| Know how login and sessions work                | **[Authentication & Sessions](Authentication-and-Sessions)**                |
| Understand key encryption and sharing           | **[Key Vaults & Sharing](Key-Vaults-and-Sharing)**                          |
| Debug a stuck import                            | **[Background Jobs](Background-Jobs)**                                      |
| Call an endpoint or a server action             | **[HTTP API](HTTP-API)** · **[Server Actions](Server-Actions-and-Queries)** |
| Work on the code                                | **[Development](Development)** · **[Testing & CI](Testing-and-CI)**         |
| Upgrade, back up, or operate a deployment       | **[Deployment & Operations](Deployment-and-Operations)**                    |
| Wire up traces and logs                         | **[Observability](Observability)**                                          |
| Fix something that is broken                    | **[Troubleshooting](Troubleshooting)**                                      |

---

## Feature tour

### Steam library sync

Sign in with Steam and GamePile queues an `IMPORT_USER_LIBRARY` job. The worker fetches
owned games and playtime from the Steam Web API, upserts a catalog stub for every app,
then fans out batched child jobs to fetch full store details. Achievements follow in a
second job. Libraries re-sync automatically on an admin-configurable interval (default
168 h) and can be triggered manually with a cooldown (default 60 min).

### Collections

Curated game lists owned by a user, `PRIVATE` or `PUBLIC`. Members can be added with a
per-member `canModify` flag; public collections get a stable slug and are readable
without a session at `/collections/p/<slug>`. Every membership and every game entry
records who added it.

### Key vaults

Encrypted storage for activation keys. A vault has an auth type of `NONE`, `PIN`, or
`PASSWORD`. For `PIN`/`PASSWORD` vaults the actual key material is encrypted with a
random 256-bit vault key, which is itself wrapped under a PBKDF2-derived key — the
passphrase never leaves the request that unlocks the vault, and the server never stores
it. A one-time recovery key provides a second unwrapping path.

### Vault sharing

A vault owner can publish a **share** — a subset of their keys — in one of two modes:

- **`DIRECT`** — recipients claim keys themselves, up to a per-share or per-recipient cap.
- **`REQUEST`** — recipients request a specific key; the owner approves or denies.

Shares reach people through named recipients or through revocable, optionally
expiring/limited-use **share links**.

### Explorer & search

Full-text search across the whole cached Steam catalog, backed by a PostgreSQL
`tsvector` column with a GIN index — no external search service. Filterable by review
score, release date, platform, tags and categories.

### Achievements

Per-game achievement schemas and per-user unlocks, imported in batches, with a
completion browser at `/achievements`.

### Admin panel

`/admin` exposes jobs (with live logs), users and roles, invite codes, vaults,
collections, and ~26 runtime feature flags that take effect without a restart.

### Real-time progress

Long-running imports stream progress over **Server-Sent Events**, so library import
progress bars and admin job logs update live without polling from the client.

### Observability

Both services emit OpenTelemetry traces and structured logs over OTLP to any compatible
collector. Entirely optional — omit the variables and nothing changes.

---

## The stack at a glance

| Layer         | Technology                                                    |
| ------------- | ------------------------------------------------------------- |
| Web           | Next.js 16 (App Router, React 19, React Compiler), TypeScript |
| UI            | Tailwind CSS v4, shadcn/ui on Radix, TanStack Table + Virtual |
| Server logic  | Server Actions via `next-safe-action`, typed server queries   |
| Worker        | Node.js ESM, BullMQ, tsup build, `tsx` in dev                 |
| Database      | PostgreSQL 17, Prisma v7 (dual generated clients)             |
| Queue / cache | Redis 7 (BullMQ broker, rate limits, distributed locks)       |
| Auth          | Steam OpenID 2.0, opaque server-side sessions                 |
| Telemetry     | OpenTelemetry SDK → OTLP (traces + logs)                      |
| Tests         | Vitest (node env, forked pool), v8 coverage                   |
| Release       | semantic-release, Conventional Commits, GHCR images           |

---

## Repository layout

```
gamepile/
├── packages/
│   ├── web/         Next.js 16 app — UI, server actions, API routes, auth
│   ├── worker/      BullMQ job processor — Steam sync, imports, refreshes
│   ├── migrate/     One-shot SQL migration runner (run-sql-migrations.mjs)
│   └── shared/      Logger, log sinks, Redis helpers, worker metrics
├── prisma/
│   └── schema.prisma        Single source of truth; generates two clients
├── deployment/
│   ├── docker/      Compose files, Caddyfile, backup.sh, upgrade.sh
│   └── k8s/         Namespace, deployments, services, ingress, migrate Job
├── documentation/   Long-form reference docs (source for parts of this wiki)
├── test/            Vitest setup, helpers, server-only stub
└── vitest.config.ts Root test + coverage configuration
```