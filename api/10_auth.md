# Authentication

Matches the live contract at `/api/docs/openapi.yaml` (version 1.0.0). Where this file and the server disagree, the server wins.

Sign-in screen: work email, password, Remember me, language switch, Forgot password (info only: an admin resets it), privacy policy link, fingerprint (only when `App/Config` has `features.fingerprint: true`).

There is no `Auth/PublicKey` step. The password is sent over TLS as typed.

## POST `Auth/Login`

No token. The person signs in to their own company; there is no company choice in the app.

```json
{
  "username": "ahmed@alnoor.sa",
  "password": "••••••••",
  "deviceId": "6d1f7c1e-3b0a-4c55-9a3e-2f1d1c9e8a10",
  "deviceName": "android 14"
}
```

`username` is the work email. `deviceId` is the UUID made on first launch. `deviceName` is shown on the Signed-in devices page.

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Welcome back, Ahmed",
  "response": [
    {
      "token": "12|eft_…",
      "refreshToken": "13|eft_…",
      "tokenType": "Bearer",
      "expiresIn": 900,
      "refreshExpiresIn": 2592000,
      "user": {
        "id": "9b2e…",
        "username": "ahmed@alnoor.sa",
        "email": "ahmed@alnoor.sa",
        "name": "Ahmed",
        "role": "Administrator",
        "branch": "Riyadh Main",
        "branches": [{ "id": "4c1d…", "code": "RUH", "name": "Riyadh Main" }],
        "lang": "ar",
        "permissions": ["customers.view", "invoices.create"]
      },
      "company": {
        "id": "9f1c…",
        "code": "CM03",
        "name": "Al Noor Trading",
        "nameAr": "مؤسسة النور التجارية",
        "currency": "SAR",
        "fyStartMonth": 1,
        "defaultTimeZone": "Asia/Riyadh",
        "vatNo": "300086872683268"
      }
    }
  ]
}
```

Ids are strings. The tokens go to secure storage only. The user and company are saved in the encrypted session. "Today" and periods use the company's `defaultTimeZone`; the person has no zone of their own.

Every refused sign-in answers HTTP `400` with `statusCode` `1003` and one message:

```json
{
  "statusCode": 1003,
  "statusMessage": "The email or password is not correct.",
  "response": [{ "field": "username", "message": "The email or password is not correct." }]
}
```

`403`: no company is open for this person. `429`: too many tries (see `Retry-After`).

## Fingerprint sign-in

No separate endpoint. After the device confirms the fingerprint, the app calls `Auth/RefreshToken` with the stored refresh token. It needs one password sign-in with Remember me first, and the server flag `features.fingerprint`.

## POST `Auth/RefreshToken`

No access token. Path is `AppConstants.refreshTokenUrl`.

```json
{
  "refreshToken": "13|eft_…",
  "deviceId": "6d1f7c1e-3b0a-4c55-9a3e-2f1d1c9e8a10"
}
```

Response: `response[0]` holds `token`, `refreshToken`, `tokenType`, `expiresIn` and `refreshExpiresIn`.

The refresh token works once; each use returns a new pair. A used refresh token sent again ends every session on that phone, so the app sends one refresh at a time and calls that got a `401` meanwhile wait for it.

Any failure answers HTTP `400` with `statusCode` `1004` ("Your session has expired. Please sign in again."): the app signs out. With no internet the app keeps the session and reports the network error.

## POST `Auth/Logout`

```json
{ "allDevices": false }
```

Response: `[]`.

Sign out needs internet. The app first runs a sync, and calls `Auth/Logout` only when nothing is left in the sync queue. Offline, or with changes still waiting or in conflict, sign out is refused. Tokens and the session are cleared only after this call succeeds (or answers that the session already ended).

## GET `Auth/Profile`

The signed-in person in the token's company: `response = [ user ]`, the same shape as `user` in the login answer. Called at app start when online; it updates the saved person quietly.

## POST `Auth/Preferences`

```json
{ "lang": "ar" }
```

The app may send `en`, `ar`, `ur`, `hi` or `ms`; the server keeps only `en` and `ar` as the person's language. There is no time zone. Response: `[]`.

Offline, the app keeps the language under `PrefKeys.pendingLang` and sends it on the next start.

## GET `Auth/Devices`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "deviceId": "6d1f7c1e-3b0a-4c55-9a3e-2f1d1c9e8a10",
      "deviceName": "Samsung SM-A546E",
      "lastUsedAt": "2026-11-23T14:05:00+00:00",
      "current": true
    }
  ]
}
```

## DELETE `Auth/Devices/{deviceId}`

Signs out a lost phone. Response: `[]`. The app sends it through `performDeleteRequest`.

## POST `Auth/ProfilePhoto`

Not available yet (needs `Files/Upload`): the server answers `422`. The profile photo stays on the phone.
