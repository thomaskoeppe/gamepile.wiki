The schema lives in a single file — [`prisma/schema.prisma`](https://github.com/thomaskoeppe/gamepile/blob/main/prisma/schema.prisma) — and generates **two** Prisma clients:

| Generator       | Output                                 | Consumed by       |
| --------------- | -------------------------------------- | ----------------- |
| `client_web`    | `packages/web/prisma/generated`        | `packages/web`    |
| `client_worker` | `packages/worker/src/prisma/generated` | `packages/worker` |

Regenerate both with `npm run db:generate`. **Never edit files under `prisma/generated/`** —
they are overwritten on every generate.

Engine: **PostgreSQL 17**. IDs are CUIDs except `Game`, `GameScreenshot`/`GameVideo` foreign
keys and `FailedChildJob.gameId`, which use native UUIDs (`gen_random_uuid()`).

---

## Entity map

```mermaid
erDiagram
    User ||--o{ Session : has
    User ||--o| UserSettings : has
    User ||--o{ UserGame : owns
    User ||--o{ Collection : creates
    User ||--o{ KeyVault : creates
    User ||--o{ CollectionUser : "member of"
    User ||--o{ KeyVaultUser : "member of"
    User ||--o{ InviteCode : creates
    User ||--o{ Job : triggers

    Game ||--o{ UserGame : "in library"
    Game ||--o{ Achievement : defines
    Game ||--o{ GameScreenshot : has
    Game ||--o{ GameVideo : has
    Game }o--o{ Tag : tagged
    Game }o--o{ Category : categorised
    Game ||--o{ CollectionGame : "listed in"
    Game ||--o{ KeyVaultGame : "key for"

    UserGame ||--o{ UserGameAchievement : unlocked
    Achievement ||--o{ UserGameAchievement : unlocked

    Collection ||--o{ CollectionUser : members
    Collection ||--o{ CollectionGame : games

    KeyVault ||--o{ KeyVaultUser : members
    KeyVault ||--o{ KeyVaultGame : keys
    KeyVault ||--o{ VaultShare : shares

    VaultShare ||--o{ VaultShareGame : includes
    VaultShare ||--o{ VaultShareRecipient : "sent to"
    VaultShare ||--o{ VaultShareLink : links
    VaultShare ||--o{ VaultShareRequest : requests
    VaultShareLink ||--o{ VaultShareLinkUsage : claimed
    KeyVaultGame ||--o{ VaultShareGame : "offered as"
    KeyVaultGame ||--o{ VaultShareRequest : "requested as"

    InviteCode ||--o{ InviteCodeUsage : redeemed

    Job ||--o{ JobLog : logs
    Job ||--o{ FailedChildJob : failures
```

---

## Enums

| Enum                      | Values                                                                                                                                                               | Used by                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| `Platform`                | `WINDOWS`, `LINUX`, `MAC`                                                                                                                                            | `Game.platforms`           |
| `GameType`                | `GAME`, `DLC`, `DEMO`, `MOD`, `ADVERTISING`, `UNKNOWN`                                                                                                               | `Game.type`                |
| `CollectionVisibility`    | `PRIVATE`, `PUBLIC`                                                                                                                                                  | `Collection.type`          |
| `KeyVaultAuthType`        | `NONE`, `PIN`, `PASSWORD`                                                                                                                                            | `KeyVault.authType`        |
| `VaultShareMode`          | `DIRECT`, `REQUEST`                                                                                                                                                  | `VaultShare.mode`          |
| `VaultShareRequestStatus` | `PENDING`, `APPROVED`, `DENIED`                                                                                                                                      | `VaultShareRequest.status` |
| `UserRole`                | `USER`, `ADMIN`                                                                                                                                                      | `User.role`                |
| `AppSettingKey`           | 26 keys — see **[Configuration](Configuration#app-settings-runtime-feature-flags)**                                                                                  | `AppSetting.key`           |
| `JobType`                 | `SYNC_STEAM_GAMES`, `SYNC_STEAM_TAGS`, `SYNC_STEAM_CATEGORIES`, `IMPORT_USER_LIBRARY`, `IMPORT_USER_ACHIEVEMENTS`, `REFRESH_GAME_DETAILS`, `INTERNAL_SCHEDULED_TASK` | `Job.type`                 |
| `JobStatus`               | `QUEUED`, `ACTIVE`, `COMPLETED`, `PARTIALLY_COMPLETED`, `FAILED`, `CANCELED`                                                                                         | `Job.status`               |

---

## Identity and accounts

### `User`

The central entity. Authentication is Steam-only, so `steamId` is unique and indexed.
Carries a `role` (`USER` | `ADMIN`), Steam profile mirror fields (`username`, `avatarUrl`,
`profileUrl`) refreshed on every login, and `lastLogin`.

Relations fan out to sessions, library, owned collections and vaults, memberships in other
people's collections and vaults, invite codes created and redeemed, and triggered jobs.

### `Session`

Server-side sessions — there is no JWT. Each row holds an opaque unique `token`,
`expiresAt` (indexed for TTL sweeps), `lastActivity`, plus `userAgent` and `ipAddress` for
audit. Cascade-deleted with the user.

### `UserSettings`

One-to-one with `User`, created with defaults at signup. Three privacy toggles:
`privacyAllowVaultInvites`, `privacyAllowCollectionInvites`, `privacyAllowProfileView`.

---

## Catalog

### `Game`

The canonical, shared catalog populated from Steam. One row serves every user.

| Group     | Fields                                                                                       |
| --------- | -------------------------------------------------------------------------------------------- |
| Identity  | `id` (UUID), `appId` (unique Steam App ID), `name`, `type`                                   |
| Copy      | `description`, `shortDescription`, `fullDescription`                                         |
| Credits   | `developers[]`, `publishers[]`, `franchises[]`, `releaseDate`                                |
| Art       | `headerImageUrl`, `capsuleImageUrl`, `libraryCapsuleUrl`, `libraryHeroUrl`, `heroCapsuleUrl` |
| Reviews   | `reviewScore`, `reviewPercentage`, `reviewCount`, `reviewScoreLabel`                         |
| Flags     | `isFree`, `isEarlyAccess`, `steamDeckCompat`, `platforms[]`                                  |
| Freshness | `detailsFetchedAt`, `achievementsFetchedAt`, `steamLastModified`                             |
| Search    | `search_vector` — PostgreSQL `tsvector`, **GIN**-indexed                                     |

The freshness columns drive refresh decisions: `steamLastModified` comes from Steam's
app list and tells the sync whether anything changed; `detailsFetchedAt` versus
`WORKER_GAME_DETAILS_REFRESH_DAYS` decides whether a record is stale.

### `Tag` / `Category`

Lookup tables keyed by Steam's own integer IDs (`tagId`, `categoryId`), each many-to-many
with `Game`. Synced by their own scheduled jobs so the join tables reference stable rows.

### `GameScreenshot` / `GameVideo`

Media attached to a game, unique on `(gameId, url)` so re-syncs are idempotent. Videos
carry an optional `title`.

### `Achievement`

Per-game achievement definitions from the Steam schema: internal `name`, `displayName`,
`description`, `icon`, `icongray`, and `hidden` for secret achievements. Unique on
`(gameId, name)`.

---

## Library

### `UserGame`

The per-user overlay on the shared catalog. Unique on `(userId, gameId)`; carries
`playtime` and `playtime2Weeks` in minutes.

### `UserGameAchievement`

A specific user unlocking a specific achievement, with `achievedAt`. Unique on
`(userGameId, achievementId)`. Note it hangs off `UserGame`, not `User` — removing a game
from a library removes its unlocks with it.

---

## Collections

### `Collection`

A user-owned list of games with a `name`, optional `description`, an optional unique
`slug` for public URLs, and `type` (`PRIVATE` | `PUBLIC`).

### `CollectionUser`

Membership junction. Records `user`, `addedBy`, `addedAt` and a `canModify` permission
flag, so who invited whom is auditable.

### `CollectionGame`

Game membership junction with optional per-entry `notes` and the `addedBy` user.

---

## Key vaults

### `KeyVault`

A container for activation keys. Unique on `(createdById, name)` — names are unique per
owner, not globally — plus an optional globally unique `slug`.

Crypto columns:

| Column                      | Meaning                                                                 |
| --------------------------- | ----------------------------------------------------------------------- |
| `authType`                  | `NONE`, `PIN` or `PASSWORD`                                             |
| `authHash` / `authSalt`     | PBKDF2-SHA512 verifier for the passphrase — never the passphrase itself |
| `keySalt`                   | **Separate** salt used to derive the AES key-wrapping key               |
| `encryptedVaultKey`         | The random 256-bit vault key, AES-256-GCM wrapped under the passphrase  |
| `recoveryEncryptedVaultKey` | The same vault key wrapped under the one-time recovery key              |
| `recoveryKeyHash`           | Verifier for the recovery key                                           |

The separate `keySalt` is deliberate: the verification hash and the wrapping key must be
cryptographically independent. See **[Key Vaults & Sharing](Key-Vaults-and-Sharing)**.

### `KeyVaultUser`

Membership with three permission flags: `canRedeem`, `canCreate`, `canShare` (all default
`false`). Unique on `(keyVaultId, userId)`.

### `KeyVaultGame`

A single stored key. `key` holds the ciphertext (`iv:authTag:ciphertext`) for protected
vaults or plaintext for `NONE` vaults; `hashedKey` is a SHA-512 fingerprint used for
deduplication — unique on `(keyVaultId, hashedKey)`. `originalName` preserves the name as
entered, decoupled from the optional `Game` relation, so an unmatched key stays usable
until housekeeping resolves it. Redemption is tracked with `redeemed`, `redeemedAt` and
`redeemedBy` (`SetNull` on delete, so history survives account removal).

---

## Vault sharing

### `VaultShare`

A publication of a subset of a vault's keys. `mode` is `DIRECT` (recipients claim keys
themselves) or `REQUEST` (recipients ask, owner approves). `maxKeys` caps the share
overall; `enabled` switches it off without deleting it.

A share carries its **own** passphrase gate mirroring `KeyVault`'s: `authHash`, `authSalt`,
`keySalt` and `encryptedVaultKey` — the vault key re-wrapped under the share passphrase, so
a recipient can decrypt shared keys without ever learning the vault's own passphrase.
`null` for `NONE` vaults.

### `VaultShareGame`

Which `KeyVaultGame` rows the share exposes. Unique on `(shareId, keyVaultGameId)`.

### `VaultShareRecipient`

A named recipient, with an optional per-recipient `maxKeys` on top of the share-wide cap.
`userId` is nullable, so a recipient slot can exist before it is bound to an account.

### `VaultShareLink` / `VaultShareLinkUsage`

Revocable share links with a unique `token`, optional `maxUses` and `expiresAt`. Usage is
unique on `(linkId, usedById)` — one claim per user per link.

### `VaultShareRequest`

A request for a specific key in `REQUEST` mode: `status` (`PENDING`/`APPROVED`/`DENIED`),
`requestedBy`, `resolvedBy` (`SetNull`) and `resolvedAt`. Unique on
`(keyVaultGameId, requestedById)` — one outstanding request per key per user.

---

## Invites

### `InviteCode`

`code` defaults to `dbgenerated("substring(md5(random()::text), 1, 8)")` — an 8-character
code generated **in the database**, avoiding a round-trip to application code. Optional
`expiresAt` and `maxUses`.

### `InviteCodeUsage`

One row per redemption: which user, when. Written inside the same transaction that creates
the user, so a limited-use code cannot be over-redeemed by concurrent signups.

---

## Jobs

### `Job`

The durable record of a background task. `type` and `status` from the enums above, plus:

| Field                                                     | Purpose                                                      |
| --------------------------------------------------------- | ------------------------------------------------------------ |
| `progress`, `processedItems`, `totalItems`, `failedItems` | Progress tracking surfaced in the UI and over SSE            |
| `allItemsQueued`                                          | Fan-out is complete — distinguishes "queuing" from "waiting" |
| `claimedBy`                                               | Worker instance that owns it (indexed, used by recovery)     |
| `startedAt`, `finishedAt`, `errorMessage`                 | Timing and failure capture                                   |
| `userId`                                                  | Triggering user, `SetNull` on delete                         |

Indexed on `status`, `claimedBy`, `userId` and `type`.

### `JobLog`

Append-only log lines attached to a job: `level`, `message`, `timestamp`. This is what the
admin job detail page streams.

### `FailedChildJob`

Per-item failures inside a batch — the Steam `appId`, the internal `gameId`, the
`errorMessage` and the number of `attempts`. This is why a job can end
`PARTIALLY_COMPLETED` instead of `FAILED`: the parent succeeded, some children did not.

### `AppSetting`

Key-value store of runtime feature flags. `key` is the `AppSettingKey` enum (unique),
`value` is `Json`. Absent keys fall back to compiled-in defaults.

---

## Design patterns worth knowing

**Dual-client generation.** One schema, two clients, independent deployment.

**Soft-coupled audit trails.** `KeyVaultGame.redeemedBy`, `VaultShareRequest.resolvedById`
and `Job.userId` use `onDelete: SetNull` so history outlives the account. Every
many-to-many junction records `addedBy` as its own relation.

**Search without a search service.** `Game.search_vector` (`tsvector` + GIN) is queried
directly through `lib/search-query.ts`.

**Idempotent media.** `@@unique([gameId, url])` on screenshots and videos means a re-sync
never duplicates rows.

**Fingerprints instead of plaintext lookups.** `KeyVaultGame.hashedKey` (SHA-512) lets the
app detect duplicate keys without ever decrypting them.

**Database-side defaults.** Invite codes and `Game.id` are generated by PostgreSQL, not the
application.

---

## Migrations

SQL files in `packages/web/prisma/migrations/`, applied by the `migrate` image via
`packages/migrate/run-sql-migrations.mjs`:

- applied files tracked in `schema_migrations` with a SHA-256 checksum each,
- one transaction per migration — a failure rolls back cleanly,
- a PostgreSQL advisory lock serialises concurrent migrate containers,
- databases created with Prisma's own `_prisma_migrations` history are bootstrapped on first run,
- **forward-only** — rollback means restoring a backup.

Create one in development with:

```bash
npm run db:migrate:dev -- --name <descriptive_name>
```

Inspect data with `npm run db:studio`.