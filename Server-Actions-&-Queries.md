GamePile splits its server-callable surface in two:

| Direction     | Mechanism            | Library            | Location              |
| ------------- | -------------------- | ------------------ | --------------------- |
| **Mutations** | Server Actions       | `next-safe-action` | `server/actions/*.ts` |
| **Reads**     | Typed server queries | in-house wrapper   | `server/queries/*.ts` |

Both apply Zod validation, session resolution, role checks, rate limiting and structured
logging before your handler body runs.

> **Hard rule** Never bypass these clients for a server action. A bare `"use server"`
> function has no auth gate, no rate limit and no input validation.

---

## Action clients

Defined in [`server/actions.ts`](https://github.com/thomaskoeppe/gamepile/blob/main/packages/web/server/actions.ts). Each is middleware layered on a shared `createSafeActionClient`.

| Client                    | Requires         | Provides           | Rate limiter          | On failure                             |
| ------------------------- | ---------------- | ------------------ | --------------------- | -------------------------------------- |
| `actionClientWithoutAuth` | nothing          | —                  | anonymous, 15/min     | throws the limiter's message           |
| `actionClientWithAuth`    | valid session    | `ctx.user`         | authenticated, 60/min | `Not authorized. Please log in…`       |
| `actionClientWithAdmin`   | `role === ADMIN` | `ctx.user` (admin) | authenticated, 60/min | `Forbidden. Admin access is required.` |

Each tier logs at `debug` on entry and `warn` on rejection, under
`server.actions:unauthenticated` / `:authenticated` / `:admin`.

### Anatomy of an action

```ts
export const renameCollection = actionClientWithAuth
  .inputSchema(z.object({ collectionId: z.cuid(), name: z.string().min(1).max(100) }))
  .action(
    withLogging(
      async ({ parsedInput: { collectionId, name }, ctx }, { log }) => {
        log.info("Renaming collection", { userId: ctx.user.id, collectionId });
        // ownership check, then mutate
        return { success: true };
      },
      { namespace: "server.actions.collections:renameCollection" },
    ),
  );
```

`withLogging` (`lib/with-logging.ts`) injects a namespaced logger as a second argument.
The namespace convention is `<layer>.<module>:<action>`.

**Authorization is per-resource, not just per-tier.** Every action re-checks ownership or
membership in its own query — `actionClientWithAuth` proves _who_ you are, never _what_ you
may touch.

### Anatomy of a query

```ts
export const getVaultDetail = queryClientWithAuth
  .inputSchema(z.object({ vaultId: z.string() }))
  .query(async ({ parsedInput: { vaultId }, ctx }) => {
    /* … */
  });
```

Queries never throw at the boundary. They return a discriminated union:

```ts
type QueryResult<T> = { success: true; data: T } | { success: false; error: string };
```

Validation errors return the joined Zod messages; unexpected errors are logged with the
stack and returned as the generic `"An unexpected error occurred."` — internals are never
leaked to the client.

Consume them from client components with the `useServerQuery` hook
(`lib/hooks/use-server-query.ts`), or call them directly from a Server Component.

---

## Actions by domain

### Collections — `server/actions/collections.ts`

| Action              | Notes                                                              |
| ------------------- | ------------------------------------------------------------------ |
| `createCollection`  | Enforces `MAX_COLLECTIONS_PER_USER` and `ALLOW_PUBLIC_COLLECTIONS` |
| `renameCollection`  | Owner only                                                         |
| `setCollectionSlug` | Public URL slug; globally unique                                   |
| `deleteCollection`  | Owner only                                                         |

### Collection members — `server/actions/collection-members.ts`

| Action                     | Notes                                                  |
| -------------------------- | ------------------------------------------------------ |
| `addUserToCollection`      | Respects the invitee's `privacyAllowCollectionInvites` |
| `removeUserFromCollection` | Owner, or the member removing themselves               |

### Collection games — `server/actions/collection-games.ts`

`addGameToCollection` · `removeGameFromCollection` · `toggleGameInCollection` — all require
ownership or `canModify`.

### Vaults — `server/actions/vaults/`

| Action                   | File             | Notes                                                                 |
| ------------------------ | ---------------- | --------------------------------------------------------------------- |
| `createVault`            | `create.ts`      | Generates the vault key, wraps it, emits the one-time recovery key    |
| `authenticateVault`      | `auth.ts`        | Verifies the secret, applies lockout, issues the 15-min access cookie |
| `changeVaultCredentials` | `credentials.ts` | Gated by `VAULT_ALLOW_PASSWORD_CHANGE`; re-wraps the vault key        |
| `renameVault`            | `manage.ts`      | Owner only                                                            |
| `setVaultSlug`           | `manage.ts`      | Globally unique slug                                                  |
| `deleteVault`            | `manage.ts`      | Gated by `ALLOW_VAULT_DELETION`                                       |

### Vault keys — `server/actions/vault-keys.ts`

| Action             | Notes                                                                  |
| ------------------ | ---------------------------------------------------------------------- |
| `getDecryptedKey`  | Single key; requires the vault secret for protected vaults             |
| `getDecryptedKeys` | Bulk reveal                                                            |
| `redeemKey`        | Requires `canRedeem`                                                   |
| `redeemKeys`       | Bulk redeem                                                            |
| `unredeemKey`      | Reverses a redemption                                                  |
| `importKeys`       | Bulk import; requires `canCreate`, deduplicated by SHA-512 fingerprint |

### Vault members — `server/actions/vault-users.ts`

`addUserToVault` (respects `privacyAllowVaultInvites` and `DISABLE_VAULT_SHARING`) ·
`removeUserFromVault`.

### Vault sharing — `server/actions/vault-shares.ts`

| Action                      | Notes                                                                           |
| --------------------------- | ------------------------------------------------------------------------------- |
| `createVaultShare`          | Owner unlocks the vault; the vault key is re-wrapped under the share passphrase |
| `updateVaultShare`          | Mode, caps, enabled state                                                       |
| `deleteVaultShare`          | Removes the share and its links                                                 |
| `createVaultShareLink`      | Optional `maxUses` and `expiresAt`                                              |
| `revokeVaultShareLink`      | Immediate revocation                                                            |
| `inviteUserToVaultShare`    | Named recipient with an optional per-recipient cap                              |
| `removeVaultShareRecipient` | —                                                                               |
| `claimVaultShareLink`       | Binds a link to the current user; one claim per user per link                   |
| `claimSharedKey`            | `DIRECT` mode; caps and single-use redemption enforced in one transaction       |
| `requestSharedGame`         | `REQUEST` mode; one outstanding request per key per user                        |
| `resolveShareRequest`       | Owner or `canShare` member approves/denies                                      |
| `revealApprovedKey`         | Recipient decrypts an approved key with the share passphrase                    |

Every passphrase-taking action here goes through the same lockout counter as vault unlock,
keyed `vault-share-lockout:<userId>:<shareId>`.

### Library — `server/actions/library.ts`

`resyncLibrary` — refuses while a sync is `QUEUED`/`ACTIVE` for the user, and during the
`LIBRARY_MANUAL_RESYNC_COOLDOWN_MINUTES` window after the last **successful** import.
Failed imports start no cooldown.

### User settings — `server/actions/user-settings.ts`

`updatePrivacySettings` (the three privacy toggles) · `deleteAccount` (gated by
`ALLOW_USER_ACCOUNT_DELETION`; cascades sessions, library, memberships, while `SetNull`
relations preserve audit history).

### Invite codes — `server/actions/invite-codes.ts` _(admin)_

`createInviteCode` (optional `expiresAt`, `maxUses`) · `deleteInviteCode`.

### Admin — `server/actions/admin.ts` _(admin)_

| Action                    | Notes                                              |
| ------------------------- | -------------------------------------------------- |
| `updateSetting`           | Single app setting                                 |
| `saveConfiguration`       | Bulk save from the configuration form              |
| `reloadSettings`          | Re-reads the settings store from the database      |
| `changeVaultOwner`        | Gated by `ADMIN_CAN_CHANGE_RESOURCE_OWNER`         |
| `changeCollectionOwner`   | Gated by `ADMIN_CAN_CHANGE_RESOURCE_OWNER`         |
| `deleteVaultAsAdmin`      | Gated by `ADMIN_CAN_DELETE_ANY_VAULT`              |
| `deleteCollectionAsAdmin` | Gated by `ADMIN_CAN_DELETE_ANY_COLLECTION`         |
| `invokeAdminJob`          | Enqueue any `JobType`                              |
| `cancelAdminJob`          | Sets the Redis cancel flag and updates the job row |
| `changeUserRole`          | `USER` ⟷ `ADMIN`                                   |

Note that admin power over other users' resources is itself feature-flagged — an admin is
not implicitly an owner of everything.

---

## Queries by domain

| Module                  | Exports                                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `explorer.ts`           | `getExplorerGames`, `getExplorerFilterOptions`                                                                             |
| `games.ts`              | `getGameDetails`, `getGameCategories`, `getGameTags`                                                                       |
| `user-games.ts`         | `getGamesForUser`                                                                                                          |
| `library.ts`            | `getLibrarySyncStatus`                                                                                                     |
| `achievements.ts`       | `getGameAchievementsForUser`, `getAchievementOverview`                                                                     |
| `collections.ts`        | `getCollections`, `getCollection`, `checkCollectionAccess`                                                                 |
| `collection-games.ts`   | `getGamesForCollection`, `getCollectionsForGame`                                                                           |
| `collection-members.ts` | `getCollectionMembers`                                                                                                     |
| `vaults.ts`             | `getVaults`, `getVaultDetail`, `checkVaultAccess`                                                                          |
| `vault-keys.ts`         | `getKeys`                                                                                                                  |
| `vault-users.ts`        | `getInvitableUsers`                                                                                                        |
| `vault-shares.ts`       | `getVaultShares`, `getSharedWithMe`, `getShareForRecipient`, `getShareRequests`                                            |
| `user-settings.ts`      | `getUserSettings`                                                                                                          |
| `invite-codes.ts`       | `getInviteCodes` _(admin)_                                                                                                 |
| `admin.ts`              | `getAdminUsers`, `getAllUsers`, `getAdminVaults`, `getAdminCollections`, `getAdminJobs`, `getAdminConfiguration` _(admin)_ |

`checkCollectionAccess` and `checkVaultAccess` are the shared entry points for "may this
caller see this resource?", used by pages before they render.

---

## Adding a new action — checklist

1. Pick the right client: `actionClientWithoutAuth`, `actionClientWithAuth` or
   `actionClientWithAdmin`.
2. Define an `inputSchema` with Zod. Prefer `z.cuid()` over `z.string()` for IDs.
3. Wrap the handler in `withLogging` with a `<layer>.<module>:<action>` namespace.
4. Re-check ownership or membership inside the handler — the tier is not authorization.
5. Enforce any relevant app setting via `getSetting(AppSettingKey.…)`.
6. Use `prisma.$transaction` where two writes must agree, and conditional `updateMany` for
   claim-style single-use operations.
7. Never log secrets, passphrases or decrypted keys.
8. Add a test under `server/__tests__/` — the authorization gates are covered there.

## Adding a new query — checklist

1. Pick `queryClientWithAuth` or `queryClientWithoutAuth`.
2. Add an `inputSchema`, or use the no-input `.query()` form.
3. Return plain data; the wrapper produces the `QueryResult<T>` envelope.
4. Select only the columns the caller needs — these results cross the network to the client.
5. Let unexpected errors bubble; the wrapper logs them and returns a generic message.

---

## Related pages

- **[Authentication & Sessions](Authentication-and-Sessions#authorization-tiers)** — how the tiers resolve a session
- **[Key Vaults & Sharing](Key-Vaults-and-Sharing)** — what the vault actions actually do
- **[HTTP API](HTTP-API)** — the routes that are _not_ actions
- **[Web Application](Web-Application)** — how components call all of this