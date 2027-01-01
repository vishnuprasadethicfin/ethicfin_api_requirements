# Customers and Vendors: features waiting for the API

**Date:** 31 December 2026
**For:** the EthicFin backend team
**From:** the EthicFin Pro mobile app team

## What this document is

The mobile app's Customers and Vendors screens are connected to the staging API for create, list, view, edit and delete. Every other customer and vendor feature is **already built in the app**, but it is switched off and shows a "Coming soon" message, because the API has no endpoint for it.

**All of these are required work for the MVP. None of them is optional.** "Coming soon" describes what the user sees today. It does not mean the work can wait.

Each feature below gives:
- where it is in the app
- the endpoint the app will call
- what it sends and what it expects back
- how we will check it

Full JSON examples for the larger answers are in `additional_customer_detail_requirements.md` and `additional_vendor_details_requirements.md`. This file lists every pending feature in one place, with its acceptance checks.

## Rules that apply to every endpoint

Every endpoint follows `00_conventions.md`, `01_errors.md` and the live `openapi.yaml`:

- **Base URL and headers:** base URL `https://larav.ethicfin.com/api/v1/`, `Authorization: Bearer <token>`, and the response envelope `{ statusCode, statusMessage, response: [ ... ] }`.
- **Writes:** every write is a `POST` with an `Idempotency-Key` header. The same key sent again must return the first result and not save twice.
- **Edits:** every write that changes a customer or vendor sends `version`, and answers `409` when the record changed elsewhere.
- **Validation errors:** `400` answers carry `[{ field, message }]`. The app shows each message under its field. Nested fields use the form `amounts[0].amount`.
- **Permissions:** the record's `actions` list names what the signed-in person may do. The app hides any action the list does not include.
- **Other errors:** `404` for an unknown record or another company's record, `403` without permission.
- **Formats:** dates are `YYYY-MM-DD`, money is a number, and every money figure carries its `currency`.
- **Files:** a file endpoint returns `{ url, fileName, expiresAt }`, a short-lived link the phone opens, saves or shares. It does not return the file bytes.

## Status on staging (31 December 2026)

Every endpoint in this document answers **404 Not found** on staging, and none is in `openapi.yaml`.

## Summary

| # | Feature | Customer | Vendor | Endpoint(s) |
|---|---|---|---|---|
| 1 | Statement / Ledger statement | ✓ | ✓ | `GET Statements`, `GET Statements/File` |
| 2 | All invoices / vendor documents | ✓ | ✓ | `GET Customers/{id}/Invoices`, `GET Vendors/{id}/Documents` |
| 3 | Close invoices | ✓ | ✓ | `GET …/{id}/Open`, `POST …/CloseInvoices` |
| 4 | Close opening balance | ✓ |  | `POST Customers/CloseOpeningBalance` |
| 5 | New payment / receipt | ✓ | ✓ | `POST Receipts/Save`, `POST Payments/Save` |
| 6 | Print invoices | ✓ | ✓ | `GET Customers/{id}/Invoices/File`, `GET Vendors/{id}/Documents/File` |
| 7 | Aging report | ✓ |  | `GET Customers/{id}/Aging` |
| 8 | PDR (post-dated cheques) |  | ✓ | `GET Vendors/{id}/Cheques` |
| 9 | Vendor summary card |  | ✓ | `summary` on `GET Vendors/{id}` |
| 10 | List figures and filters | ✓ | ✓ | new fields on `GET Customers` / `GET Vendors` |
| 11 | Hidden form fields | ✓ | ✓ | new fields on `Save` and `GET …/{id}` |
| 12 | Export list | ✓ | ✓ | `GET Customers/Export`, `GET Vendors/Export` |
| 13 | Import vendors |  | ✓ | `POST Vendors/Import` |

Suggested order: 1, 3, 4, 2, 5, 10, 11, 6, 7, 8, 9, 12, 13.

---

## 1. Statement (customer) and Ledger statement (vendor)

**Where:** Customer page → Statement. Vendor page → Ledger statement. The page shows the opening balance, every entry with its running balance, post-dated cheques, a balance sparkline, a period picker, a currency picker and Export PDF.

**Today:** the page reads a bundled sample file. Only the closing figure is live.

### `GET Statements`

| Query | Meaning |
|---|---|
| `party` | `customer` or `vendor` |
| `id` | customer or vendor UUID |
| `from`, `to` | `YYYY-MM-DD`; both empty means from the first entry until today |
| `currency` | optional; empty means the party's first currency |
| `view` | optional; `ledger` lists every journal line without grouping (the customer's "Ledger statement" action) |

**Response (one object):**

| Field | Meaning |
|---|---|
| `party`, `id`, `code`, `name`, `currency`, `asOf`, `fyStartMonth` | who and when |
| `opening`, `openingDate` | the balance on the first day of the period |
| `closing` | the balance at the end of the period |
| `entries[]` | `date`, `voucher`, `type`, `description`, `account`, `debit`, `credit`, `balance`, `document` |
| `cheques[]` | post-dated cheques: `date`, `dueDate`, `bank`, `chequeNo`, `amount` |
| `balanceTrend[]` | `{date, balance}` points for the sparkline |

- **`type`:** for a customer `opening`, `sale`, `receipt`, `salesReturn`, `creditNote`, `journal`; for a vendor `opening`, `purchase`, `payment`, `purchaseReturn`, `journal`.
- **`document`:** `{ type, id }` for an entry that opens a document, `null` for opening and journal lines.
- **`balance`:** for a customer, positive means they owe you. For a vendor, negative means you owe them.

### `GET Statements/File`

The same query, plus `format=pdf` and `lang` (`en`, `ar`, `ur`, `hi`, `ms`). It returns `{ url, fileName, expiresAt }`. The file is named `Statement-<name>_<from>-<to>.pdf`.

**Acceptance:**
- A period change returns only that period, with `opening` equal to the balance the day before `from`.
- A customer with SAR and USD balances gets a separate statement for each currency.
- The PDF matches the web's printed statement for the same period, in the requested language.

---

## 2. A customer's invoices and a vendor's documents

**Where:** Customer page → All invoices, and the latest-invoices card. Vendor page → the Purchases, Payments, Orders and Transactions tabs.

**Today:** the customer page reads sample data. The vendor tabs were removed because the API has no documents.

### `GET Customers/{id}/Invoices`

| Query | Meaning |
|---|---|
| `status` | `all`, `open`, `overdue`, `paid` |
| `from`, `to` | `YYYY-MM-DD` |
| `search` | invoice number |
| `page`, `pageSize` | `pageSize` is 20, 50 or 100 |

- **Each row:** `id`, `number`, `date`, `dueDate`, `branch`, `currency`, `amount`, `paid`, `balance`, `status`.
- **The answer:** `totals { count, amount, paid, balance }` for the whole filter (not the page), plus `page`, `pageSize`, `total` and `hasMore`.

*Alternative:* `GET Invoices?customer=<id>` would also do, if the parameter is applied. Today it is ignored and every invoice comes back.

### `GET Vendors/{id}/Documents`

| Query | Meaning |
|---|---|
| `kind` | `purchases`, `payments`, `orders`, `all` |
| `from`, `to`, `page`, `pageSize` | as above |

- **Each row:** `id`, `kind`, `number`, `vendorInvoice` (purchases), `date`, `dueDate`, `currency`, `amount`, `paid`, `balance`, `status` (purchases), `mode` (payments: `cash`, `bank`, `cheque`).
- **The answer:** `totals` and the same paging fields.

**Acceptance:**
- `totals` match the web's figures for the same filter.
- Another customer's or vendor's documents never appear.
- An unknown id answers 404.

---

## 3. Close invoices

**Where:** Customer page → Close invoices. Vendor page → Close invoices. Both show "Coming soon" today.

The person picks a receipt (customer) or payment (vendor) that still has money left, or the wallet (money paid in advance). They then set amounts against open invoices or purchases.

### `GET Customers/{id}/Open` and `GET Vendors/{id}/Open`

| Field | Customer | Vendor |
|---|---|---|
| `currency` | ✓ | ✓ |
| `wallet` | money paid in advance, not tied to a receipt | not tied to a payment |
| `opening` | `{ amount, closed }` |  |
| money | `receipts[]`: `id`, `number`, `date`, `amount`, `unallocated` | `payments[]`: the same fields |
| documents | `invoices[]`: `id`, `number`, `date`, `amount`, `paid`, `balance` | `purchases[]`: the same fields |

Only documents with `balance > 0` and money with `unallocated > 0` are listed.

### `POST Customers/CloseInvoices` and `POST Vendors/CloseInvoices`

```json
{
  "id": "b187529a-f719-4448-b873-b3ac87efe6cc",
  "version": 3,
  "receiptId": "0b6e2c44-7d1a-4f3e-8c55-91a0d2e4f6b7",
  "amounts": [
    { "invoiceId": "8d2f5a10-1c3e-4b8a-9f00-2a7c1e5d9b11", "amount": 200.0 }
  ]
}
```

- **Vendor body:** the vendor sends `paymentId` and `purchaseId` instead of `receiptId` and `invoiceId`.
- **Wallet:** leaving out `receiptId` / `paymentId` takes the money from the wallet.
- **Response:** the updated `…/{id}/Open` object.

**Acceptance:**
- **Over a balance:** an amount above an invoice's balance answers `400`, with field `amounts[N].amount`.
- **Over the money:** a total above the receipt's (or wallet's) unallocated money answers `400`.
- **Changed elsewhere:** a stale `version` answers `409`.
- **Retry:** the same `Idempotency-Key` sent twice allocates once.
- **Effects:** afterwards, the statement, the invoice's `paid` and `balance`, and the party's balance all show the change.

---

## 4. Close opening balance (customer)

**Where:** Close invoices, step 1: the customer's opening balance is closed before their invoices.

### `POST Customers/CloseOpeningBalance`

```json
{ "id": "…", "version": 3, "receiptId": "…", "amount": 28.0 }
```

- **Wallet:** leaving out `receiptId` takes the money from the wallet.
- **Response:** the updated `Customers/{id}/Open`.

**Acceptance:**
- An amount above `opening.amount − opening.closed`, or above the money chosen, answers `400` on field `amount`.
- A stale `version` answers `409`.

---

## 5. New payment (customer receipt, vendor payment)

> **Update (1 January 2027):** the full Receipts and Payments modules (lists, pages, form options, save and vouchers) are now in `receipt_payment_requirements.md`. That document replaces this section, and the field names stay the same.

**Where:**
- the customer page and vendor page quick actions
- the "Customer created" and "Vendor created" pages

Today the tile is hidden.

### `POST Receipts/Save` (money received from a customer)

```json
{
  "customerId": "…",
  "date": "2026-12-31",
  "currency": "SAR",
  "amount": 500.0,
  "mode": "bank",
  "account": "<bank or cash account id>",
  "reference": "TRX-55120",
  "cheque": { "number": "CHQ 004512", "bank": "ALRAJHI BANK", "dueDate": "2027-01-15" },
  "note": "",
  "allocate": [ { "invoiceId": "…", "amount": 300.0 } ]
}
```

### `POST Payments/Save` (money paid to a vendor)

The same shape, with `vendorId` instead of `customerId`, and `purchaseId` inside `allocate`.

- **`cheque`:** only when `mode` is `cheque`.
- **`allocate`:** optional. Anything not allocated goes to the wallet.
- **Response:** `{ id, number, version }`.
- **Form options:** the app needs the accounts and modes it may offer. Either `GET Receipts/FormOptions` and `GET Payments/FormOptions` returning `modes` and `accounts [{id, label, mode}]`, or the same lists in `Masters/Dropdowns`.

**Acceptance:**
- A saved receipt appears in the customer statement and in `Customers/{id}/Open` with its unallocated money.
- A saved payment appears the same way for the vendor.

---

## 6. Print invoices

**Where:** Customer page → Print invoices. Vendor page → Print invoices. Hidden today.

| Endpoint | Query |
|---|---|
| `GET Customers/{id}/Invoices/File` | `from`, `to`, `status`, `format=pdf`, `lang` |
| `GET Vendors/{id}/Documents/File` | `kind=purchases`, `from`, `to`, `format=pdf`, `lang` |

Both return `{ url, fileName, expiresAt }`.

**Acceptance:** the PDF lists the same documents as the matching list endpoint for the same filter.

---

## 7. Aging report (customer)

**Where:** Customer page → Aging reports. Hidden today.

### `GET Customers/{id}/Aging`

```json
{
  "asOf": "2026-12-31",
  "currencies": [
    {
      "currency": "SAR",
      "total": 966.0,
      "buckets": { "current": 400.0, "1-30": 300.0, "31-60": 166.0, "61-90": 0, "90+": 100.0 },
      "invoices": [
        { "id": "…", "number": "INV0029-2026", "dueDate": "2026-04-06", "balance": 100.0, "daysOverdue": 269, "bucket": "90+" }
      ]
    }
  ]
}
```

**Acceptance:** the bucket totals add up to `total`, and `total` equals the customer's balance in that currency.

---

## 8. PDR: post-dated cheques (vendor)

**Where:** Vendor page → PDR. Hidden today.

### `GET Vendors/{id}/Cheques`

Cheques given to the vendor and not yet cleared: `date`, `dueDate`, `bank`, `chequeNo`, `amount`, `currency`, `status` (`pending`, `due`, `bounced`), sorted by `dueDate`.

**Acceptance:**
- A cleared cheque no longer appears.
- The list matches the cheques table in the vendor's ledger statement.

---

## 9. Vendor summary card

**Where:** Vendor page, under the balance. Hidden today.

Add `summary` to `GET Vendors/{id}`:

```json
{
  "summary": {
    "currency": "SAR",
    "opening": { "amount": 0, "side": "credit" },
    "pending": 0,
    "orders": 2,
    "purchases": 4
  }
}
```

---

## 10. List figures and filters

**Where:**
- the Customers and Vendors list cards
- the list summary
- the dashboard's customer pulse

Today these are hidden because list rows carry only `invoices` and `balances`.

- **Each `balances[]` item** gains `sales`, `paid` and `pending` (customers) or `purchases`, `paid` and `pending` (vendors).
- **Each row** gains `branch { id, name }`, `flags { closeInvoice, onMap }` and `version` (so a quick edit does not need an extra read).
- **New query parameters:** `branch`, plus `flag` with the values `toCollect`, `advance`, `closeInvoice` and `noSales` for customers, or `toPay`, `advance` and `closeInvoice` for vendors.
- **New `sort` values:** `balance` and `-balance`.

**Acceptance:** the figures match the web's Customer and Vendor reports for the same branch.

---

## 11. Form fields the Save endpoints do not take yet

**Where:** New and Edit customer or vendor. These sections are built in the app but hidden.

Add these to `POST Customers/Save` and `POST Vendors/Save`, and return them from `GET Customers/{id}` and `GET Vendors/{id}` so Edit can show them:

| Field | Customer | Vendor | Shape |
|---|---|---|---|
| `openingBalance` | ✓ | ✓ | `{ amount, side: debit \| credit }`, new records only or with its own permission |
| `location` | ✓ | ✓ | `{ lat, lng }` |
| `branch` | ✓ | ✓ | branch id |
| `billing`, `shipping`, `shipTo` | ✓ |  | address or `null`; `shipTo` is `customer`, `billing` or `own` |
| `category` | ✓ |  | string or id |
| `tax` | ✓ |  | id from FormOptions |
| `secondLanguage` | ✓ |  | `ar` or `ms` |
| `gstin`, `stateCode`, `secondPhone` |  | ✓ | strings |
| `alt.code`, `alt.cr`, `alt.vat`, `alt.stateCode` |  | ✓ | the Arabic copy of the registration details |
| `address.alt.building`, `.postal`, `.state` | ✓ | ✓ | only when they differ from the English |

`Customers/FormOptions` and `Vendors/FormOptions` should then also send `taxes` and `branches` as `[{ id, label }]`.

---

## 12. Export list

**Where:** Customers list → Export. Vendors list → Export. "Coming soon" today.

| Endpoint | Query |
|---|---|
| `GET Customers/Export` | `format=pdf\|xlsx`, plus the list's `search`, `type`, `flag`, `branch`, `sort` |
| `GET Vendors/Export` | `format=pdf\|xlsx`, `scope=all\|outstanding`, plus the list filters |

Both return `{ url, fileName, expiresAt }`. Names follow the web: `Customers_<Company>_<date>.<ext>` and `Vendors_<Company>_<date>.<ext>`.

**Acceptance:** the file has exactly the rows the list shows for the same filter.

---

## 13. Import vendors

**Where:** Vendors list → Import vendors. Hidden today.

- **`GET Vendors/Import/Template`:** returns `{ url, fileName, expiresAt }` for the Excel template.
- **`POST Vendors/Import`:** takes the filled file (multipart `file`) with an `Idempotency-Key`. It answers `{ created, skipped, errors: [{ row, field, message }] }`.

**Acceptance:**
- Rows with errors are not saved, and each one is reported with its row number.
- The same file sent twice with the same key imports once.

---

## Out of scope for this document

- **Invoices module:** create and manage invoice, including Edit invoice on a customer's invoice card, `Invoices/{id}`, `Invoices/FormOptions` and `Quotations/ToInvoice`. These are in the contract and will be connected in a separate app change.
- **Offline sync and push:** see `sync_push_requirements.md`.

## Questions for the backend team

1. **Files:** do file endpoints return a link (`{url, fileName, expiresAt}`, preferred) or the file bytes?
2. **Open documents:** should `GET Customers/{id}` and `GET Vendors/{id}` include the open documents (section 3), or should they stay separate?
3. **Permissions:** which permissions guard the opening balance, Close invoices, New payment, Export and Import? Please list each in `actions`.
4. **Receipts and Payments:** will these modules get their own list and detail endpoints? The app only needs Save for now.
5. **Dates:** can you give us a target date for each section, so the app can switch each feature on as it goes live?
