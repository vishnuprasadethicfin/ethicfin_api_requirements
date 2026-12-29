# Offline and sync

## On the phone

| Item | Rule |
|---|---|
| Offline view | Lists, masters, dropdowns and the last opened documents are kept in encrypted Hive and shown when offline |
| Offline save | A save with no network goes to the sync queue with a `clientId` and shows "Saved offline" |
| Queue order | First in, first out. A record that depends on another (invoice for a new customer) waits for it |
| Offline numbers | Temporary number `OFF-<device short id>-<seq>`. The server gives the real number on sync |
| Not offline | Sign in, ZATCA clearance, exports. These show "Needs internet" |
| When it runs | On reconnect, on app start, on pull-to-refresh, every 15 min while open, and in the background with the app closed (Android WorkManager, iOS background tasks) |
| Background | Same `Sync/Push` and `Sync/Pull` calls with the normal token; pulls masters only. Safe to repeat (`clientId`) |
| Sign out | Needs internet. Runs a sync first and is refused while any change is waiting or in conflict |
| Order of a run | Upload files, then `Sync/Push`, then `Sync/Pull` |

## Entities

`customers`, `vendors`, `products`, `invoices`, `receipts`, `purchases`, `purchasePayments`, `purchaseDuties`, `files`, `masters` (dropdown lists).

---

## POST `Sync/Push`

Sends queued changes. Each change is applied on its own; one failure does not stop the others. Safe to resend (same `clientId` is applied once).

Request:

```json
{
  "deviceId": "6d1f7c1e-3b0a-4c55-9a3e-2f1d1c9e8a10",
  "lang": "en",
  "changes": [
    {
      "clientId": "2b8f1d3a-91c4-4f0e-8a77-5f3c0b1e2d4f",
      "entity": "customers",
      "op": "create",
      "id": null,
      "baseVersion": null,
      "savedAt": "2026-11-06T10:12:00+03:00",
      "data": { "isBusiness": true, "name": "Al Noor Trading", "mobile": "+966501234567" }
    },
    {
      "clientId": "8c0e4b2f-6a1d-4e3b-b9c2-1d7e5f3a9b60",
      "entity": "invoices",
      "op": "create",
      "id": null,
      "baseVersion": null,
      "dependsOn": ["2b8f1d3a-91c4-4f0e-8a77-5f3c0b1e2d4f"],
      "savedAt": "2026-11-06T10:15:00+03:00",
      "data": { "number": "OFF-6D1F-0003", "customerClientId": "2b8f1d3a-91c4-4f0e-8a77-5f3c0b1e2d4f", "lines": [] }
    },
    {
      "clientId": "a1e2c3d4-0000-4b5c-9d8e-7f6a5b4c3d2e",
      "entity": "vendors",
      "op": "update",
      "id": "vi01016",
      "baseVersion": 7,
      "savedAt": "2026-11-06T10:20:00+03:00",
      "data": { "name": "AL RADDADI", "contact": "+966553848672" }
    }
  ]
}
```

| `op` | `data` |
|---|---|
| `create` | The same map as the feature's save API |
| `update` | The same map as the save API, with `id` and `baseVersion` |
| `delete` | `{}` |

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "results": [
        {
          "clientId": "2b8f1d3a-91c4-4f0e-8a77-5f3c0b1e2d4f",
          "status": "applied",
          "id": "c01060",
          "version": 1,
          "number": "C01060"
        },
        {
          "clientId": "8c0e4b2f-6a1d-4e3b-b9c2-1d7e5f3a9b60",
          "status": "applied",
          "id": "79",
          "version": 1,
          "number": "INV0079-2026",
          "files": { "pdf": "Documents/sale/79/File?format=pdf" }
        },
        {
          "clientId": "a1e2c3d4-0000-4b5c-9d8e-7f6a5b4c3d2e",
          "status": "conflict",
          "id": "vi01016",
          "version": 8,
          "statusCode": 409,
          "message": "This vendor was changed on another device.",
          "server": { "name": "AL RADDADI edite", "contact": "1", "version": 8 }
        }
      ]
    }
  ]
}
```

| `status` | App does |
|---|---|
| `applied` | Replaces `clientId` with `id`, stores `version` and `number`, removes from queue |
| `duplicate` | Same as `applied` (already applied before) |
| `conflict` | Keeps the server copy; shows the user their change to apply again or drop |
| `rejected` | Shows `message` and the wrong fields (`fields`); record stays as a draft to fix |
| `waiting` | A record it depends on failed; retried next run |

Conflict rule: server wins. A posted document (invoice, purchase, receipt) is never overwritten by an offline edit made on an older version.

---

## GET `Sync/Pull`

Query: `since` (cursor from the last pull, empty for the first), `entities` (comma list, empty = all), `limit` (default 500).

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "cursor": "2026-11-06T14:05:00.123+03:00#88412",
      "hasMore": false,
      "changes": [
        {
          "entity": "customers",
          "op": "upsert",
          "id": "c01024",
          "version": 12,
          "updatedAt": "2026-11-06T13:40:00+03:00",
          "data": { "id": "c01024", "code": "C01024", "name": "Al Waha Trading", "phone": "", "balance": 1042984.79 }
        },
        {
          "entity": "products",
          "op": "delete",
          "id": "p9",
          "version": 4,
          "updatedAt": "2026-11-06T12:00:00+03:00",
          "data": null
        }
      ]
    }
  ]
}
```

- Call again with the new `cursor` while `hasMore` is `true`.
- `data` is the same shape as the feature's list item.
- `delete` removes the local copy.

---

## GET `Sync/Status`

For the "last synced" line in Settings.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    { "lastPushAt": "2026-11-06T14:04:00+03:00", "lastPullAt": "2026-11-06T14:05:00+03:00", "serverCursor": "2026-11-06T14:05:00.123+03:00#88412" }
  ]
}
```
