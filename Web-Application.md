`packages/web` is a **Next.js 16** App Router application running React 19 with the React
Compiler enabled, built in `standalone` output mode for the Docker image.

---

## Directory layout

```
packages/web/
├── app/              App Router — pages, layouts, route handlers
│   ├── admin/            Admin panel (jobs, users, invite codes, config, vaults, collections)
│   ├── api/              Route handlers — see HTTP API
│   ├── achievements/     Achievement browser and per-game detail
│   ├── collections/      Collections; /collections/p/<slug> is the public view
│   ├── explore/          Catalog explorer with filters
│   ├── library/          The user's Steam library
│   ├── settings/         Account and privacy settings
│   ├── vaults/           Vaults, share claim, shared-with-me
│   ├── layout.tsx        Root layout — fonts, providers, animated background
│   ├── error.tsx         Root error boundary
│   └── globals.css       Tailwind v4 theme and font wiring
├── components/
│   ├── ui/               shadcn/ui primitives on Radix — do not hand-edit
│   ├── shared/           Cross-feature building blocks
│   ├── admin/ explorer/ game/ library/ vault/ achievements/ dialogs/
├── lib/
│   ├── auth/             Steam auth, sessions, vault crypto, rate limits
│   ├── hooks/            useServerQuery, useJobStream, useMobile
│   ├── providers/        Session and app-settings React contexts
│   ├── app-settings.ts   Runtime feature-flag store
│   ├── prisma.ts         Prisma singleton
│   ├── queue.ts          BullMQ producer
│   ├── logger.ts         Structured logger
│   └── search-query.ts   Full-text search construction
├── server/
│   ├── actions.ts        The three action clients
│   ├── query.ts          The two query clients
│   ├── actions/          Mutations
│   └── queries/          Reads
├── types/                Shared TypeScript types
├── prisma/migrations/    SQL migration files
├── env.ts                Zod environment schema
├── proxy.ts              Middleware
└── next.config.ts        Images, allowed origins, standalone output
```

Path alias: `@/` → the `packages/web` root.

---

## Rendering model

**Server Components by default.** A component becomes a Client Component only when it needs
state, effects, or browser APIs — and then it takes data as props or through a hook rather
than importing server modules.

| Data need                        | Use                                                      |
| -------------------------------- | -------------------------------------------------------- |
| Initial page data                | Call a server query directly from a Server Component     |
| Client-side fetch / revalidation | `useServerQuery(key, fetcher)` — SWR wrapper             |
| Mutation                         | A Server Action through `next-safe-action`'s React hooks |
| Live job progress                | `useJobStream(jobId)` — EventSource over SSE             |

The root layout is `dynamic = "force-dynamic"`: it resolves the session and loads app
settings on every request, so a feature flag flipped in the admin panel takes effect on the
next navigation.

### Providers

Two contexts are mounted in the root layout:

- **`SessionProvider`** — the current user, hydrated server-side.
- **`AppSettingsProvider`** — the _public_ subset of app settings (`getPublicSettings()`),
  so client components can respect flags like `ALLOW_PUBLIC_COLLECTIONS` without a round
  trip. Only public-safe keys cross the boundary.

---

## Design system

Dark mode is not a toggle — the app is always dark (`<html className="dark">`).

| Token            | Font          | Used for        |
| ---------------- | ------------- | --------------- |
| `--font-heading` | Outfit        | Headings        |
| `--font-sans`    | Space Grotesk | Body text       |
| `--font-mono`    | Space Mono    | Code, keys, IDs |

Loaded through `next/font/google`, so they are self-hosted at build time — which is why the
CSP can keep `font-src 'self'`.

Styling is **Tailwind CSS v4** with the theme in `app/globals.css`. Components come from
**shadcn/ui** (Radix primitives) in `components/ui/` — regenerate them with the shadcn CLI
rather than editing by hand.

### Notable shared components

| Component              | Purpose                                                                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SafeImage`            | Takes an **ordered list** of URLs and falls through on error to the next, then to a muted placeholder. Steam CDN art is unreliable per-app; this is why. |
| `StatCard`             | Metric tile used across library and admin                                                                                                                |
| `MemberList`           | Shared member management for collections and vaults                                                                                                      |
| `MultiSelectCombobox`  | Filter control in the explorer toolbar                                                                                                                   |
| `ExpandablePills`      | Tag/category display that collapses past a threshold                                                                                                     |
| `ReviewScoreCircle`    | Steam review score visualisation                                                                                                                         |
| `Shimmer` / `Skeleton` | Loading placeholders                                                                                                                                     |
| `ActionResultAlert`    | Renders a `next-safe-action` result as an alert                                                                                                          |

**Always use `SafeImage` for Steam art.** Remote hosts are allowlisted in
`next.config.ts` (`steamcdn-a.akamaihd.net`, `cdn.cloudflare.steamstatic.com`,
`cdn.akamai.steamstatic.com`, `avatars.steamstatic.com`, `shared.akamai.steamstatic.com`,
`media.steampowered.com`) and mirrored in the CSP `img-src` directive — a new host must be
added in both places.

---

## Pages

| Route                      | Access          | What it shows                                                 |
| -------------------------- | --------------- | ------------------------------------------------------------- |
| `/`                        | public          | Landing / Steam sign-in                                       |
| `/library`                 | session         | Owned games, playtime, recently played, sync status           |
| `/explore`                 | session         | Catalog explorer with full-text search and filters            |
| `/achievements`            | session         | Completion overview across the library                        |
| `/achievements/[id]`       | session         | Per-game achievement list                                     |
| `/collections`             | session         | Owned and joined collections                                  |
| `/collections/[id]`        | member          | Collection detail                                             |
| `/collections/p/[id]`      | **public**      | Public collection by slug — no session required               |
| `/vaults`                  | session         | Owned and joined vaults                                       |
| `/vaults/[id]`             | member + unlock | Vault detail behind the auth gate                             |
| `/vaults/shared`           | session         | Shares you have received                                      |
| `/vaults/shared/[shareId]` | recipient       | Claim or request keys                                         |
| `/vaults/claim/[token]`    | session         | Redeem a share link                                           |
| `/settings`                | session         | Privacy toggles, account deletion                             |
| `/admin/*`                 | admin           | Jobs, users, invite codes, configuration, vaults, collections |

`/collections/p/` is the only public-prefixed route in the middleware; the page itself still
verifies the collection is `PUBLIC`.

---

## Performance patterns

**Virtualized tables.** The library and explorer use TanStack Table with TanStack Virtual.
`UI_GAME_LIBRARY_PRERENDERED_ROWS` (default 2) controls how many rows render outside the
viewport — higher means fewer visible gaps while scrolling, at the cost of more DOM nodes.

**React Compiler.** Enabled in `next.config.ts` (`reactCompiler: true`), so memoization is
largely automatic. Reach for manual `useMemo`/`useCallback` only when profiling justifies it.

**SWR defaults.** `useServerQuery` merges these unless overridden: `revalidateOnFocus`,
`dedupingInterval: 2000`, `shouldRetryOnError: false`, `keepPreviousData: true`. It also
exposes two derived flags worth using:

- `isInitialLoading` — first load, nothing cached → render a full skeleton;
- `isRevalidating` — refreshing in the background over stale data → render an
  "updating" affordance rather than a skeleton.

**Selective columns.** Server queries select only the fields the client needs; query
results cross the network.

---

## Real-time updates

`useJobStream(jobId)` opens an `EventSource` against
`/api/jobs/{id}/status/stream` and yields job snapshots. The route polls the database every
2 s, sends a keep-alive every 15 s, and closes after 30 minutes or when the job reaches a
terminal state.

Used by the library import progress bar and the admin job detail page.

---

## Client-side logging

`lib/browser-logger.ts` batches client log entries and POSTs them to `/api/logs`, which
forwards them through the server logger to your OTLP collector. Records are stamped with
`log.source: "browser"`, so browser errors sit alongside server records in one backend.

`console.log` is forbidden anywhere in the codebase — use the logger.

---

## Conventions

**Never import server-only modules from a Client Component.** `lib/prisma.ts`,
`lib/jobs.ts` and friends are marked `server-only` and will fail the build if pulled into a
client bundle.

**One Prisma client.** Import the singleton from `lib/prisma.ts`; never construct
`PrismaClient` directly.

**Structured logging.** `logger.child("layer.module:operation")`, with the request id
flowing from the middleware.

**Feature flags on both sides.** Server code reads `getSetting(AppSettingKey.…)`; client
code reads the public subset from `AppSettingsProvider`.

**Import order** is enforced by `eslint-plugin-simple-import-sort`; unused imports are
removed by `eslint-plugin-unused-imports`. Formatting is Prettier — 4-space indent, and
`npm run format:check` gates CI.

---

## Related pages

- **[Server Actions & Queries](Server-Actions-and-Queries)** — the callable surface
- **[HTTP API](HTTP-API)** — route handlers and SSE contracts
- **[Development](Development)** — scripts, conventions, hard rules
- **[Configuration](Configuration)** — the flags this UI reacts to