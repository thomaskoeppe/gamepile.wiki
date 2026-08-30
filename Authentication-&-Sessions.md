GamePile has exactly one identity provider: **Steam OpenID 2.0**. There are no passwords,
no email, no OAuth apps to register — just a Steam Web API key. Sessions are opaque
server-side records; there is no JWT anywhere in the system.

---

## The login flow

```mermaid
sequenceDiagram
    autonumber
    participant U as Browser
    participant W as GamePile /api/auth/signin
    participant S as steamcommunity.com
    participant C as GamePile /api/auth/callback
    participant D as PostgreSQL
    participant Q as Job queue

    U->>W: GET /api/auth/signin?redirect=/library
    W->>W: sanitizePostAuthRedirect()
    W-->>U: 302 → Steam OpenID (return_to = /api/auth/callback)
    U->>S: authenticate
    S-->>C: 302 with openid.* params
    C->>S: POST check_authentication
    S-->>C: is_valid:true
    C->>C: extract steamId from openid.claimed_id
    C->>S: GetPlayerSummaries (profile)
    C->>D: transaction: upsert user, check invite/signup rules
    Note over C,D: if this is user #1 → promote to ADMIN
    C->>Q: enqueue IMPORT_USER_LIBRARY (new users)
    C->>D: create Session row (hashed token)
    C-->>U: Set-Cookie __session + 302 → /library
```

### 1. Sign-in redirect — `GET /api/auth/signin`

Builds a Steam OpenID 2.0 `checkid_setup` URL with `return_to` pointing at
`/api/auth/callback` on `WEB_APP_URL`, carrying the sanitized post-login path.

### 2. Verification — `GET /api/auth/callback`

The callback does **not** trust the parameters Steam sent. It replays every `openid.*`
parameter back to Steam with `openid.mode=check_authentication` and only proceeds when the
response contains `is_valid:true`. The 64-bit Steam ID is then extracted from
`openid.claimed_id` with a strict pattern (`https://steamcommunity.com/openid/id/<digits>`).

Anything that fails redirects to `/?error=verification_failed`; a failed profile fetch
gives `/?error=profile_fetch_failed`.

### 3. Account resolution — one transaction

Everything account-related happens inside a single Prisma transaction, retried up to
**three times** on a serialization conflict (`P2034`):

- **Existing user** → profile fields (`username`, `avatarUrl`, `profileUrl`) and
  `lastLogin` are refreshed.
- **New user, signup open** → account created.
- **New user, signup closed** → the invite code path (below), or the transaction throws
  and login is refused.
- **First user ever** → if `user.count()` is exactly `1` immediately after creation, the
  role is promoted to `ADMIN` in the same transaction. This is the entire admin bootstrap.

New users get an `IMPORT_USER_LIBRARY` job enqueued before they see their library.

### 4. Session issue

A 32-byte random token is generated, **hashed** before storage, and written to an
`httpOnly` cookie.

---

## Sessions

| Property     | Value                                                      |
| ------------ | ---------------------------------------------------------- |
| Cookie name  | `WEB_SESSION_COOKIE_NAME`, default `__session`             |
| Token        | 32 random bytes, hex; **stored hashed** in `Session.token` |
| `httpOnly`   | yes                                                        |
| `secure`     | yes when `NODE_ENV=production`                             |
| `sameSite`   | `lax`                                                      |
| Lifetime     | `WEB_SESSION_DURATION_DAYS`, default **7 days**            |
| Idle timeout | `SESSION_TIMEOUT_SECONDS` app setting, default **12 h**    |
| Recorded     | `userAgent`, `ipAddress`, `lastActivity`                   |

Validation on every request:

1. look the hashed token up in `Session`;
2. if `expiresAt` has passed, **delete the row** and treat the request as anonymous;
3. if the user no longer exists, reject;
4. refresh `lastActivity` — but only when it is more than **5 minutes** stale, so a busy
   session does not write on every request.

Sessions are per-device: a user may hold many, and signing out deletes only the current one.
Deleting a user cascades their sessions away.

`GET /api/session` returns the current session in client-safe form; `/api/auth/signout`
deletes the row and clears the cookie.

---

## The middleware — `packages/web/proxy.ts`

Every request except health probes passes through it.

```mermaid
flowchart TD
    A[request] --> B{health route?}
    B -->|yes| Z[pass through untouched]
    B -->|no| C[read session cookie]
    C --> D[consume global rate limit<br/>anon 30/min · auth 300/min]
    D -->|over limit| E[429 + Retry-After]
    D --> F[attach CSP + x-request-id]
    F --> G{route class}
    G -->|public| H[continue]
    G -->|public prefix<br/>/collections/p/| H
    G -->|auth route /| H
    G -->|protected, no session| I[redirect to /]
    G -->|protected, session| H
```

**Health routes bypass everything.** `/api/health/ready` and `/api/v1/heartbeat` are matched
first and returned untouched — a probe redirected to a login page or throttled to 429 would
mark a healthy container as failing.

**Route classes:**

| Class           | Members                                                  |
| --------------- | -------------------------------------------------------- |
| Public routes   | `/api/auth/callback`, `/api/auth/signin`, `/api/session` |
| Public prefixes | `/collections/p/` (public collection pages)              |
| Auth routes     | `/` (the landing/login page)                             |
| Protected       | everything else — no session means a redirect to `/`     |

Access _within_ a public route is still enforced downstream: only `PUBLIC` collections are
readable anonymously, checked at the page and query level.

**Every response carries a CSP:**

```
default-src 'self'
script-src 'self' 'unsafe-inline' https://va.vercel-scripts.com   (+ 'unsafe-eval' in dev)
style-src 'self' 'unsafe-inline'
img-src 'self' data: blob: <Steam CDN hosts> https://placehold.co
connect-src 'self' https://vitals.vercel-insights.com https://video.akamai.steamstatic.com
media-src 'self' data: blob: https://video.akamai.steamstatic.com
font-src 'self'
object-src 'none'
base-uri 'self'
form-action 'self'
frame-ancestors 'none'
upgrade-insecure-requests   (production only)
```

A fresh `x-request-id` UUID is attached to both the forwarded request and the response, and
is picked up by the structured logger so a request can be traced end to end.

---

## Open redirect protection

`sanitizePostAuthRedirect()` (`lib/auth/redirect.ts`) is applied to the `redirect`
parameter on both sign-in and callback. It rejects anything that is not a same-site path
and falls back to `/library`:

- must start with `/`, and must not start with `//`;
- the path must match an allowlist: `/`, `/library`, `/dashboard`, `/explore`,
  `/collections`, `/settings`, `/vaults`, `/admin` (exact or as a path prefix);
- the query string is preserved, the rest is discarded.

---

## Rate limiting

Redis-backed (`rate-limiter-flexible`), configured in `lib/auth/rate-limit.ts`. All windows
are 60 seconds.

| Limiter                   | Key prefix             | Points | Block | Applies to                           |
| ------------------------- | ---------------------- | ------ | ----- | ------------------------------------ |
| `globalAnonLimiter`       | `rl:global:anon`       | 30     | —     | Every anonymous request (middleware) |
| `globalAuthLimiter`       | `rl:global:auth`       | 300    | —     | Every authenticated request          |
| `actionAnonLimiter`       | `rl:action:anon`       | 15     | —     | Unauthenticated Server Actions       |
| `actionAuthLimiter`       | `rl:action:auth`       | 60     | —     | Authenticated Server Actions         |
| `authEndpointLimiter`     | `rl:auth`              | 10     | 30 s  | Login and callback — IP only         |
| `searchLimiter`           | `rl:search`            | 40     | —     | `/api/search`                        |
| `publicCollectionLimiter` | `rl:public:collection` | 30     | —     | Anonymous public-collection reads    |

Authenticated limits key on the user; anonymous limits key on the client IP, resolved from
`x-forwarded-for` / `x-real-ip`. Exceeding a limit returns `429` with `Retry-After`.

The auth endpoint limiter is the strict one: 10 attempts a minute per IP, then a 30-second
block, which is what stands between the OpenID callback and an automated hammering.

---

## Authorization tiers

Three `next-safe-action` clients, defined in `server/actions.ts`, each layering on the last:

| Client                    | Requires         | Context            | Rate limiter         |
| ------------------------- | ---------------- | ------------------ | -------------------- |
| `actionClientWithoutAuth` | nothing          | —                  | anonymous action     |
| `actionClientWithAuth`    | a valid session  | `ctx.user`         | authenticated action |
| `actionClientWithAdmin`   | `role === ADMIN` | `ctx.user` (admin) | authenticated action |

Read paths use the mirror-image `queryClientWithAuth` / `queryClientWithoutAuth` from
`server/query.ts`. Route handlers that need admin call `requireAdmin()` from
`lib/auth/admin.ts`, which throws `Unauthorized` (no session) or `Forbidden` (wrong role).

**Bypassing these clients for a server action is a hard rule violation.** See
**[Server Actions & Queries](Server-Actions-and-Queries)**.

---

## Roles

| Role    | Capabilities                                                                                                                      |
| ------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `USER`  | Own library, collections, vaults and shares; join others' collections and vaults when invited.                                    |
| `ADMIN` | Everything a user can do, plus `/admin`: jobs, users and roles, invite codes, vaults, collections, and the runtime feature flags. |

Admin power over _other people's_ resources is itself gated by app settings —
`ADMIN_CAN_DELETE_ANY_VAULT`, `ADMIN_CAN_DELETE_ANY_COLLECTION`,
`ADMIN_CAN_CHANGE_RESOURCE_OWNER` — so an admin is not implicitly an owner of everything.

The first registered account becomes `ADMIN` automatically; afterwards roles change only
through `/admin/users`.

---

## Invite codes

When `ALLOW_USER_SIGNUP=false` and `ALLOW_INVITE_CODE_GENERATION=true`, registration
requires a code:

```
/api/auth/signin?invite_code=<code>
```

Validation happens **inside the account-creation transaction**: the code must exist, must
not have expired, and must have uses remaining (`maxUses` minus recorded usages). The
`InviteCodeUsage` row is written in the same transaction, which is what makes a limited-use
code safe against concurrent redemption.

Failure modes surface as redirect errors: `invite_codes_disabled`, `no_invite_code`,
`invalid_invite_code`.

---

## Vault access is a separate gate

Being logged in does **not** unlock a key vault. Vault authentication issues its own
short-lived, HMAC-signed, per-vault cookie and has its own lockout policy — see
**[Key Vaults & Sharing](Key-Vaults-and-Sharing)**.

---

## Security summary

- Steam OpenID responses are re-verified against Steam; claimed IDs are pattern-matched.
- Session tokens are 256-bit random and stored hashed — a database leak does not yield usable cookies.
- Cookies are `httpOnly`, `sameSite=lax`, and `secure` in production.
- Expired sessions are deleted on sight rather than merely rejected.
- Post-auth redirects are allowlisted; open redirects are not possible.
- Rate limits exist at the edge, per action, and per sensitive endpoint.
- A strict CSP with `frame-ancestors 'none'` ships on every response.
- Admin bootstrap is atomic and cannot be raced by a second signup.
- Server Actions verify the request origin against `WEB_APP_URL` / `WEB_ALLOWED_ORIGINS`.