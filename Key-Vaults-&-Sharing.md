A **key vault** is encrypted storage for game activation keys. A **share** publishes a
subset of a vault's keys to other users, either for direct claiming or by request and
approval.

This page covers the cryptography, the access model, and both sharing flows.

---

## The three vault types

| `authType` | Key storage   | Unlock required                  | Use case                                 |
| ---------- | ------------- | -------------------------------- | ---------------------------------------- |
| `NONE`     | **Plaintext** | none — session is enough         | Convenience; keys you don't mind at rest |
| `PIN`      | AES-256-GCM   | PIN (4–8 digits by default)      | Quick friction against shoulder-surfing  |
| `PASSWORD` | AES-256-GCM   | Password (8–16 chars by default) | Real protection                          |

Length bounds and which types are offered are admin settings —
`VAULT_PIN_MIN/MAX_LENGTH`, `VAULT_PASSWORD_MIN/MAX_LENGTH`, `VAULT_AUTH_ALLOW_PIN`,
`VAULT_AUTH_ALLOW_PASSWORD`, `VAULT_DEFAULT_AUTH_TYPE`. See **[Configuration](Configuration#key-vaults)**.

> **`NONE` vaults are not encrypted.** The `key` column holds the literal activation key.
> That is the documented trade-off, not an oversight — but it means database backups of a
> `NONE` vault contain usable keys.

---

## Cryptography

All of it lives in [`packages/web/lib/auth/crypto.ts`](https://github.com/thomaskoeppe/gamepile/blob/main/packages/web/lib/auth/crypto.ts).

| Purpose               | Algorithm                                                                 |
| --------------------- | ------------------------------------------------------------------------- |
| Passphrase verifier   | PBKDF2-SHA512, **600 000** iterations, 64-byte output                     |
| Key-wrapping key      | PBKDF2-SHA512, 600 000 iterations, 32-byte output                         |
| Vault key             | 32 random bytes (256-bit)                                                 |
| Recovery key          | 32 random bytes (256-bit), shown once                                     |
| Recovery wrapping key | SHA-256 of the recovery key (no PBKDF2 — the key is already full-entropy) |
| Encryption            | AES-256-GCM, 12-byte random IV                                            |
| Ciphertext format     | `iv:authTag:ciphertext`, all hex, colon-separated                         |
| Key fingerprint       | SHA-512 of the plaintext key                                              |
| Comparison            | `timingSafeEqual` on every verification                                   |

### Envelope encryption

The passphrase never encrypts a game key directly. Instead:

```mermaid
flowchart TB
    P[Passphrase<br/>PIN or password] -->|PBKDF2 · authSalt| AH[authHash<br/>stored: verification only]
    P -->|PBKDF2 · keySalt| WK[Wrapping key<br/>never stored]
    VK[Vault key<br/>32 random bytes] -->|AES-256-GCM under WK| EVK[encryptedVaultKey<br/>stored]
    RK[Recovery key<br/>shown once] -->|SHA-256| RWK[Recovery wrapping key]
    VK -->|AES-256-GCM under RWK| REVK[recoveryEncryptedVaultKey<br/>stored]
    VK -->|AES-256-GCM| GK[Encrypted game keys<br/>stored per KeyVaultGame]
```

**`authSalt` and `keySalt` are deliberately different values.** If the same salt produced
both the verifier and the wrapping key, the stored hash would be derived from the same
material as the encryption key. Keeping them independent means `authHash` reveals nothing
usable about the wrapping key.

**Only ciphertext is stored.** The passphrase exists solely for the duration of the request
that supplies it. Unlocking a vault does not persist the derived key anywhere — every
operation that needs plaintext takes the secret again.

### Recovery

At creation the vault also stores the vault key wrapped under a one-time **recovery key**,
plus a hash of that recovery key. The recovery key is shown to the user exactly once. It
uses SHA-256 rather than PBKDF2 because, unlike a human passphrase, it already carries a
full 256 bits of entropy — stretching it would buy nothing.

Lose the passphrase and the recovery key still unwraps the vault key. Lose both and the
keys are unrecoverable by design.

---

## Access control

Two independent gates guard a key:

```mermaid
flowchart LR
    A[Request] --> B{Session valid?}
    B -->|no| X[401]
    B -->|yes| C{Vault member<br/>or owner?}
    C -->|no| Y[Vault not found]
    C -->|yes| D{authType}
    D -->|NONE| E[Plaintext key]
    D -->|PIN / PASSWORD| F{Correct secret?}
    F -->|no| G[Register failed attempt]
    F -->|yes| H[Unwrap vault key → decrypt]
```

Membership is checked with an `OR` on ownership and `KeyVaultUser`, so a non-member gets
"Vault not found" rather than a permission error — the vault's existence is not disclosed.

### Member permissions

`KeyVaultUser` carries three independent flags, all defaulting to `false`:

| Flag        | Grants                                 |
| ----------- | -------------------------------------- |
| `canRedeem` | Mark keys as redeemed                  |
| `canCreate` | Add new keys to the vault              |
| `canShare`  | Create and manage shares for the vault |

The owner (`createdById`) implicitly has all three.

Adding a member also respects the target user's privacy setting
`privacyAllowVaultInvites`, and the global `DISABLE_VAULT_SHARING` flag.

### Vault access tokens

A successful unlock issues a per-vault cookie, `__vault_access_<vaultId>`, containing an
HMAC-SHA256 signed token:

```
base64url({ vaultId, userId, exp, nonce }) . hex(HMAC-SHA256)
```

- signed with `WEB_VAULT_TOKEN_SECRET` (minimum 32 characters),
- valid for **15 minutes**,
- carries a random `nonce` so two tokens for the same vault and user differ,
- verified in constant time, with both signature and expiry checked.

Rotating `WEB_VAULT_TOKEN_SECRET` invalidates every active vault session immediately.

### Brute-force lockout

Redis-backed, keyed per user **and** per vault (`vault-lockout:<userId>:<vaultId>`), or per
user and share for share passphrases (`vault-share-lockout:<userId>:<shareId>`). The
counter is incremented with a Lua script that sets the TTL only on first increment, so the
window starts at the first failure rather than sliding forever.

| Setting                                  | Default       |
| ---------------------------------------- | ------------- |
| `VAULT_BLOCK_USER_ON_INCORRECT_PASSWORD` | `true`        |
| `VAULT_BLOCK_AFTER_ATTEMPTS`             | `3`           |
| `VAULT_BLOCK_DURATION_SECONDS`           | `300` (5 min) |

A successful unlock clears the counter. While locked out, the error names the remaining
time in minutes.

---

## Storing keys

Adding a key:

1. the plaintext is fingerprinted with SHA-512 into `hashedKey`;
2. `@@unique([keyVaultId, hashedKey])` rejects a duplicate — **without decrypting anything**;
3. for `PIN`/`PASSWORD` vaults the key is encrypted under the vault key; for `NONE` it is stored as-is;
4. `originalName` records the name as typed.

`originalName` is deliberately decoupled from the optional `Game` relation. A key for a
game not yet in the catalog stays usable, and the daily housekeeping task later resolves
unmatched entries against the catalog and links them.

Redemption sets `redeemed`, `redeemedAt` and `redeemedBy`. `redeemedBy` is `SetNull` on
delete, so the audit trail survives the account.

Bulk operations exist for all of it: `getDecryptedKeys`, `redeemKeys`, `importKeys`.

---

## Sharing

A **share** is a publication of some of a vault's keys, with its own passphrase.

### The re-wrapping trick

When an owner creates a share they must unlock the vault. The vault key is unwrapped with
the owner's secret, then immediately **re-wrapped under the share passphrase** with a fresh
salt:

```mermaid
flowchart LR
    OS[Owner secret] -->|unwrap| VK[Vault key]
    VK -->|re-wrap under<br/>share passphrase| SEVK[VaultShare.encryptedVaultKey]
    SP[Share passphrase] -->|PBKDF2 · share authSalt| SAH[VaultShare.authHash]
```

A recipient with the share passphrase can therefore decrypt exactly the keys in the share —
and never learns the vault's own passphrase. For `NONE` vaults there is no vault key, so
only the passphrase gate is stored and the keys stay plaintext.

### Two modes

| Mode      | Flow                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------- |
| `DIRECT`  | Recipient enters the passphrase and claims a key immediately, up to their cap.                    |
| `REQUEST` | Recipient requests a specific key; the owner approves or denies; approved keys are then revealed. |

### Reaching recipients

- **Named recipients** — `VaultShareRecipient` rows, each with an optional per-recipient
  `maxKeys` on top of the share-wide `maxKeys`.
- **Share links** — `VaultShareLink` with a unique token, optional `maxUses` and
  `expiresAt`, claimed at `/vaults/claim/<token>`. Usage is unique per `(link, user)`, so
  one person cannot consume a multi-use link twice. Links are revocable.

Shares can be disabled (`enabled = false`) without being deleted, which cuts access while
keeping the record.

### DIRECT claim

```mermaid
sequenceDiagram
    participant R as Recipient
    participant A as claimSharedKey
    participant D as PostgreSQL

    R->>A: shareId, keyVaultGameId, passphrase
    A->>A: sharing enabled? mode == DIRECT?
    A->>A: key in the share's whitelist?
    A->>A: lockout check
    A->>A: verify passphrase → unwrap vault key
    A->>D: BEGIN
    D->>D: count keys already claimed by this user
    Note over D: reject if >= effective max
    D->>D: UPDATE ... WHERE redeemed = false
    Note over D: 0 rows updated → "already claimed"
    D->>D: COMMIT
    A-->>R: decrypted key
```

Two properties are worth calling out:

- **Single-use is enforced by the database.** The redemption is a conditional
  `updateMany` on `redeemed = false`; if it affects zero rows, someone else won the race
  and the caller gets "This key has already been claimed."
- **The cap is counted inside the same transaction**, so two concurrent claims cannot both
  slip under the limit.

### REQUEST approval

1. `requestSharedGame` creates a `PENDING` `VaultShareRequest`. Unique on
   `(keyVaultGameId, requestedById)` — one outstanding request per key per user.
2. The owner (or a `canShare` member) calls `resolveShareRequest` to approve or deny;
   `resolvedBy` and `resolvedAt` are recorded.
3. The recipient calls `revealApprovedKey` with the share passphrase to decrypt it.

---

## Admin overrides

| Setting                       | Default | Effect                                          |
| ----------------------------- | ------- | ----------------------------------------------- |
| `DISABLE_VAULT_SHARING`       | `false` | Blocks all sharing and vault member additions   |
| `ALLOW_VAULT_DELETION`        | `true`  | Owners may delete their own vaults              |
| `ADMIN_CAN_DELETE_ANY_VAULT`  | `false` | Admins may delete other users' vaults           |
| `MAX_VAULTS_PER_USER`         | `10`    | Ownership cap                                   |
| `VAULT_ALLOW_PASSWORD_CHANGE` | `true`  | Owners may change the passphrase after creation |

Admins manage vaults at `/admin/vaults` — but note that an admin has **no cryptographic
access** to a protected vault's keys. Deleting a vault or transferring ownership does not
decrypt anything. Without the passphrase or the recovery key, the ciphertext is opaque to
everyone, administrators included.

---

## Threat model

**Protected against**

- Database disclosure — keys in `PIN`/`PASSWORD` vaults are AES-256-GCM ciphertext, and the
  wrapping key is not stored.
- Offline passphrase cracking — 600 000 PBKDF2-SHA512 iterations per guess.
- Online guessing — lockout after 3 attempts, per user and per vault.
- Timing attacks — constant-time comparison on every verification.
- Vault-cookie forgery — HMAC-SHA256 with a server-side secret, 15-minute expiry, nonce.
- Ciphertext tampering — GCM auth tags fail decryption on any modification.
- Over-claiming a share — caps and single-use redemption are enforced transactionally.
- Duplicate keys — SHA-512 fingerprints, no decryption needed.

**Not protected against**

- `NONE` vaults — plaintext by design.
- A compromised server process while a user is unlocking — the passphrase is in memory for
  that request.
- A weak PIN — a 4-digit PIN is 10 000 possibilities; PBKDF2 and lockout raise the cost of
  guessing, but a password vault is strictly stronger.
- Losing both passphrase and recovery key — that is unrecoverable, deliberately.

---

## Related pages

- **[Data Model](Data-Model#key-vaults)** — the exact columns
- **[Server Actions & Queries](Server-Actions-and-Queries)** — the callable surface
- **[Authentication & Sessions](Authentication-and-Sessions)** — the session gate that comes first
- **[Configuration](Configuration#key-vaults)** — every vault setting