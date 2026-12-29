# Errors

Errors use the common response ([00_conventions.md](00_conventions.md)). `statusMessage` is in the request language, with no stack traces, SQL or server paths.

```json
{
  "statusCode": 400,
  "statusMessage": "Please check the highlighted fields.",
  "response": [
    { "field": "vat", "message": "VAT number must be 15 digits starting and ending with 3." },
    { "field": "lines[0].qty", "message": "Quantity must be more than 0." }
  ]
}
```

`field` is the request field name; list items use `lines[0].qty`.

## Status codes

The HTTP status equals `statusCode`, except the sign-in codes (1003, 1004), which are sent with HTTP `400`.

| `statusCode` | Meaning | App exception | App shows |
|---|---|---|---|
| 200 | Success | — | — |
| 400 | Validation failed, `response` lists the fields | `ValidationException` (fields marked) | `statusMessage` |
| 401 | Access token expired or invalid | Refresh once, retry; then `UnauthorizedException` | Sign-in screen |
| 403 | Not allowed (role or branch) | `ServerException` | `statusMessage` |
| 404 | Not found | `ServerException` | `statusMessage` |
| 409 | Changed on another device, or duplicate (number, VAT, bill) | `ServerException` | `statusMessage`; sync shows the conflict |
| 413 | File too large | `ValidationException` | `statusMessage` |
| 415 | File type not allowed | `ValidationException` | `statusMessage` |
| 422 | Business rule (credit limit, stock, closed period, has documents) | `ValidationException` | `statusMessage` |
| 426 | App update required | `UpdateRequiredException` | Update required screen (blocks the app) |
| 429 | Too many requests (`Retry-After` header) | `ServerException` | `statusMessage`, else `errorTooManyRequests` |
| 500 | Server error | `ServerException` | `statusMessage`, else `errorServer` |
| 503 | Maintenance | `ServerException` | `statusMessage` |

## Sign-in status codes

Returned by `Auth/Login` and `Auth/RefreshToken` ([10_auth.md](10_auth.md)). HTTP `400`, so a failed sign in never starts a token refresh.

| `statusCode` | Case | `statusMessage` (en) |
|---|---|---|
| 1003 | Any refused sign-in (one message for every case) | The email or password is not correct. |
| 1004 | Session expired (refresh token expired, revoked or reused) | Your session has expired. Please sign in again. |

App: 1003 is a `ValidationException` with the server's message. 1004 is a `SessionExpiredException`: the app clears the tokens and session and opens Login.

## Errors raised on the phone

| Case | App exception | Message key |
|---|---|---|
| No internet | `NetworkException` | `errorNoInternet` |
| Timeout (connect 15 s, receive 30 s) | `TimeoutException` | `errorTimeout` |
| Body not JSON, or missing `statusCode` / `response` | `ServerException` | `errorBadResponse` |
| TLS / pinning failure | `ServerException` | `errorBadCertificate` |
| Local DB read/write | `CacheException` | `errorCache` |
| Parsed data invalid | `DataException` | `errorData` |
| User cancelled | `CancelledException` | `errorCancelled` (no snackbar) |
| Anything else | `UnknownException` | `errorUnknown` |

Rule: the app shows `statusMessage` when present, otherwise the localized message key.

## Offline

`NetworkException` and `TimeoutException` on a save do not lose data: the save goes to the sync queue ([03_sync.md](03_sync.md)) and the screen shows "Saved offline".

## Refresh rule

A `401` refreshes the token once through `Auth/RefreshToken` and retries the call once. Calls that get a `401` at the same time share one refresh. A failed refresh (`1004`, or no refresh token) signs the user out; no internet during the refresh keeps the session. A second `401` on the repeated call signs out too. It never loops.
