# Sales Quotations: API requirements

> **Now built.** The staging contract (`/api/docs/openapi.yaml`, tag Quotations) is the reference from here on, and the app is connected to it (OpenSpec change `connect-quotations-api`). Where this request and the contract differ, the contract wins. Still open: `Invoices/Save` with `quotationId`, the `Documents/quotation` PDF, and bank details and the company address for printed documents.

The API the mobile app needs for **Sales › Quotations**: the quotation list, New quotation, revising a quotation, the quotation page, and turning a quotation into an invoice.

| | |
|---|---|
| Screens | `requirement/1.png`, `2.png` (New quotation), `3.png`, `4.png` (quotation view) of the web app |
| App today | Built and working on bundled sample data: `assets/data/quotations_sample.json` and `assets/data/quotation_form_sample.json`. Quotations saved on the phone stay on the phone. |
| When the API is ready | The app swaps its sample source for the calls below. Screens do not change. |

Everything in [../api/00_conventions.md](../api/00_conventions.md) applies here too:

- the response format `{ statusCode, statusMessage, response: [] }`
- the headers, including `Idempotency-Key` on every save
- `lang` and time zones
- amounts as numbers
- paging
- the `id`, `clientId`, `version` and `number` fields

Errors follow [../api/01_errors.md](../api/01_errors.md). PDFs and share links use the existing `Documents/quotation/...` calls in [../api/04_files.md](../api/04_files.md).

---

## Endpoints

| Method | Path | Purpose | Offline |
|---|---|---|---|
| GET | `Quotations` | List, chip counts, open value | cached |
| GET | `Quotations/FormOptions` | New quotation setup | cached |
| GET | `Quotations/PriceInsight` | Price history of one item for one customer | cached |
| POST | `Quotations/Save` | Create, edit a draft, or revise | queued |
| GET | `Quotations/{id}` | One quotation with every revision and its history | cached |
| POST | `Quotations/Status` | Mark sent, won or lost | queued |
| POST | `Quotations/ToInvoice` | The New invoice draft a quotation becomes | — |
| POST | `Quotations/Delete` | Delete | queued |
| GET | `Documents/quotation/{id}/File` | PDF for Print and Download (exists) | — |
| POST | `Documents/quotation/{id}/ShareLink` | Email and share (exists) | — |

Changed endpoints:

| Endpoint | Change |
|---|---|
| `POST Invoices/Save` | Optional `quotationId`. The quotation becomes Converted in the same transaction as the invoice save |
| `GET Menus` | Sales menu item with `route: "quotations"`; quick action `newQuotation` |
| `GET Masters/Products/Search` | Optional price-insight fields when `customerId` is sent (see below) |
| `POST Sync/Push` | New `entity: "quotations"` |

---

## Rules

### Statuses

Stored statuses: `draft`, `sent`, `won`, `lost`, `converted`.

**Expired is never stored.** A `draft` or `sent` quotation whose `validUntil` is before today shows as Expired. "Today" is in the user's time zone. The server returns `shownStatus` so every client agrees on it.

| Action | Allowed from | Result |
|---|---|---|
| Save as draft (new) | — | `draft`, R0 |
| Save & mark as sent (new) | — | `sent`, R0 |
| Edit and save a draft | `draft` | Same revision is replaced (a draft was never sent, so no new revision) |
| Revise | `sent` (also when Expired) | Next revision (R1, R2…), status stays `sent` |
| Mark as sent | `draft` | `sent` |
| Mark won | `sent` | `won` |
| Mark lost | `sent` | `lost`, `lostReason` required |
| Convert to invoice | `sent`, `won` | `converted`, `invoiceId` and `invoiceNumber` set |
| Delete | any except `converted` | Gone from the list |

Anything else is refused with `422` (messages below). Won, Lost and Converted quotations are settled and cannot be revised.

### Numbers

- Format comes from the settings: `QT-0001` (`numberPrefix`, `numberDigits`). The app shows the next number on New quotation; the server confirms it or gives the next free one.
- The number stays the same through every revision. The revision is shown beside it: `QT-0002 · R1`.
- A deleted quotation's number is **never given again**.

### Revisions and history

- Every quotation has at least R0. Revisions are kept oldest first; the last one is current.
- Each revision is a full copy: date, valid until, lines, discount on the total, payment terms, terms. Earlier revisions stay readable and printable.
- `history` is a log of events, oldest first: `created`, `sent`, `revised` (with `rev`), `won`, `lost` (with `reason`), `converted` (with `invoiceNumber`). Each event has `at` (date-time with offset) and `by` (user name).

### Totals

The server works out the totals and ignores any totals the app sends. The app uses the same rule to show totals while the form is filled in, so the two must match to the cent.

| Figure | Rule |
|---|---|
| Line gross | `qty × rate` |
| Line net | gross − line `discount` (an amount, not a percent) |
| Subtotal | Sum of line gross |
| After line discounts | Subtotal − sum of line discounts |
| Discount on the total | `percent`: after line discounts × value / 100. `amount`: value |
| Spread | The discount on the total is shared over the lines by their net, so each line's VAT is on what is left of it |
| Tax | Sum of (line net − its share) × `vatRate` / 100 |
| Discount | Line discounts + discount on the total |
| Total | Subtotal − discount + tax |
| Rounding | Only the totals are rounded (2 decimals, 3 for KWD/BHD/OMR), not each line, as the web does |
| Base currency | `total × rate`, for the open value on the list |

Worked example (QT-0002): 5 × 20.00 = 100.00, line discount 10.45 → 89.55, VAT 15% → 13.4325 → **13.43**, total **102.98**.

### Validation (`400`, per field)

| `field` | Rule | Message (en) |
|---|---|---|
| `customerId` | Required, an active customer | Choose a customer. |
| `branch` | Required, a branch the user may use | Choose a branch. |
| `currency` | Required | Choose a currency. |
| `validUntil` | On or after `date` | Valid until must be on or after the quotation date. |
| `lines` | At least one | Add at least one line. |
| `lines[i].description` | Not empty | Line {n}: describe the item. |
| `lines[i].qty` | Above 0 | Line {n}: enter a quantity above 0. |
| `lines[i].rate` | 0 or more (0 is allowed, for a free item) | Line {n}: enter a rate of 0 or more. |
| `discount` | Not negative, not more than "after line discounts" | The discount can't be more than the subtotal. |

`n` is 1-based in messages; `field` uses the 0-based index (`lines[0].qty`), as in [../api/01_errors.md](../api/01_errors.md).

A line may be a typed line with no product (`productId` empty), for example a one-off service.

---

## GET `Quotations`

Query: `branch` (empty = all), `status` (`all`, `draft`, `sent`, `won`, `lost`, `expired`), `search` (number or customer name), `from`, `to`, `page`, `pageSize`.

- `status=all` includes converted quotations.
- `status=expired` means the shown status, not the stored one.
- Sort: newest `date` first, then the higher number first. The app groups by day.
- The `counts` and `open` figures in the sample below are only examples.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "today": "2026-12-19",
      "baseCurrency": "SAR",
      "counts": { "all": 12, "draft": 3, "sent": 4, "won": 1, "lost": 1, "expired": 2 },
      "open": { "count": 6, "value": 18755.40 },
      "items": [
        {
          "id": "q_0002",
          "number": "QT-0002",
          "rev": 0,
          "status": "sent",
          "shownStatus": "sent",
          "date": "2026-12-18",
          "validUntil": "2027-01-18",
          "customerId": "P-00002",
          "customerName": "Rlya",
          "branch": "BR02",
          "currency": "SAR",
          "total": 102.98,
          "totalBase": 102.98,
          "lineCount": 1,
          "invoiceNumber": null,
          "version": 1
        }
      ],
      "page": 1, "pageSize": 50, "total": 12, "hasMore": false
    }
  ]
}
```

| Field | Rule |
|---|---|
| `today` | The day `shownStatus` was worked out for, in the user's time zone. "Expired" and the open value depend on it |
| `counts` | One count per status chip, with the same filters (branch, search, dates) but without the `status` filter |
| `open` | Draft and Sent quotations that have not expired: how many, and `totalBase` added up in the base currency |
| `total` | Current revision's total, in the quotation's currency |

---

## GET `Quotations/FormOptions`

Setup for New quotation. Query: `branch`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "branch": "BR02",
      "employee": "varsha",
      "baseCurrency": "SAR",
      "numberPrefix": "QT-",
      "numberDigits": 4,
      "nextNumber": "QT-0013",
      "validityDays": 30,
      "branches": [
        { "id": "BR01", "name": "Head office" },
        { "id": "BR02", "name": "India branch" }
      ],
      "currencies": [
        { "id": "SAR", "rate": 1 },
        { "id": "USD", "rate": 3.75 },
        { "id": "AED", "rate": 1.02 }
      ],
      "paymentTerms": ["Due on receipt", "Net 15", "Net 30", "Net 60", "50% advance"],
      "termsTemplates": [
        {
          "id": "standard",
          "name": "Standard quotation",
          "text": "1. Payment is due within 30 days.\n2. Goods remain our property until paid in full."
        }
      ],
      "lostReasons": ["Price too high", "Chose a competitor", "No longer needed", "No response"],
      "printTemplates": [{ "id": "150", "name": "Standard", "default": true }],
      "recentCustomers": ["P-00002", "P-00001"]
    }
  ]
}
```

| Field | Rule |
|---|---|
| `validityDays` | Valid until starts at date + this many days |
| `currencies[].rate` | One unit of the currency in the base currency |
| `paymentTerms` | Default is the customer's own; the user may change it |
| `termsTemplates` | Picking one fills Terms; the user may edit the text |
| `lostReasons` | Choices on Mark lost; the user may also type a reason |
| `printTemplates` | The template picker on the quotation page; `id` goes to `Documents/quotation/{id}/File?template=` |
| Labels | Translated into the request language |

Customers and items come from the picker searches, not from this call.

### Customer picker: `GET Masters/Customers/Search`

The quotation also shows a customer facts card. Each item needs these fields, besides what it returns today:

| Field | Example | Shown as |
|---|---|---|
| `vat` | `3767675676565673` | VAT number |
| `cr` | `3457654567` | CR number |
| `paymentTerms` | `Due on receipt` | Default payment terms |
| `currency` | `SAR` | Default currency, and the "usual currency" fact |
| `email` | `purchase@alwaha.example` | Email on the quotation page |
| `address` | `King Fahd Rd, Olaya, Riyadh 12211` | Bill-to on the printed page |

### Item picker: `GET Masters/Products/Search`

Called with `customerId` (and `branch`). Search matches the name, code or barcode, because the form has a barcode button. When `customerId` is sent, each item also carries a short price insight for that customer:

```json
{
  "id": "ITM-0001",
  "code": "ITM-0001",
  "name": "Arena drinking water",
  "barcode": "6281000100011",
  "service": false,
  "unit": "BTL",
  "taxPercent": 15,
  "available": 977,
  "price": 20.00,
  "purchasePrice": 15.00,
  "purchaseDate": "2026-11-24",
  "insight": {
    "last": 20.00,
    "prev": 20.00,
    "invoiceNumber": "INV-0005",
    "invoiceDate": "2026-11-14",
    "lastQty": 1,
    "avgPrice": 20.00,
    "salesCount": 5
  }
}
```

| Field | Rule |
|---|---|
| `price` | Selling price; the line's rate starts here |
| `available` | Stock in the branch; `null` for a service. The app warns when qty is more than this |
| `insight.last`, `prev` | The last two prices this customer was invoiced for the item. `null` if never sold to them |
| `insight.avgPrice`, `salesCount` | Average selling price over all customers; `salesCount: 0` hides it |
| `purchasePrice` | Latest purchase price, for the margin. `null` hides the margin. Send only to users allowed to see cost |

The app works out the margin itself: `(rate − purchasePrice) / rate`.

---

## GET `Quotations/PriceInsight`

The "More" sheet: the price history of one item. Query: `productId`, `customerId`, `limit` (default 20).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "productId": "ITM-0001",
      "prices": [
        { "date": "2026-12-09", "price": 19.00, "docType": "sale", "docNumber": "INV-0066", "party": "Noor Medical Center" },
        { "date": "2026-11-24", "price": 15.00, "docType": "purchase", "docNumber": "PUR-0031", "party": "Purchase" },
        { "date": "2026-11-14", "price": 20.00, "docType": "sale", "docNumber": "INV-0005", "party": "Rlya" }
      ]
    }
  ]
}
```

Newest first. Sales to every customer and the purchases, so the user can compare. Leave out purchase rows for users who may not see cost.

---

## POST `Quotations/Save`

One call for all three cases:

| Case | `id` | `reviseOf` | Server |
|---|---|---|---|
| New quotation | `null` | `null` | Creates R0 with the next number |
| Edit a draft | the quotation id | `null` | Replaces the draft's current revision |
| Revise a sent quotation | `null` | the quotation id | Adds the next revision, keeps the number |

`asSent: true` is **Save & mark as sent**: it sets `sent` and adds a `sent` event. `asSent: false` is **Save as draft**. On a sent quotation being revised, it stays `sent` either way.

Request map:

```json
{
  "id": null,
  "reviseOf": "q_0002",
  "clientId": "4a2e9c10-7b3d-4f1e-9a55-0c8d2b6e1f37",
  "version": 1,
  "lang": "en",
  "asSent": true,
  "number": "QT-0002",
  "date": "2026-12-19",
  "validUntil": "2027-01-18",
  "branch": "BR02",
  "customerId": "P-00002",
  "currency": "SAR",
  "conversionRate": 1,
  "reference": "",
  "lines": [
    {
      "productId": "ITM-0001",
      "description": "Arena drinking water",
      "unit": "BTL",
      "qty": 5,
      "rate": 20.00,
      "discount": 10.45,
      "taxPercent": 15
    }
  ],
  "discount": { "mode": "amount", "value": 0 },
  "paymentTerms": "Due on receipt",
  "termsTemplate": "standard",
  "terms": "1. Payment is due within 30 days.\n2. Goods remain our property until paid in full."
}
```

| Field | Rule |
|---|---|
| `version` | Sent when editing or revising; `409` if the quotation changed meanwhile |
| `number` | Suggested by the app for a new quotation; ignored when revising |
| `lines[].discount` | An amount off that line |
| `discount` | Discount on the total. `mode`: `percent`, `amount` |
| `reference` | The customer's reference (their PR or PO number), free text |
| Totals | Not sent. Server works them out (see Totals) |

Response: the full quotation, as `GET Quotations/{id}`.

Errors:

| Code | When |
|---|---|
| `400` | Fields (see Validation) |
| `409` | `version` is old, or the number is taken |
| `422` | Revising a won, lost or converted quotation: "Won, lost and converted quotations can't be revised." |

---

## GET `Quotations/{id}`

The quotation page. Query: `rev` (optional; default the current revision for `lines` and `totals`, every revision is always in `revisions`).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "id": "q_0006",
      "number": "QT-0006",
      "status": "sent",
      "shownStatus": "sent",
      "version": 3,
      "branch": "BR01",
      "branchName": "Head office",
      "customer": {
        "id": "P-00005",
        "name": "Blue Ocean Imports LLC",
        "vat": "",
        "cr": "",
        "email": "buying@blueocean.example",
        "address": "Jebel Ali Free Zone, Dubai"
      },
      "currency": "USD",
      "conversionRate": 3.75,
      "reference": "BO-RFQ-118",
      "lostReason": null,
      "invoiceId": null,
      "invoiceNumber": null,
      "revisions": [
        {
          "rev": 0,
          "at": "2026-12-04T12:10:00+03:00",
          "by": "admin",
          "date": "2026-12-04",
          "validUntil": "2027-01-03",
          "lines": [
            { "productId": "ITM-0002", "description": "Office chair, ergonomic", "unit": "PCS", "qty": 20, "rate": 120.00, "discount": 0, "taxPercent": 0 }
          ],
          "discount": { "mode": "amount", "value": 0 },
          "paymentTerms": "50% advance",
          "terms": "1. Prices are valid until the date above.\n2. Delivery within 14 days of the purchase order.\n3. Installation is quoted separately.",
          "totals": { "subtotal": 2400.00, "discount": 0, "tax": 0, "total": 2400.00 }
        },
        {
          "rev": 1,
          "at": "2026-12-11T15:22:00+03:00",
          "by": "admin",
          "date": "2026-12-11",
          "validUntil": "2027-01-10",
          "lines": [
            { "productId": "ITM-0002", "description": "Office chair, ergonomic", "unit": "PCS", "qty": 25, "rate": 118.00, "discount": 0, "taxPercent": 0 },
            { "productId": "SRV-0001", "description": "Installation service", "unit": "HRS", "qty": 10, "rate": 32.00, "discount": 0, "taxPercent": 0 }
          ],
          "discount": { "mode": "percent", "value": 2 },
          "paymentTerms": "50% advance",
          "terms": "1. Prices are valid until the date above.\n2. Delivery within 14 days of the purchase order.\n3. Installation is quoted separately.",
          "totals": { "subtotal": 3270.00, "discount": 65.40, "tax": 0, "total": 3204.60 }
        }
      ],
      "history": [
        { "type": "created", "at": "2026-12-04T12:10:00+03:00", "by": "admin" },
        { "type": "sent", "at": "2026-12-04T12:12:00+03:00", "by": "admin" },
        { "type": "revised", "at": "2026-12-11T15:22:00+03:00", "by": "admin", "rev": 1 },
        { "type": "sent", "at": "2026-12-11T15:24:00+03:00", "by": "admin" }
      ],
      "actions": ["revise", "email", "convert", "won", "lost", "delete", "print", "download"]
    }
  ]
}
```

| Field | Rule |
|---|---|
| `revisions` | Oldest first; the last is current. `totals` are worked out per revision |
| `history` | Oldest first. `lost` has `reason`; `converted` has `invoiceNumber` |
| `actions` | What this user may do now, from the status and their role. The app hides the others |
| `customer` | As it is now, for the page and the printed bill-to |

---

## POST `Quotations/Status`

Mark as sent, won or lost.

```json
{ "clientId": "b71d0a3e-5c2f-4e9b-8d14-6a0f3e2c9b75", "id": "q_0004", "version": 2, "status": "lost", "reason": "Price too high" }
```

| `status` | Allowed from | Note |
|---|---|---|
| `sent` | `draft` | |
| `won` | `sent` | |
| `lost` | `sent` | `reason` required: a `lostReasons` value or typed text |

Response: the full quotation. Errors: `422` "That can't be done to this quotation now.", `409` old `version`.

---

## Convert to invoice

The app opens **New invoice** filled from the quotation. The user may change it, then saves it as a normal invoice. The quotation becomes Converted only when that invoice is saved.

### POST `Quotations/ToInvoice`

```json
{ "id": "q_0010" }
```

Response: a New invoice draft, the same map as the `Invoices/Save` request (as `Invoices/Clone` returns), with:

| Invoice field | From the quotation |
|---|---|
| `customerId` | Quotation customer |
| `currency`, `conversionRate` | Quotation currency and rate |
| `lines` | Current revision's lines: product, description as title, unit, qty, rate, line discount as an `amount` discount, tax percent |
| `discounts` | The discount on the total, same mode and value |
| `terms` | Quotation terms, when not empty |
| `details.refNo` | Quotation number |
| `quotationId` | Quotation id |
| `number`, `date`, `dueDate` | A new invoice number, today, due from the customer's credit days |

`422` when the quotation is not `sent` or `won`.

### POST `Invoices/Save` with `quotationId`

`Invoices/Save` takes an optional `"quotationId": "q_0010"`. When it is set, the server saves the invoice and marks the quotation `converted` **in one transaction**. It sets `invoiceId` and `invoiceNumber` and adds a `converted` history event. If the quotation can no longer be converted (someone else converted or deleted it), the invoice is refused with `422`, so one quotation never becomes two invoices.

The invoice save response adds `"quotation": { "id": "q_0010", "number": "QT-0010", "status": "converted" }`.

"Convert › To sales order" shows "Coming soon" in the app and needs no API yet.

---

## POST `Quotations/Delete`

```json
{ "clientId": "e3c4a1f0-2b7d-4d6e-9a01-5f8c7b2e4d90", "id": "q_0011", "version": 1 }
```

Response: `[]`. Allowed for every status except `converted`: `422` "Converted quotations can't be deleted." The number is not given again. A soft delete is fine.

---

## Print, download and email

The existing calls in [../api/04_files.md](../api/04_files.md), with `{type}` = `quotation`:

| App action | Call |
|---|---|
| Print, Download | `GET Documents/quotation/{id}/File?format=pdf&template=150&lang=en&rev=1` |
| Email | `POST Documents/quotation/{id}/ShareLink` with `"channel": "email"`. The app opens the mail app to the customer's `email`, with `message` as the body |

Needed for quotations:

- `rev` query on `File` and in the `ShareLink` body: print an earlier revision. Default is the current one.
- The printed page shows:
  - the title "Quotation / عرض سعر", the number and revision, date and valid until, and the customer's reference
  - a status ribbon: Draft, Expired, Won, Lost or Converted. None on Sent.
  - company name, VAT, address
  - bill-to: customer name, VAT, CR, address
  - lines: code, description, unit, qty, rate, discount, net, VAT %, VAT, total
  - totals and the amount in words in the quotation currency, e.g. "One hundred two SAR and 98/100 only"
  - company bank (name, account, IBAN)
  - terms
  - a signature line
- RTL for `ar` and `ur`, as other documents.

---

## Menus

| Where | Value |
|---|---|
| `GET Menus` Sales group | `{ "id": "sales.quotations", "icon": "quote", "route": "quotations", "name": "Quotations", "enabled": true }` |
| Quick action / intent | `route: "newQuotation"` |
| Permissions | Not sent to users without quotation access (as other menus); calls return `403` |

The app has the routes `quotations`, `newQuotation`, `quotationDetail` and `quotationPrint`.

---

## Offline and sync

As invoices ([../api/03_sync.md](../api/03_sync.md)):

| Change | `entity` | `op` |
|---|---|---|
| Save (new, edit, revise) | `quotations` | `create` / `update`, with `data` = the `Quotations/Save` map |
| Status | `quotations` | `status`, with `data` = `{ "status": "won" }` |
| Delete | `quotations` | `delete` |

- A quotation saved offline has a temporary number (`OFF-6D1F-0004`). The server gives the real number on push and returns it in the sync result.
- A quotation for a customer created offline uses `customerClientId` and `dependsOn`, as invoices do.
- Convert to invoice needs internet. It is not queued.

---

## Error messages

New `422` messages, in the request language:

| Case | `statusMessage` (en) |
|---|---|
| Revise won, lost or converted | Won, lost and converted quotations can't be revised. |
| Status change not allowed | That can't be done to this quotation now. |
| Delete converted | Converted quotations can't be deleted. |

The app already has these texts in en, ar, ur, hi and ms. It shows `statusMessage` when the server sends one, and its own text otherwise.

---

## Questions for the backend team

1. Does the web app store "Expired", or work it out from Valid until as here? The app expects it worked out.
2. Is a revision a full copy (as here) or only the changed fields? The page shows and prints any earlier revision in full.
3. Editing a draft replaces its revision instead of adding R1. Is that the web's rule too?
4. Who may see purchase price and margin in the price insight?
5. Can the customer search return `cr`, `paymentTerms`, `currency`, `email` and `address`, or should the app call `Customers/{id}` after the pick?
6. Should quotations reserve stock? The app only warns when qty is more than `available`.
