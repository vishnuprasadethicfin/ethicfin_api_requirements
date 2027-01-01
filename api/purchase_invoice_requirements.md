# Purchase invoices: what the mobile app needs from the API

**Date:** 1 January 2027
**For:** the EthicFin backend team
**From:** the EthicFin Pro mobile app team

## What this document is

The app has two kinds of invoice:

- **Sales invoices** (Manage › Sales invoices): invoices the company issues to customers. These are on the API: `GET Invoices`, `GET Invoices/{id}`, `GET Invoices/FormOptions`, `POST Invoices/Save`, `POST Invoices/Receipt`, `POST Invoices/Clone` and `GET Documents/sale/{id}/File`.
- **Purchase invoices** (Manage › Purchases): bills the company receives from vendors. **None of these is on the API.** The app's Purchases list, New purchase, the purchase page, paying a purchase and scanning a bill all still run on sample data.

This document asks for the purchase invoice endpoints, shaped like the sales invoice ones the app already uses, so both modules work the same way.

**All of these are required work for the MVP.**

`15_purchases.md` is an older draft of the same calls from the sample stage: it uses names instead of ids and has no `Idempotency-Key`. Where it and this document differ, this document is the one to build.

## Status on staging (1 January 2027)

No purchase endpoint is in `openapi.yaml`. The only purchase data the app reads today is on a vendor's page:

- `GET Vendors/{id}/Documents?kind=purchases`: the vendor's purchases (read-only)
- `GET Vendors/{id}/Documents/File?kind=purchases`: the vendor's purchases as a PDF
- `GET Vendors/{id}/Open` and `POST Vendors/CloseInvoices`: setting a payment against open purchases

## Rules that apply to every endpoint

The same rules as the sales invoice endpoints:

- **Envelope and headers:** `{ statusCode, statusMessage, response: [ ... ] }`, `Authorization: Bearer <token>`, `Accept-Language`.
- **Ids:** every record and list item is a UUID; dropdown values are sent back as their `id`, never their label.
- **Branch:** the `branch` query parameter (a branch id); empty means all the person's branches.
- **Writes:** every write is a `POST` with an `Idempotency-Key` header. The same key sent again returns the first result and does not save twice.
- **Edits:** a change sends `id` and `version`; a stale `version` answers `409`.
- **Totals:** the server works out every total, VAT and rounding. The app sends no totals.
- **Validation:** `400` with `[{ field, message }]`; nested fields as `lines[0].qty`.
- **Permissions:** each purchase has `actions`; the app offers only what is listed. `403` without permission.
- **Files:** a file endpoint returns `{ url, fileName, expiresAt }`, a short-lived `Files/Temp` link, not the bytes.

## Summary

| # | Feature | Where in the app | Endpoint |
|---|---|---|---|
| 1 | Purchases list | Manage › Purchases | `GET Purchases` |
| 2 | One purchase | Purchase page | `GET Purchases/{id}` |
| 3 | New purchase form | New purchase | `GET Purchases/FormOptions` |
| 4 | Vendor search | New purchase › vendor step | `GET Masters/Vendors/Search` |
| 5 | Save a purchase | New purchase › Save, Edit | `POST Purchases/Save` |
| 6 | Pay a purchase | Purchase page › Pay | `POST Purchases/Payment` |
| 7 | Settle without payment | Purchase page › Settle | `POST Purchases/Settle` |
| 8 | Customs duty | Purchase page › Customs | `POST Purchases/Duty` |
| 9 | Bill photo | New purchase › attach / scan | `POST Files/Upload` |
| 10 | Purchase PDF | Print, Download, Share | `GET Documents/purchase/{id}/File` |
| 11 | Delete | Purchase page › Delete | `POST Purchases/Delete` |
| 12 | Clone | Purchase page › Clone | `POST Purchases/Clone` |
| 13 | Print a vendor's invoices one by one | Vendor page › Print invoices | `GET Vendors/{id}/Documents?kind=purchases`, `GET Documents/purchase/Templates`, `GET Documents/purchase/{id}/File` |

Suggested order: 1, 2, 3, 4, 5, 6, 10, 13, 11, 9, 7, 8, 12.

---

## 1. Purchases list: `GET Purchases`

The purchases of the person's branches, newest invoice date first.

| Query | Meaning |
|---|---|
| `status` | `all`, `notPaid`, `partPaid`, `paid`, `overdue`, `draft` |
| `search` | document number, the vendor's bill number, vendor name or code |
| `from`, `to` | invoice date, `YYYY-MM-DD` |
| `vendorId` | one vendor |
| `branch` | a branch id |
| `page`, `pageSize` | `pageSize` 20, 50 or 100 |

**The answer** (one object):

| Field | Meaning |
|---|---|
| `today`, `currency` | the server's date and the company currency |
| `totals` | `{ count, total, paid, balance }` of every purchase the filter matches, not only this page |
| `items[]` | one row per purchase (below) |
| `page`, `pageSize`, `total`, `hasMore` | paging |

**Each row:** `id`, `number` (our document number), `billNo` (the vendor's own invoice number), `invoiceDate`, `dueDate`, `branch` (id), `vendorId`, `vendorName`, `vendorCode`, `currency`, `taxable`, `vat`, `total`, `paid`, `balance` (null when not posted), `status`, `lineCount`, `hasFiles`, `version`, `actions` (`view`, `edit`, `pay`, `settle`, `customs`, `clone`, `delete`, `print`).

**Acceptance:**
- `totals` match the web's purchase list for the same filter.
- `status` and `balance` are the server's; the app does not work them out from dates.

## 2. One purchase: `GET Purchases/{id}`

The fields of the save request (section 5) with the server's figures, for the purchase page and for Edit:

- the vendor snapshot: `name`, `code`, `vat`, `cr`, `address`
- `lines[]`: `productId`, `code`, `title`, `qty`, `unit`, `rate`, `discount { mode, value, amount }`, `taxCategory`, `taxPercent`, `net`, `tax`, `gross`, `costOnGoods` (the landed cost spread to the line)
- `totals { subtotal, discount, tax, rounding, total }`, `paid`, `balance`
- `costs[]` (landed costs), `duty` (customs, section 8) or null
- `payments[]`: `{ id, number, date, kind: payment | discount | return, amount, account }`
- `files[]`: `{ id, name, url, expiresAt }`
- `history[]`, `approval`, `actions`, `today`

`404` for an unknown purchase or one of another company.

## 3. New purchase form: `GET Purchases/FormOptions`

For the session branch:

| Field | Meaning |
|---|---|
| `today`, `branch`, `employee`, `warehouse` | the form's defaults (ids) |
| `baseCurrency` | the company currency |
| `numberPrefix`, `nextNumber` | our next document number, a preview only |
| `company` | `{ nameEn, nameAr, vat, cr }` for the printed page |
| `dropdowns` | the lists to load with `Masters/Dropdowns`: branches, warehouses, employees, purchaseAccounts, projects, costCenters, units, currencies, taxCategories, costCategories, payAccounts |
| `recentVendors` | vendor ids billed lately |
| `lastPurchaseLines` | each recent vendor's last purchase lines `[{ productId, qty, rate }]`, for "Repeat last purchase" |
| `canPayNow` | the person may post the purchase and pay it in the same step |
| `bills` | `[{ vendorId, billNo, number }]` already entered, so the app warns about a duplicate before saving |

**Also needed in `Masters/Dropdowns`:** `purchaseAccounts` and `costCategories`, which are empty today.

Products: the app uses the existing `GET Masters/Products/Search`, which already serves "the sale and purchase screens". Please confirm it returns `purchasePrice` and `lastPurchase { price, date, vendorId }` for a purchase, so the app can suggest the price.

## 4. Vendor search: `GET Masters/Vendors/Search`

The same as `Masters/Customers/Search`, for vendors: `search` (name, code, VAT number, phone), `page`, `pageSize`.

**Each row:** `id`, `code`, `name`, `nameAr`, `vat`, `cr`, `phone`, `currency`, `paymentTerms`, `creditDays`, `outstanding` (what we owe them, per currency).

## 5. Save a purchase: `POST Purchases/Save`

Creates (`id` null) or changes (`id` and `version`) a purchase. Posted at once unless `asDraft`. The whole save happens or nothing of it does.

```json
{
  "id": null,
  "version": null,
  "asDraft": false,
  "vendorId": "2433d68f-b17b-4972-a246-05160ba8bdbb",
  "billNo": "INV-7781",
  "invoiceDate": "2026-12-28",
  "dueDate": null,
  "branch": "0d6e1a34-94f4-4a3b-9a10-2b5f1c7d8e90",
  "warehouse": null,
  "employee": null,
  "type": "normal",
  "account": "<purchase account id>",
  "currency": "SAR",
  "conversionRate": 1,
  "project": null,
  "costCenter": null,
  "details": { "orderNo": "", "blNo": "", "remark": "" },
  "lines": [
    {
      "productId": "2f6d1c50-1111-4222-8333-944455556666",
      "title": "Arena drinking water",
      "qty": 24,
      "unit": "CTN",
      "rate": 180,
      "discount": { "mode": "percent", "value": 5 },
      "taxCategory": "<tax code id>"
    }
  ],
  "discounts": [{ "mode": "amount", "value": 50 }],
  "costs": [
    { "category": "<cost category id>", "description": "Truck Dammam", "billNo": "F-221", "date": "2026-12-28", "amount": 230, "taxPercent": 15, "payAccount": "<money account id>" }
  ],
  "updateStock": true,
  "payments": [{ "account": "<money account id>", "amount": 1000, "reference": "TRX-55120" }],
  "files": ["<file id from Files/Upload>"]
}
```

| Field | Rule |
|---|---|
| `type` | `normal` or `import` (an import can later take customs duty) |
| `dueDate` | empty: from the vendor's credit days |
| line `productId` | null for a typed line; `title` is then required |
| line tax | `taxCategory` (wins) or `taxPercent`; with neither, the item's own tax |
| `costs` | landed costs, spread over the lines as cost on goods |
| `payments` | new purchases only, not with `asDraft`: money paid now from a money account |
| `files` | ids returned by `Files/Upload` (section 9) |

**Answer:** the purchase as a row of `GET Purchases`, plus `files.pdf` (the `Documents/purchase/{id}/File` path).

**Errors:**
- `400` with field errors
- `409` for a stale `version`, a key used for another save, or **the same vendor bill number already entered** (with the existing purchase's `number` in the message)
- `422` for a business rule (closed period, a draft with payments)

**Acceptance:**
- The saved purchase shows on the web with the same totals the app shows after the answer.
- The same `Idempotency-Key` sent twice saves once.
- Stock goes up only when `updateStock` is true.

## 6. Pay a purchase: `POST Purchases/Payment`

Money paid against one posted purchase, or a discount the vendor gave, as the web's Pay.

```json
{
  "purchaseId": "5c9a1e22-0f4d-4a7b-b3c8-7e2d6f1a0b44",
  "kind": "payment",
  "amount": 475,
  "account": "<money account id>",
  "date": "2026-12-31",
  "chequeNo": null,
  "chequeDate": null,
  "reference": "TRX-55120",
  "remark": ""
}
```

- `kind`: `payment` or `discount`.
- A cheque payment needs `chequeNo` and `chequeDate`; it then appears among the vendor's post-dated cheques (`Vendors/{id}/Cheques`).
- Not more than the balance (`422`).

**Answer:** the purchase as a row of `GET Purchases`, with the payment's `{ id, number }`.

## 7. Settle without a payment: `POST Purchases/Settle`

Closes the balance by a purchase return or as settled.

```json
{ "purchaseId": "…", "version": 3, "settlement": "purchaseReturn", "remark": "Damaged cartons returned" }
```

`settlement`: `purchaseReturn` or `settled`. **Answer:** the updated row.

## 8. Customs duty: `POST Purchases/Duty`

Adds or replaces the customs duty of an import purchase.

```json
{
  "purchaseId": "…",
  "version": 3,
  "date": "2026-12-31",
  "payable": 420,
  "cifPercent": 2,
  "dutyPercent": 5,
  "vatPercent": 15,
  "otherCharges": 35,
  "method": "byValue",
  "account": "<money account id>"
}
```

`method`: `equally`, `byValue` or `byQuantity`, which is how the duty is spread over the lines as cost. **Answer:** the updated row.

## 9. Bill photo: `POST Files/Upload`

The photo of the vendor's bill, taken or scanned in New purchase. This is also needed for the profile photo (`Auth/ProfilePhoto`) and for vendor import.

- multipart `file` (JPEG, PNG or PDF, up to 10 MB) with an `Idempotency-Key`
- **Answer:** `{ id, name, size, contentType }`; the `id` goes into `Purchases/Save` `files`

## 10. Purchase PDF: `GET Documents/purchase/{id}/File`

As `GET Documents/sale/{id}/File`: query `lang` (`en`, `ar`, `ur`, `hi`, `ms`); answers `{ url, fileName, expiresAt }`; `503` when no PDF can be made.

## 11. Delete: `POST Purchases/Delete`

```json
{ "id": "…", "version": 3 }
```

Refused (`422`) for a posted purchase that has payments, unless the company allows it, with the reason in the message.

## 12. Clone: `POST Purchases/Clone`

As `Invoices/Clone`: body `{ purchaseId }`; nothing is saved. Answers the `Purchases/Save` map with today's date, no payments, no bill number and no files.

## 13. Print a vendor's invoices one by one

**Where:** Vendor page › Print invoices.

**Today:** Print invoices asks for a period and opens one PDF of all the vendor's purchases in it (`GET Vendors/{id}/Documents/File?kind=purchases`). The person cannot pick one invoice or choose how it looks.

**What the app will do:** Print invoices opens the vendor's purchase invoices as a list. The person opens one invoice and prints, downloads or shares it with a print template. The period PDF stays as a "Print all" option.

The app will build the screen after these endpoints are agreed, so please answer the questions below before building.

### 13.1 The list: `GET Vendors/{id}/Documents?kind=purchases`

This endpoint is on staging already. Please add to it:

| Query | Meaning |
|---|---|
| `search` | our document number or the vendor's bill number |
| `status` | `all`, `notPaid`, `partPaid`, `paid`, `overdue` |

| New field on each row | Meaning |
|---|---|
| `lineCount` | how many lines the invoice has |
| `hasFiles` | the invoice has an attached bill |
| `actions` | includes `print` when the person may print this invoice |

**Acceptance:**
- A row's `id` is the purchase id that `GET Documents/purchase/{id}/File` (section 10) and `GET Purchases/{id}` (section 2) accept.
- Only posted purchases appear when `kind=purchases`; drafts are left out.
- Sorted by invoice date, newest first, with the same `page`, `pageSize`, `total`, `hasMore` and `totals` as today.

*Alternative:* `GET Purchases?vendorId=<id>` (section 1) gives the same list. The app would use it once section 1 is live. Please tell us which one you prefer, so the app builds on one only.

### 13.2 Print templates: `GET Documents/purchase/Templates`

The print templates the company has set up for purchase invoices, as the web's print options.

```json
[
  { "id": "a1f0c9e2-3b4d-4e5f-8a6b-7c8d9e0f1a2b", "name": "Standard A4", "paper": "A4", "isDefault": true },
  { "id": "b2e1d0f3-4c5e-4f6a-9b7c-8d9e0f1a2b3c", "name": "Thermal 80 mm", "paper": "80mm", "isDefault": false }
]
```

- `paper`: `A4`, `A5` or `80mm`.
- Exactly one template is `isDefault`.
- An empty list means the company has one layout only; the app then shows no template choice.

### 13.3 One invoice's PDF: `GET Documents/purchase/{id}/File`

As section 10, with one more query:

| Query | Meaning |
|---|---|
| `template` | a template id from 13.2; empty uses the default template |
| `lang` | `en`, `ar`, `ur`, `hi`, `ms` |

Answers `{ url, fileName, expiresAt }`.

**Acceptance:**
- The PDF matches the web's printed purchase invoice for the same template and language.
- An unknown `template` answers `400` with field `template`.
- A purchase of another vendor or company answers `404`.
- `403` when the row's `actions` has no `print`.

---

## Out of scope for this document

- Purchase orders and goods received notes.
- Purchase returns as their own documents (only settling by return, section 7).
- Reading a bill with AI (the app's scan step stays on the phone for now).

## Questions for the backend team

1. **Duplicate bill:** should `Purchases/Save` refuse a repeated vendor bill number (`409`), or warn and let the person save anyway with a flag?
2. **Vendor search:** can `Masters/Vendors/Search` be added, or should the app use `GET Vendors?search=` for the picker?
3. **Files:** is `Files/Upload` (S28-T07) planned, and will the same upload serve the profile photo?
4. **Permissions:** which `actions` names guard pay, settle, customs, delete and clone?
5. **Dates:** can you give us a target date for each section, so the app can switch each feature on as it goes live?
6. **Vendor invoice list (section 13):** should the list come from `Vendors/{id}/Documents?kind=purchases` (live today) or from `Purchases?vendorId=` (section 1)?
7. **Print templates (section 13):** does the web have more than one purchase invoice template per company? If not, we drop 13.2 and the `template` query.
8. **Sales invoices:** should the same template choice come to `Documents/sale/{id}/File`, so a customer's invoices can print the same way later?
