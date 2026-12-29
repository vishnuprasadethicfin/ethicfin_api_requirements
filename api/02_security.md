# Security

Follows OWASP MASVS (mobile) and OWASP API Security Top 10.

## Tokens

| Token | Lifetime | Stored on phone | Note |
|---|---|---|---|
| Access token (JWT, RS256) | 15 min | Secure storage (`token`) | Sent as `Authorization: Bearer` |
| Refresh token (opaque) | 30 days, sliding | Secure storage (`refresh_token`) | One use only. Each refresh returns a new pair |

- Refresh tokens are bound to `userId` + `X-Device-Id`.
- A used refresh token presented again revokes all tokens of that device (reuse detection).
- Sign out revokes the refresh token on the server and clears secure storage on the phone.
- Password change or admin reset revokes all refresh tokens of the user.
- JWT claims: `sub` (user id), `cid` (company), `branches`, `role`, `did` (device), `exp`, `iat`, `jti`. No personal data.

## Password

| Where | Rule |
|---|---|
| In transit | HTTPS (TLS 1.2+) with certificate pinning, and the password field itself encrypted with RSA-OAEP-256 using the server key from `Auth/PublicKey` |
| On the server | Decrypted only in memory, stored as Argon2id hash (or bcrypt cost 12+). Never logged |
| On the phone | Never stored. "Remember me" keeps only the username |
| Rules | Minimum 8 characters, letters and digits; checked on the server |
| Brute force | `Auth/Login` limited to 10 tries per minute per device and per username (`statusCode` 429). Account lockout is not in this stage |
| Sign-in messages | Separate codes for wrong username / password / both (1001–1003) reveal whether a username exists (OWASP user enumeration). Kept by product decision; the `Auth/*` rate limit and audit logs limit the risk |

Encrypted password field:

```json
{ "password": "<base64 RSA-OAEP-256 ciphertext>", "keyId": "k-2026-11" }
```

Plain text inside the ciphertext: `{"p":"<password>","ts":"2026-11-06T14:05:00+03:00","n":"<random nonce>"}`. The server refuses a `ts` older than 5 minutes or a reused `n` (replay).

## Mobile (MASVS)

| Area | Rule |
|---|---|
| Storage | Tokens in Keychain / Keystore (`flutter_secure_storage`; iOS accessibility "after first unlock, this device only" so background sync can read them). Offline data in encrypted Hive (AES key in secure storage). Nothing sensitive in shared preferences |
| Secrets | None in the app or `.env` files. `.env.prod` stays out of git |
| Network | HTTPS only, cleartext disabled, certificate (public key) pinning |
| Logs | Request logging (`_printRequest`) only in debug builds. Never log passwords or tokens |
| Build | Release built with `--obfuscate --split-debug-info` |
| Biometric | Fingerprint only unlocks the refresh token kept in secure storage; the server never receives biometric data |
| Device | Warn on rooted / jailbroken devices. Hide content in the app switcher |
| Session | Signed out after refresh token expiry or revoke. Sign out needs internet and an empty sync queue; local data of the user removed only after `Auth/Logout` succeeds. Unsynced data of a session that expired stays encrypted and is sent only by the same user |
| Updates | `App/Config` returns `minVersion`; older apps get `statusCode` 426 |
| Files | Downloaded PDFs saved in app storage; shared through the system share sheet only |

## API (OWASP API Top 10)

| Risk | Rule |
|---|---|
| Object level authorization | Every id is checked against the user's company and branches. Another company's id returns `404` |
| Authentication | Short access tokens, rotating refresh tokens, rate limits on `Auth/*` |
| Property level authorization | Server ignores fields the user may not set (`total`, `balance`, `createdBy`, `number`, `zatca`) |
| Resource consumption | `pageSize` max 200, upload max 10 MB, 60 requests/min per user, 10/min on `Auth/*` (`429`) |
| Function level authorization | Role checked on each action (delete, settle, ZATCA, export) |
| Business flows | Idempotency-Key on saves; no double invoice or payment on retry |
| SSRF | The server never fetches URLs sent by the app |
| Configuration | Security headers (HSTS, `X-Content-Type-Options: nosniff`), no stack traces, CORS closed for mobile API |
| Inventory | Versioned path `/api/v1/`; old versions retired with notice |
| Third-party APIs | ZATCA responses validated before use |
| Input | All fields validated and length-limited on the server; parameterised queries only |
| Files | Type checked by content (not extension), virus scanned, stored outside the web root, served by signed URL |
| Audit | Sign in, sign out, failed sign in, save, delete, export and ZATCA calls logged with user, device and time |
