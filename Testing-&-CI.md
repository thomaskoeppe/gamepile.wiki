Tests run on **Vitest** in a Node environment. Coverage is enforced with **scoped,
ratchetable thresholds** rather than one project-wide number — each glob is held to a level
the suite actually reaches, so a regression fails CI instead of being averaged away.

---

## Running tests

```bash
npm run test            # single run
npm run test:watch      # watch mode
npm run test:coverage    # with v8 coverage and threshold enforcement
```

```bash
npx vitest run packages/web/lib/auth          # a directory
npx vitest run -t "rejects an expired token"  # by test name
```

---

## Configuration

Everything lives in the root [`vitest.config.ts`](https://github.com/thomaskoeppe/gamepile/blob/main/vitest.config.ts).

| Setting     | Value                                          | Why                                                                   |
| ----------- | ---------------------------------------------- | --------------------------------------------------------------------- |
| environment | `node`                                         | Server-side code only; components are covered by build and typecheck. |
| `isolate`   | `true`                                         | Log sinks and the settings cache live on `globalThis`.                |
| `pool`      | `forks`                                        | Same reason — suites must not observe each other's global state.      |
| include     | `packages/*/**/*.test.ts`, `test/**/*.test.ts` | Tests sit beside the code in `__tests__/`.                            |

### Path resolution

Three aliases mirror the packages' own tsconfig mappings:

- `@/src/*` → `packages/worker/src/*` — matched **first**, otherwise the web rule swallows it;
- `@/*` → `packages/web/*`;
- `server-only` → a no-op stub, since it throws outside an RSC context.

Worker sources are ESM with `.js` specifiers (NodeNext), so `extensionAlias` maps `.js`
back to `.ts` — the same thing `next.config.ts` does for the build.

### Global setup

`test/setup.ts` mocks **ioredis**. Several modules construct a Redis client at import
time, and `ioredis` opens a real socket on construction — without the mock, every suite
touching them would emit connection errors and background retries.

---

## Coverage

Reported and enforced over server-side code in both packages:

```
packages/shared/src/**/*.ts
packages/worker/src/**/*.ts
packages/web/lib/**/*.ts
packages/web/server/**/*.ts
packages/web/app/api/**/*.ts
packages/web/types/**/*.ts
```

React components and pages are excluded — they are predominantly presentational and are
covered by the build and the typecheck.

**Also excluded, deliberately:**

- `*/logs-exporter.ts`, `browser-logger.ts` — thin composition roots over third-party SDKs;
  exercising them would test the SDK, not this codebase.
- `worker/src/index.ts`, `worker/src/instrumentation.ts` — process entry points that wire
  modules and install signal handlers; running them starts a real worker.

### Thresholds

The highest bars sit on the boundaries where a hole is most expensive:

| Scope                                                 | Stmts | Branch | Funcs | Lines | Rationale                                                                  |
| ----------------------------------------------------- | ----: | -----: | ----: | ----: | -------------------------------------------------------------------------- |
| `worker/src/lib/steam/{mappers,achievements}.ts`      |    90 |     85 |    90 |    90 | Hostile upstream input — a malformed payload used to take a whole job down |
| `worker/src/lib/steam/api/**`                         |    90 |     85 |    90 |    90 | The Steam API boundary                                                     |
| `web/server/lib/**`                                   |    90 |     80 |    90 |    90 | Shared server helpers                                                      |
| `web/lib/app-settings.ts`                             |    85 |     80 |    85 |    85 | Every feature flag reads through it                                        |
| `web/lib/auth/{session,vault/token,vault/lockout}.ts` |    85 |     75 |    85 |    85 | A hole here is a hole in every vault unlock                                |
| `web/server/{query,actions}.ts`                       |    85 |     75 |    85 |    85 | The authorization gates themselves                                         |
| `web/lib/with-logging.ts`                             |    85 |     75 |    85 |    85 | Wraps every action                                                         |
| `web/lib/auth/steam.ts`                               |    80 |     75 |    80 |    80 | OpenID verification                                                        |
| `web/lib/auth/{crypto,redirect}.ts`                   |    80 |     70 |    80 |    80 | Vault crypto, open-redirect guard                                          |
| `web/lib/{sse,slug,utils}.ts`                         |    80 |     70 |    80 |    80 | Shared utilities                                                           |
| `shared/src/{logger,log-sinks,file-logger,redis}.ts`  |    80 |     70 |    80 |    80 | Shared runtime                                                             |
| `worker/src/{handlers,lib/job}/**`                    |    80 |     70 |    80 |    80 | Job orchestration                                                          |

Reporters: `text`, `lcov`, `json-summary`, `html` → `./coverage`. Open
`coverage/index.html` locally for the annotated view.

---

## What is covered

Roughly 34 test files, concentrated on the boundaries:

| Area              | Files                                                                         |
| ----------------- | ----------------------------------------------------------------------------- |
| Auth              | `lib/auth/__tests__/` — crypto, session, steam, redirect                      |
| Vault security    | `lib/auth/vault/__tests__/` — token signing/expiry, lockout counters          |
| Authorization     | `server/__tests__/` — the query and action gates                              |
| Invite privacy    | `server/lib/__tests__/invite-privacy.test.ts`                                 |
| API routes        | `app/api/__tests__/` — routes and health                                      |
| Utilities         | `lib/__tests__/` — app-settings, slug, sse, utils, with-logging               |
| Shared runtime    | `packages/shared/src/__tests__/` — logger, log sinks, file logger, redis      |
| Worker jobs       | `worker/src/handlers/__tests__/`, `jobs/__tests__/game-persistence`           |
| Job lifecycle     | `worker/src/lib/job/__tests__/` — cancel/log priority, checkpoint, completion |
| Steam integration | `worker/src/lib/steam/__tests__/` + `api/__tests__/` with fixtures            |

---

## Writing tests

- Co-locate in a `__tests__/` directory beside the code.
- Name files `<module>.test.ts`.
- Redis is mocked globally; mock Prisma per suite with `vi.mock`.
- Steam API fixtures live in `worker/src/lib/steam/__tests__/fixtures/steam.ts`.
- Test the **branches**, not just the happy path — the thresholds are branch-weighted for a
  reason.
- Anything touching module-level global state must not assume a fresh process; `isolate`
  and the forked pool handle it, but do not add cross-suite coupling.

---

## CI pipelines

### `ci.yml` — on PRs to `main` and pushes to `main`

Six jobs, concurrency-grouped per ref with in-progress cancellation:

| Job                 | Runs                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Lint**            | `npm run lint`; then `npm run knip` — **reported, not enforced** (`continue-on-error`) while a pre-existing backlog is worked down |
| **Format**          | `npm run format:check` (skips the heavier setup — Prettier needs no Prisma client)                                                 |
| **Typecheck**       | `tsc --noEmit` for web, shared, and worker                                                                                         |
| **Test & coverage** | `npm run test:coverage`, uploads `coverage/` for 14 days, and writes a coverage table to the job summary                           |
| **Coverage badges** | `main` pushes only — publishes shields.io endpoint JSON to an orphan `badges` branch                                               |
| **Build**           | Builds **both** the web app and the worker                                                                                         |

Building the web app in CI is what catches a runtime break before it is published as an
image.

The badge job writes four JSON payloads to a force-pushed orphan branch rather than a
third-party service, so no account or extra secret is involved and the branch's history is
disposable.

### `security.yml`

| Job                   | Runs                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------ |
| **Secret scan**       | gitleaks over full history **and** the working tree, `--redact`, non-zero exit on findings |
| **CodeQL**            | Static analysis                                                                            |
| **Dependency audit**  | `npm audit --omit=dev --audit-level=high`, summarised into the job output                  |
| **Dependency review** | `dependency-review-action` on pull requests                                                |

gitleaks is configured by `.gitleaks.toml`.

### `docker-publish.yml`

Triggered by a release. Builds and pushes `web`, `worker` and `migrate` to GHCR via
Buildx, tagged with the exact version, the minor line, `latest`, and the commit SHA.

### `version-bump.yml`

Runs semantic-release on `main`: analyses Conventional Commits, bumps every workspace
version, updates `CHANGELOG.md`, tags, and creates the GitHub Release.

---

## Before you push

```bash
npm run format:check && npm run lint && npm run typecheck && npm run test
```

That is the same set CI runs, minus the build. If you touched the schema, also run
`npm run db:generate` and commit the migration.

---

## Related pages

- **[Development](Development)** — scripts, conventions, hard rules
- **[Deployment & Operations](Deployment-and-Operations)** — what happens after a release