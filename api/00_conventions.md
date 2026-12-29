# Conventions

## Base URL

```
{API_BASE_URL}
```

`API_BASE_URL` comes from the env file and already ends in `/api/v1/` (staging: `https://larav.ethicfin.com/api/v1/`). Paths below are relative, e.g. `Auth/Login`. The live contract is `/api/docs/openapi.yaml` on the same server.

## Methods

| Use | Method | App call |
|---|---|---|
| Read | `GET`, parameters in the query string | `performGetRequest` |
| Create, update, delete, actions | `POST`, JSON body | `performRequest` |
| Remove by path (only `Auth/Devices/{deviceId}`) | `DELETE` | `performDeleteRequest` |
| File upload | `POST multipart/form-data` | `dio` (only upload uses `dio`) |

Path ids: `{id}`. Every write is a `POST` to a named action (`Customers/Save`, `Customers/Delete`).

## Headers

| Header | Value | Sent |
|---|---|---|
| `Content-Type` | `application/json` | all |
| `Accept-Language` | `en` `ar` `ur` `hi` `ms` (current app language) | all |
| `Authorization` | `Bearer <accessToken>` | all except `Auth/*` sign-in calls |
| `X-Device-Id` | UUID made on first launch, kept in secure storage | all |
| `X-App-Version` | `1.0.0` (an app older than the server's minimum gets `426`) | all |
| `X-Time-Zone` | Zone chosen in Settings, default `Asia/Riyadh` | all |
| `Idempotency-Key` | UUID per save (same value on retry) | every `POST` that saves |

## Fields added to every request

Added by `EthicBaseRepository`, not by each feature:

| Field | GET | POST | Example |
|---|---|---|---|
| `appType` | yes | yes | `ETHICFIN_MOBILE` |
| `ostype` | no | yes | `android`, `ios` |
| `lang` | yes | yes | `ar` |

## Response envelope

Every API, success or error, returns the same three keys and nothing else:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [{}]
}
```

| Key | Type | Rule |
|---|---|---|
| `statusCode` | int | `200` success. Error codes in [01_errors.md](01_errors.md) |
| `statusMessage` | string | In the request language; the app shows it as is |
| `response` | array | Always an array, never `null` |

`response` content:

| Result | `response` |
|---|---|
| One record or one screen's data (incl. a list page with its totals) | `[{ ... }]` |
| Nothing to return (delete, sign out, settings saved) | `[]` |
| Error | `[]`, or the wrong fields: `[{ "field": "vat", "message": "..." }]` |

Error example:

```json
{
  "statusCode": 400,
  "statusMessage": "Please check the highlighted fields.",
  "response": [
    { "field": "vat", "message": "VAT number must be 15 digits starting and ending with 3." }
  ]
}
```

In the app, `EthicBaseResponseModel` reads these three keys and features read `response[0]`.

## Language and RTL

| Rule | |
|---|---|
| Request language | `Accept-Language` header and `lang` field. Unsupported or missing: `en` |
| Labels, dropdowns, menus, messages | Returned already translated into the request language, English if a translation is missing |
| Business data (names, addresses) | Returned as saved, both languages: `name` + `nameAr` (or `nameAlt` + `altLang`) |
| Numbers and dates | Always Western digits, ISO format. The app formats them for the language |
| Direction | Not sent per field. The app takes it from the language: `ar` `ur` RTL, others LTR |
| PDFs | Made in `lang` (RTL layout for `ar` `ur`), or bilingual when the template is bilingual |

Saving text: the app sends text in English or in the current language and says which with `lang`. Second-language copies go in their own fields (`nameAlt`, `arName`). The server stores text as sent and never translates it.

```json
{ "lang": "ar", "name": "Al Noor Trading", "nameAlt": "مؤسسة النور التجارية", "altLang": "ar" }
```

## Time zone

Chosen by the user in Settings. Default: Saudi Arabia.

| Country | `timeZone` | Offset |
|---|---|---|
| Saudi Arabia (default) | `Asia/Riyadh` | +03:00 |
| United Arab Emirates | `Asia/Dubai` | +04:00 |
| Oman | `Asia/Muscat` | +04:00 |
| Qatar | `Asia/Qatar` | +03:00 |
| Bahrain | `Asia/Bahrain` | +03:00 |
| India | `Asia/Kolkata` | +05:30 |
| Malaysia | `Asia/Kuala_Lumpur` | +08:00 |

None of these use daylight saving.

| Rule | |
|---|---|
| Sent | `X-Time-Zone` header on every call: the zone chosen in Settings |
| Saved | `Auth/Preferences` with `timeZone`; returned in `Auth/Login` and `Auth/Profile` so it follows the user to a new phone |
| Unknown or missing zone | Server uses `Asia/Riyadh` |
| Stored on the server | Date-times in UTC |
| Date and time in responses | ISO 8601 with the chosen zone's offset: `2026-11-06T14:05:00+03:00` (Riyadh), `2026-11-06T16:35:00+05:30` (India) |
| Date in requests | Date-times sent with their offset; the server converts to UTC |
| Date only (`yyyy-MM-dd`) | A calendar day in the chosen zone (invoice date, due date, report `from` / `to`) |
| "Today", periods, financial year, due dates | Worked out by the server in the chosen zone |
| PDFs, share texts | Print times in the chosen zone |
| Device clock | Not trusted. The app uses `serverTime` from `App/Config` (and the HTTP `Date` header) for "today" |
| Offline | The app uses the last `serverTime` plus elapsed time, in the chosen zone. Queued saves keep their offset in `savedAt` |
| Changing the zone | Changes how times are shown and what "today" is from then on; saved records are not changed. Cached lists and reports are reloaded |

## Amounts

Numbers, not strings. `currency` is an ISO code (`SAR`). Two decimals (three for `KWD`, `BHD`, `OMR`). The server recalculates totals, VAT and balances on save and ignores totals sent by the app.

## Lists and paging

Query: `page` (from 1), `pageSize` (default 50, max 200), `search`, `sort` (`name`, `-date`), `branch` (empty = all).

```json
{
  "items": [],
  "page": 1,
  "pageSize": 50,
  "total": 230,
  "hasMore": true
}
```

## Ids

| Field | Note |
|---|---|
| `id` | Server id, string |
| `clientId` | UUID made on the phone for each new record, used for offline save and retries |
| `version` | Integer, +1 on every change. Sent back on update |
| `number` | Document number (`INV0068-2026`). Given by the server |
