GamePile's HTTP surface is deliberately small. Most client-server communication goes
through **Server Actions** and **typed server queries** (see
**[Server Actions & Queries](Server-Actions-and-Queries)**); route handlers exist only where
a real HTTP endpoint is required — OAuth callbacks, SSE streams, health probes, log
ingestion and search.

There is **no public REST API** for third-party integration. Every route below except the
health probes requires a valid session cookie.

---

## Route index

| Method   | Path                           | Auth     | Purpose                                 |
| -------- | ------------------------------ | -------- | --------------------------------------- |
| GET      | `/api/auth/signin`             | none     | Redirect to Steam OpenID                |
| GET      | `/api/auth/callback`           | none     | Steam OpenID return, creates session    |
| POST     | `/api/auth/signout`            | session  | Destroy session                         |
| GET      | `/api/session`                 | optional | Current session, client-safe            |
| GET      | `/api/search`                  | session  | Full-text game search                   |
| GET      | `/api/jobs/{id}/status/stream` | owner    | SSE progress for your own job           |
| GET      | `/api/admin/jobs`              | admin    | Paginated job list                      |
| GET      | `/api/admin/jobs/{id}`         | admin    | Job detail                              |
| GET      | `/api/admin/jobs/{id}/stream`  | admin    | SSE job detail + log tail               |
| GET      | `/api/vaults/{id}/auth/status` | session  | Whether the vault is currently unlocked |
| POST     | `/api/vaults/{id}/auth`        | —        | **Deprecated** — always `410`           |
| POST     | `/api/logs`                    | origin   | Browser log ingestion                   |
| GET      | `/api/health/ready`            | none     | Readiness probe                         |
| GET/POST | `/api/v1/heartbeat`            | none     | Liveness probe + version                |

Health routes bypass the middleware entirely — no rate limit, no session check, no redirect.

---

## Authentication

### `GET /api/auth/signin`

Builds a Steam OpenID 2.0 URL and redirects.

| Query         | Type   | Notes                                                                        |
| ------------- | ------ | ---------------------------------------------------------------------------- |
| `redirect`    | string | Post-login path. Sanitized against an allowlist; anything else → `/library`. |
| `invite_code` | string | Carried through to the callback for invite-only registration.                |

Rate limited to **10 requests/min per IP** with a 30-second block.

**Responses:** `302` to `steamcommunity.com`, or `302 /login?error=login_failed`.

### `GET /api/auth/callback`

Steam's return URL. Re-verifies the OpenID response against Steam
(`check_authentication`), fetches the profile, resolves the account in a single retried
transaction, and issues the session cookie.

**Responses**

| Outcome                    | Result                                         |
| -------------------------- | ---------------------------------------------- |
| Success                    | `302` to the sanitized redirect + `Set-Cookie` |
| OpenID verify failed       | `302 /?error=verification_failed`              |
| Profile fetch failed       | `302 /?error=profile_fetch_failed`             |
| Signup closed, invites off | `302 /?error=invite_codes_disabled`            |
| Signup closed, no code     | `302 /?error=no_invite_code`                   |
| Bad/expired/exhausted code | `302 /?error=invalid_invite_code`              |

### `POST /api/auth/signout`

Deletes the session row and clears the cookie. Other sessions for the same user are
unaffected.

### `GET /api/session`

Always `200` — never an error for an anonymous caller.

```jsonc
// authenticated
{ "authenticated": true, "user": { "id": "…", "username": "…", "avatarUrl": "…", "role": "USER" }, "session": { … } }

// anonymous
{ "authenticated": false, "user": null, "session": null }
```

---

## Search

### `GET /api/search`

Full-text search over the shared catalog, backed by `Game.search_vector`
(`tsvector` + GIN).

| Query | Type   | Notes                             |
| ----- | ------ | --------------------------------- |
| `q`   | string | Trimmed; **minimum 2 characters** |

Rate limited to **40 requests/min**, keyed on `user:<id>:ip:<ip>`.

**Responses:** `200` with ranked results · `401` without a session · `429` with
`Retry-After`.

---

## Jobs

### `GET /api/jobs/{id}/status/stream`

Server-Sent Events stream for a job **owned by the caller** — the query filters on both
`id` and `userId`, so you cannot stream someone else's job.

| Property      | Value                                 |
| ------------- | ------------------------------------- |
| Poll interval | 2 s                                   |
| Keep-alive    | 15 s (`: ping`)                       |
| Max duration  | 30 min, then the stream closes itself |
| Log tail      | last 20 `JobLog` lines                |

Frames carry a `JobSnapshot`: id, type, status, `processedItems`, `totalItems`,
`failedItems`, `allItemsQueued`, `startedAt`. The stream ends when the job reaches a
terminal status.

```
Content-Type: text/event-stream
Cache-Control: no-cache, no-transform
Connection: keep-alive
X-Accel-Buffering: no
```

`X-Accel-Buffering: no` matters behind nginx — without it the proxy buffers the stream and
nothing arrives until it closes.

Consume it from the browser with the `useJobStream` hook (`lib/hooks/use-job-stream.ts`).

### `GET /api/admin/jobs`

Paginated job list. Admin only (`403` otherwise).

| Query    | Type    | Default | Notes               |
| -------- | ------- | ------- | ------------------- |
| `page`   | integer | `1`     | Clamped to ≥ 1      |
| `limit`  | integer | `20`    | Clamped to 1–100    |
| `status` | enum    | —       | A valid `JobStatus` |
| `type`   | enum    | —       | A valid `JobType`   |

Invalid enum values are ignored rather than rejected. Ordered by `createdAt` descending.

### `GET /api/admin/jobs/{id}`

Single job with its logs and failed children. `403` non-admin, `404` unknown id.

### `GET /api/admin/jobs/{id}/stream`

Same SSE contract as the user stream, without the ownership filter, and with the log tail
intended for the admin job detail page.

---

## Vaults

### `GET /api/vaults/{id}/auth/status`

Whether the caller currently holds a valid vault access token.

```jsonc
{ "authenticated": true, "authType": "PASSWORD" }
```

- `NONE` vaults always report `authenticated: true` — there is nothing to unlock.
- The token is verified for signature, expiry, **and** that its `vaultId`/`userId` match the
  request. A token minted for another vault or user is rejected.
- `404` if the caller is neither the owner nor a member — the vault's existence is not
  disclosed.

### `POST /api/vaults/{id}/auth` — deprecated

Returns **`410 Gone`**:

```json
{ "error": "Use authenticated server action 'authenticateVault' instead." }
```

Unlocking a vault is a Server Action (`authenticateVault`), which gets Zod validation,
rate limiting and the lockout policy for free.

---

## Logs

### `POST /api/logs`

Receives batched browser logs from `lib/browser-logger.ts` and forwards them through the
server-side logger, so client errors land next to server records in your collector.

Protected by an **origin check**: when an `Origin` header is present it must match
`WEB_APP_URL`'s origin, otherwise `403`.

**Body:** a JSON array of entries, each `{ level, message, context?, error? }`. Entries are
stamped with `log.source: "browser"`.

**Responses:** `200` · `400` invalid JSON or non-array body · `403` disallowed origin.

---

## Health

### `GET /api/health/ready`

Readiness probe that actually exercises dependencies, each under a **3-second timeout**.

```jsonc
{
  "status": "ok",
  "version": "2.4.0",
  "checks": {
    "database": { "status": "ok", "durationMs": 4 },
    "redis": { "status": "ok", "durationMs": 1 },
    "settings": { "status": "ok", "durationMs": 0 },
  },
}
```

- `200` — database (`SELECT 1`) and Redis (`PING`) both healthy.
- `503` — at least one is down; the body names which and why.
- **App settings falling back to defaults is reported but does not fail readiness** — the
  app still serves, so it is a degraded state rather than an outage.

The check never throws: a readiness probe that returns `500` tells an operator nothing.

### `GET|POST /api/v1/heartbeat`

Liveness only. Also reports the running version, so operators can confirm which release is
live after an upgrade.

```json
{ "message": "Heartbeat OK", "version": "2.4.0" }
```

---

## Conventions

**Errors** are `{ "error": "<message>" }` with an appropriate status. Internal details are
logged, not returned.

**Rate limiting** returns `429` with `Retry-After` in seconds. See
**[Authentication & Sessions](Authentication-and-Sessions#rate-limiting)** for every limiter.

**Request correlation** — the middleware attaches an `x-request-id` UUID to both the
forwarded request and the response; the structured logger picks it up so one request can be
traced across services.

**Route handlers are not the extension point.** New client-callable functionality belongs in
a Server Action or a server query, where auth tiers, Zod validation and rate limiting are
already wired.