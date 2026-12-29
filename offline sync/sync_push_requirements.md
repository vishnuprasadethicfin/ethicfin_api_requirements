# Sync/Push and Sync/Pull: what the app needs

For the backend team. December 2026.

## Why this is needed

The mobile app should let people add and change customers and vendors (and later invoices, receipts and purchases) without a connection, and send the changes when the phone is back online. The app already has the queue, the background worker and the retry rules for this. What is missing is the server side: the live API (`/api/docs/openapi.yaml`) has no `Sync/Push` or `Sync/Pull`.

Until these exist, the app saves customers and vendors online only (`Customers/Save`, `Vendors/Save`) and refuses to save without a connection. When the endpoints below are live, offline saving can be switched back on without changing the screens.

## Priority

1. `customers` and `vendors`: create, update, delete. Needed first.
2. `masters` through `Sync/Pull` (dropdowns, FormOptions), so offline forms have their choices.
3. `invoices`, `receipts`, then `purchases`, `purchasePayments`, `purchaseDuties`, `files`.

## POST `Sync/Push`

The normal envelope and the normal bearer token. Each change is applied on its own; one failure does not stop the others. Sending the same change again must be safe.

### Request (what the app already sends)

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
      "savedAt": "2026-12-29T10:12:00+03:00",
      "data": {
        "name": "Al Waha Trading",
        "nameAlt": "الواحة للتجارة",
        "type": "business",
        "country": "SA",
        "vat": "300012345600003",
        "cr": "1010123456",
        "mobile": "+966551234567",
        "currency": "SAR",
        "paymentTerm": "net_30",
        "creditDays": 30,
        "address": {
          "street": "King Fahd Rd",
          "district": "Olaya",
          "city": "Riyadh",
          "alt": { "street": "طريق الملك فهد", "district": "العليا", "city": "الرياض" }
        },
        "contact": { "name": "Sara", "phone": "+966500000000", "email": "" }
      }
    },
    {
      "clientId": "a1e2c3d4-0000-4b5c-9d8e-7f6a5b4c3d2e",
      "entity": "vendors",
      "op": "update",
      "id": "2433d68f-b17b-4972-a246-05160ba8bdbb",
      "baseVersion": 3,
      "savedAt": "2026-12-29T10:20:00+03:00",
      "data": { "code": "P-00001", "name": "john", "type": "business", "country": "SA" }
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `clientId` | A UUID the phone made for this change. The server applies a `clientId` once; a repeat returns the first result with `status: "duplicate"`. |
| `entity` | `customers`, `vendors`, … (see Priority). |
| `op` | `create`, `update` or `delete`. |
| `id` | The record's server id for `update` and `delete`; `null` for `create`. |
| `baseVersion` | The `version` the phone last saw, for `update` and `delete`. |
| `dependsOn` | Optional `clientId`s that must be applied first, e.g. an invoice for a customer made offline. |
| `savedAt` | When it was saved on the phone, with its offset. |
| `data` | **Exactly the body of the entity's save endpoint.** For customers and vendors that is `PartySave` from the live contract (the same map `Customers/Save` and `Vendors/Save` take today). `{}` for `delete`. |

### Response (what the app already reads)

`response[0].results`, one per change, in any order:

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
          "id": "fcf2391e-2522-4cbc-912a-667b4fbc48a2",
          "version": 1,
          "number": "P-00011"
        },
        {
          "clientId": "a1e2c3d4-0000-4b5c-9d8e-7f6a5b4c3d2e",
          "status": "conflict",
          "id": "2433d68f-b17b-4972-a246-05160ba8bdbb",
          "version": 4,
          "statusCode": 409,
          "message": "Someone else changed this party after you opened it.",
          "server": { "name": "john", "version": 4 }
        }
      ]
    }
  ]
}
```

| `status` | When | What the app does |
|---|---|---|
| `applied` | Saved now | Replaces the local copy with `id`, `version` and `number` (the code), and drops it from the queue. |
| `duplicate` | This `clientId` was applied before | Same as `applied`; send the first result again. |
| `conflict` | `baseVersion` is older than the record | Keeps the server copy (`server`) and asks the person to apply their change again or drop it. |
| `rejected` | Validation or a business rule refused it | Shows `message` and `fields` (`[{field, message}]`, as a 400 sends them) and keeps it as a draft to fix. |
| `waiting` | A `dependsOn` change failed or is not there yet | Retries on the next run. |

Rules:

- **Server wins.** A posted document is never overwritten by an offline edit made on an older version.
- **Same name.** A `create` whose name is taken should come back `rejected` with the field `sameNameOk`, as `Customers/Save` does today. The app then asks, and sends a new change with `"sameNameOk": true` in `data`.
- **One request, many changes.** The app sends up to 20 changes per request.

## POST `Sync/Pull`

What the phone needs to fill forms offline: the FormOptions of each entity and the `Masters/Dropdowns`, with a version or timestamp so the phone can ask only for what changed.

Suggested request: `{ "since": "<last pull time, or null>" }`. Suggested response: `response[0]` with `{ "now": "<server time>", "customers": { FormOptions }, "vendors": { FormOptions }, "dropdowns": { … } }`, each left out when unchanged since `since`.

## Where the older notes differ from the live contract

`documentation/api/03_sync.md` and `13_customers.md` were written before the live API. When building `Sync/Push`, follow the live contract, not those files:

| Older notes | Live contract (`PartySave`) |
|---|---|
| `isBusiness: true` | `type: "business" \| "individual"` |
| `opening`, `paidInAdvance`, `secondLanguage`, `shipTo`, `billing`, `shipping`, `branch`, `category`, `tax` | Not in `PartySave`. The app hides them until the API takes them. |
| `address.lat` / `address.lng` | Not in `PartySave`. |
| Vendor `contact` as the phone | `mobile` (and `phone`); `contact` is the contact person, new records only. |
| Ids like `c01060`, `vi01016` | UUIDs; codes like `P-00011` are a separate `code`. |
| Codes `C…` for customers and `VI…` for vendors | One `P-` series for both. |
