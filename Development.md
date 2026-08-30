A guide to working on GamePile: setup, scripts, conventions, and the rules the codebase
holds itself to.

---

## Setup

**Prerequisites:** Node.js 22+, npm (workspaces), a PostgreSQL 17 and a Redis 7 you can
reach, and a Steam Web API key.

```bash
git clone https://github.com/thomaskoeppe/gamepile.git
cd gamepile

npm install                 # workspaces — always run at the repo root

cp .env.example .env        # set DATABASE_URL, REDIS_HOST, STEAM_API_KEY at minimum

npm run db:generate         # generate BOTH Prisma clients
npm run db:migrate:dev      # apply migrations

npm run dev                 # web on :3000 + worker, concurrently
```

`.env.example` documents every variable. The Zod schemas in `packages/web/env.ts` and
`packages/worker/src/lib/env.ts` are the authority — a missing required variable exits at
startup with a message naming it.

> **Tip** Set `WORKER_STARTUP_DELAY_MS=0` in development. The 5-minute production default
> makes the worker look broken.

---

## Scripts

All run from the repo root.

### Running

| Script               | Does                                           |
| -------------------- | ---------------------------------------------- |
| `npm run dev`        | Web + worker concurrently, with `.env` loaded  |
| `npm run dev:web`    | Next.js dev server on :3000                    |
| `npm run dev:worker` | Worker with `tsx` hot reload                   |
| `npm run build`      | Build web (Next standalone) then worker (tsup) |
| `npm run start`      | Run the production builds                      |

### Database

| Script                      | Does                                                       |
| --------------------------- | ---------------------------------------------------------- |
| `npm run db:generate`       | Generate both Prisma clients — **after every schema edit** |
| `npm run db:migrate:dev`    | Create and apply a migration (`-- --name <name>`)          |
| `npm run db:migrate:deploy` | Apply pending migrations (what the `migrate` image runs)   |
| `npm run db:migrate:status` | Show migration state                                       |
| `npm run db:migrate:reset`  | **Destructive** — drop and recreate                        |
| `npm run db:studio`         | Prisma Studio                                              |

### Quality

| Script                  | Does                                              |
| ----------------------- | ------------------------------------------------- |
| `npm run lint`          | ESLint over the web package                       |
| `npm run lint:fix:web`  | ESLint with `--fix`                               |
| `npm run typecheck`     | `tsc --noEmit` for web, shared and worker         |
| `npm run format`        | Prettier write                                    |
| `npm run format:check`  | Prettier check — **this gates CI**                |
| `npm run test`          | Vitest, single run                                |
| `npm run test:watch`    | Vitest watch                                      |
| `npm run test:coverage` | Vitest with v8 coverage and threshold enforcement |
| `npm run knip`          | Unused files, exports and dependencies            |
| `npm run unused:web`    | knip, web workspace only                          |
| `npm run unused:worker` | knip, worker workspace only                       |

Before pushing:

```bash
npm run format:check && npm run lint && npm run typecheck && npm run test
```

---

## Hard rules

These are load-bearing. Breaking one is a bug, not a style disagreement.

| Rule                                                                      | Why                                                                        |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Never `console.log` / `console.error`** — use `logger.child()`          | Console output bypasses the OTLP exporter and structured context entirely. |
| **Never instantiate `PrismaClient`** — import the singleton               | Multiple clients exhaust the connection pool.                              |
| **Never edit `prisma/generated/`**                                        | Overwritten on every `db:generate`.                                        |
| **Never import server-only modules from a Client Component**              | Leaks server code and secrets into the client bundle.                      |
| **Never store raw game keys** — encrypt, and fingerprint with `hashedKey` | The entire vault security model rests on this.                             |
| **Never bypass the `next-safe-action` clients**                           | You lose auth, rate limiting and validation in one step.                   |
| **Never add an env var without a Zod entry**                              | Undeclared variables are not read, and fail silently.                      |
| **Never call Steam heavily from a request handler** — enqueue a `Job`     | Requests must not block on a paginated third-party API.                    |

---

## Code style

Prettier settings (`.prettierrc.json`): **120** print width, **4-space** indent (2 for
YAML/JSON/Markdown), double quotes, semicolons, trailing commas, LF endings.

ESLint: `eslint-config-next` plus `@typescript-eslint`, with
`eslint-plugin-simple-import-sort` (import order) and `eslint-plugin-unused-imports`
(automatic removal).

### Logging

```ts
const log = logger.child("server.actions.collections:createCollection");

log.info("Creating collection", { userId: ctx.user.id, name });
log.warn("Collection limit reached", { userId: ctx.user.id, limit });
log.error("Failed to create collection", error, { userId: ctx.user.id });
```

Namespace convention: `<layer>.<module>:<operation>`. Inside a Server Action, prefer
`withLogging(handler, { namespace })`, which injects a pre-scoped logger.

**Never log secrets, passphrases, decrypted keys or full session tokens.** The existing code
logs a token _prefix_ when it needs to correlate.

### Types

`strict` TypeScript. Prefer inference over annotation; use `z.infer<typeof schema>` for
validated inputs; put cross-cutting types in `packages/web/types/`.

---

## Adding things

### An environment variable

1. Add it to the Zod schema in `packages/web/env.ts` or `packages/worker/src/lib/env.ts`,
   with a `.describe()`.
2. Document it in `.env.example`.
3. Add it to the compose files and the Kubernetes ConfigMap/Secret if it belongs there.
4. Update **[Configuration](Configuration)**.

### A database change

1. Edit `prisma/schema.prisma`.
2. `npm run db:migrate:dev -- --name <descriptive_name>`.
3. `npm run db:generate` — both clients.
4. Review the generated SQL. Migrations are **forward-only**; there is no down-migration.
5. Update **[Data Model](Data-Model)**.

### An app setting

1. Add the key to the `AppSettingKey` enum in the schema, and migrate.
2. Add its default to `DEFAULTS` in `packages/web/lib/app-settings.ts`.
3. Add a field to the admin configuration form.
4. Read it with `getSetting(AppSettingKey.…)` — never query the table directly.
5. Update **[Configuration](Configuration)**.

### A server action or query

See the checklists in **[Server Actions & Queries](Server-Actions-and-Queries#adding-a-new-action--checklist)**.

### A job type

1. Add it to the `JobType` enum and migrate.
2. Write the handler in `packages/worker/src/jobs/`.
3. Register it in the switch in `src/handlers/jobs-handler.ts`.
4. If it is scheduled, register the scheduler in `src/scheduler.ts` and add a cron env var.
5. If it fans out, use the batching, checkpoint and completion helpers in `src/lib/job/`.
6. Update **[Background Jobs](Background-Jobs)**.

---

## Git and releases

**Conventional Commits** are required — they drive versioning.

| Prefix                                                     | Release |
| ---------------------------------------------------------- | ------- |
| `feat:`                                                    | minor   |
| `fix:` · `perf:` · `refactor:` · `revert:`                 | patch   |
| `BREAKING CHANGE:` in the body                             | major   |
| `chore:` · `docs:` · `test:` · `ci:` · `style:` · `build:` | none    |

On a push to `main`, semantic-release analyses the commits and, when a release is
warranted: bumps every workspace version, updates `CHANGELOG.md`, tags, creates a GitHub
Release, and commits `chore(release): vX.Y.Z [skip ci]`. That release triggers the Docker
publish workflow, which pushes `web`, `worker` and `migrate` to GHCR.

Work on a branch, open a PR into `main`, and make sure CI is green — see
**[Testing & CI](Testing-and-CI)**.

---

## Debugging

| Want                     | Do                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| Verbose logs             | `LOG_LEVEL=debug`                                                                                |
| See slow queries         | `PRISMA_LOG_QUERIES=true` (default) — logs queries over 500 ms                                   |
| Inspect data             | `npm run db:studio`                                                                              |
| Watch the queues         | Worker logs a status line every 2 minutes                                                        |
| Trace a request          | Follow the `x-request-id` header through the logs                                                |
| Worker starts too slowly | `WORKER_STARTUP_DELAY_MS=0`                                                                      |
| Local OTLP               | Point `OTEL_EXPORTER_OTLP_ENDPOINT` at a local collector; see **[Observability](Observability)** |

---

## Related pages

- **[Testing & CI](Testing-and-CI)** — the suite, coverage gates, and pipelines
- **[Architecture](Architecture)** — where everything lives and why
- **[Web Application](Web-Application)** — frontend conventions
- **[Background Jobs](Background-Jobs)** — worker internals