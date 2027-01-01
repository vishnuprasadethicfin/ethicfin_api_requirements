# Receipts and payments: what the mobile app needs from the API

**Date:** 1 January 2027
**For:** the EthicFin backend team
**From:** the EthicFin Pro mobile app team

## What this document is

The app has two money modules:

- **Receipts** (Manage › Receipts): money received, from a customer or from another party such as rent income or scrap sales.
- **Payments** (Manage › Payments): money paid out, to a vendor, an employee or another party such as office rent or electricity.

Each module has a list, a receipt or payment page with its printed voucher, and a New receipt or New payment form. The same forms also open from a customer's or vendor's page ("New receipt", "New payment").

**None of these is on the API.** The screens are built and run on sample data kept on the phone. A receipt or payment saved in the app today stays on that phone and never reaches the books.

**All of these are required work for the MVP.**

This document replaces section 5 of `customer_vendor_pending_features_requirements.md`, which asked only for the two save calls. The save bodies below keep the same field names.

## Status on staging (1 January 2027)

No receipt or payment endpoint is in `openapi.yaml`. `POST Receipts/Save`, `POST Payments/Save`, `GET Receipts/FormOptions` and `GET Payments/FormOptions` answer `404`.

What the app already uses and will keep using:

| Endpoint | Used for |
|---|---|
| `GET Customers/{id}/Open` | a customer's open invoices and wallet, for "Close invoices" on New receipt |
| `GET Vendors/{id}/Open` | a vendor's open purchases and wallet, on New payment |
| `POST Customers/CloseInvoices`, `POST Vendors/CloseInvoices` | setting money already received or paid against invoices later |
| `GET Masters/Customers/Search` | the customer picker |
| `POST Invoices/Receipt` | receiving money from the sales invoice page (stays as it is) |

## Rules that apply to every endpoint

The same rules as the sales invoice endpoints:

- **Envelope and headers:** `{ statusCode, statusMessage, response: [ ... ] }`, `Authorization: Bearer <token>`, `Accept-Language`.
- **Ids:** every record and list item is a UUID. Dropdown values are sent back as their `id`, never their label.
- **Branch:** the `branch` query parameter (a branch id). Empty means all the person's branches.
- **Writes:** every write is a `POST` with an `Idempotency-Key` header. The same key sent again returns the first result and does not save twice.
- **Totals:** the server works out every total and balance. The app sends no totals.
- **Validation:** `400` with `[{ field, message }]`. Nested fields are named like `allocate[0].amount`.
- **Permissions:** each record has `actions`. The app offers only what is listed, and `403` comes back without permission.
- **Dates and money:** dates are `YYYY-MM-DD`. Money is a number, and every figure carries its `currency`.
- **Files:** a file endpoint returns `{ url, fileName, expiresAt }`, a short-lived `Files/Temp` link, not the bytes.

## Summary

| # | Feature | Where in the app | Endpoint |
|---|---|---|---|
| 1 | Receipts list | Manage › Receipts | `GET Receipts` |
| 2 | One receipt | Receipt page and voucher | `GET Receipts/{id}` |
| 3 | New receipt form | New receipt | `GET Receipts/FormOptions` |
| 4 | Save a receipt | New receipt › Save | `POST Receipts/Save` |
| 5 | Payments list | Manage › Payments | `GET Payments` |
| 6 | One payment | Payment page and voucher | `GET Payments/{id}` |
| 7 | New payment form | New payment | `GET Payments/FormOptions` |
| 8 | Vendor search | New payment › vendor | `GET Masters/Vendors/Search` |
| 9 | Save a payment | New payment › Save | `POST Payments/Save` |
| 10 | Voucher PDF | Print, Share, PDF on the voucher | `GET Documents/receipt/{id}/File`, `GET Documents/payment/{id}/File` |
| 11 | Export the list | Receipts and Payments lists › Export | `GET Receipts/Export`, `GET Payments/Export` |

Suggested order: 3, 4, 7, 9, 1, 5, 2, 6, 8, 10, 11.

Sections 3, 4, 7 and 9 come first because they let people record money. The lists and pages follow.

---

## 1. Receipts list: `GET Receipts`

The receipts of the person's branches, newest first.

| Query | Meaning |
|---|---|
| `from`, `to` | receipt date, both included |
| `branch` | a branch id |
| `mode` | `all`, `cash`, `bank`, `card`, `cheque` (the chips over the list) |
| `customerId` | one customer |
| `receivedBy` | an employee id |
| `project` | a project id |
| `search` | receipt number, party name or code, reference, or a settled invoice number |
| `page`, `pageSize` | `pageSize` 20, 50 or 100 |

**The answer:**

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "today": "2027-01-01",
      "currency": "SAR",
      "totals": { "count": 14, "received": 18450.0, "onAccount": 500.0 },
      "modeCounts": { "all": 14, "cash": 6, "bank": 5, "card": 2, "cheque": 1 },
      "items": [
        {
          "id": "8f1c…",
          "number": "RCPT/23/1079",
          "date": "2026-12-30",
          "branch": "0d6e…",
          "paymentBranch": "0d6e…",
          "category": "customer",
          "partyId": "c2c2…",
          "party": "Al Waha Trading",
          "partyCode": "C-1001",
          "amount": 1800.0,
          "currency": "SAR",
          "mode": "bank",
          "account": "Al Rajhi · 4410",
          "receivedBy": "admin",
          "project": "Riyadh Metro fit-out",
          "reference": "TRX-55123",
          "settledCount": 1,
          "onAccount": 0.0,
          "version": 1,
          "actions": ["view", "print"]
        }
      ],
      "page": 1,
      "pageSize": 20,
      "total": 14,
      "hasMore": false
    }
  ]
}
```

- **`category`:** `customer` or `other`. For `other`, `partyId` is the income account's id and `party` is its name.
- **`totals` and `modeCounts`:** cover every receipt the filter matches, not only this page. `modeCounts` ignores the `mode` filter, so each chip can show its count.
- **`onAccount`:** the part not set against any invoice, which stays in the customer's wallet.

**Acceptance:**
- `totals.received` matches the web's receipt list for the same period and branch.
- A receipt saved on the web appears in the app's list, and the reverse.

## 2. One receipt: `GET Receipts/{id}`

The list row (section 1), plus:

```json
{
  "description": "Transfer ref 55123",
  "remark": "",
  "cheque": null,
  "costCenter": "",
  "settled": [
    { "invoiceId": "61a0…", "number": "INV0061-2026", "date": "2026-12-28", "invoiceAmount": 1800.0, "amount": 1800.0, "leaves": 0.0 }
  ],
  "journal": [
    { "account": "Al Rajhi · 4410", "debit": 1800.0, "credit": 0 },
    { "account": "Al Waha Trading", "debit": 0, "credit": 1800.0 }
  ],
  "party": { "name": "Al Waha Trading", "nameAr": "", "code": "C-1001", "vat": "300012345600003", "phone": "", "address": "" },
  "company": { "nameEn": "…", "nameAr": "…", "vat": "…", "cr": "…", "address": "…" },
  "amountInWords": "One thousand eight hundred riyals",
  "amountInWordsAr": "ألف وثمانمائة ريال",
  "createdBy": "admin",
  "createdAt": "2026-12-30T10:14:00+03:00"
}
```

- **`settled[]`:** the invoices this receipt closed, with what each still owes after it (`leaves`).
- **`journal[]`:** the entries the receipt posted (the web's View Transaction), shown under "Print journal".
- **`party`, `company` and the amounts in words:** what the printed voucher shows.

`404` for an unknown receipt or one from another company.

## 3. New receipt form: `GET Receipts/FormOptions`

For the session branch:

| Field | Meaning |
|---|---|
| `today`, `branch`, `receivedBy` | the form's defaults (ids). `receivedBy` is the signed-in person's employee |
| `baseCurrency` | the company currency |
| `numberPrefix`, `nextNumber` | the next receipt number, a preview only |
| `modes` | `[{ id: cash \| bank \| card \| cheque, accounts: [{ id, name, balance }] }]`: the accounts money can go into for each mode, with the balance shown next to the account |
| `otherParties` | `[{ id, name }]`: the income accounts for "Other" receipts |
| `dropdowns` | the lists to load with `Masters/Dropdowns`: branches, employees, projects, costCenters, currencies |
| `canClose` | the person may set the receipt against invoices (`receipts.allocate`) |

**Customer picker:** the app uses `GET Masters/Customers/Search` (live). When a customer is picked, it reads `GET Customers/{id}/Open` (live) for the open invoices, oldest first.

## 4. Save a receipt: `POST Receipts/Save`

```json
{
  "date": "2027-01-01",
  "branch": "0d6e…",
  "paymentBranch": "0d6e…",
  "receivedBy": "e7a1…",
  "category": "customer",
  "customerId": "c2c2…",
  "otherAccountId": null,
  "currency": "SAR",
  "exchangeRate": 1,
  "amount": 1600.0,
  "mode": "bank",
  "account": "a9b3…",
  "reference": "TRX-55120",
  "cheque": null,
  "project": null,
  "costCenter": null,
  "description": "",
  "remark": "",
  "closeInvoices": true,
  "allocate": [
    { "invoiceId": "44aa…", "amount": 1150.0 },
    { "invoiceId": "47bb…", "amount": 450.0 }
  ]
}
```

- **`category`:** `customer` sends `customerId`. `other` sends `otherAccountId` (from `otherParties`).
- **`cheque`:** only when `mode` is `cheque`: `{ "number": "CHQ 004512", "bank": "ALRAJHI BANK", "dueDate": "2027-01-15" }`.
- **`closeInvoices` and `allocate`:** the web's "Effect on invoice". With `closeInvoices: false`, or no `allocate`, the whole amount goes to the customer's wallet. Anything not allocated also goes to the wallet.
- **Allocation:** the app suggests oldest first, and the person can change each amount. The server checks each amount against the invoice balance.

**The answer:** the saved receipt as in section 2 (`id`, `number`, `version`, `settled`, `onAccount`), so the "Receipt saved" page can show the voucher without another call.

**Errors:**
- `400` with a field error when an amount is above an invoice's balance, or `allocate` adds up to more than `amount`.
- `409` when an invoice changed since the form loaded (another receipt closed it). The app reloads the open invoices.

**Acceptance:**
- A saved receipt appears in the customer statement, in `Customers/{id}/Open` (its unallocated part in the wallet) and in the Receipts list.
- The invoices it closed show the lower balance in `GET Invoices` and `GET Customers/{id}/Invoices`.
- The account balance in `modes[].accounts` goes up by the amount.

---

## 5. Payments list: `GET Payments`

The payments of the person's branches, newest first.

| Query | Meaning |
|---|---|
| `from`, `to` | payment date, both included |
| `branch` | a branch id |
| `category` | `all`, `vendor`, `employee`, `other` (the chips over the list) |
| `vendorId` | one vendor |
| `project` | a project id |
| `search` | payment number, party name, vendor bill number or description |
| `page`, `pageSize` | `pageSize` 20, 50 or 100 |

**The answer:**

```json
{
  "today": "2027-01-01",
  "currency": "SAR",
  "totals": { "count": 9, "paid": 7905.0, "toVendors": 5140.0 },
  "categoryCounts": { "all": 9, "vendor": 4, "employee": 1, "other": 4 },
  "items": [
    {
      "id": "5d2e…",
      "number": "PMT01071",
      "date": "2026-12-30",
      "branch": "0d6e…",
      "paymentBranch": "0d6e…",
      "category": "vendor",
      "partyId": "vi01…",
      "party": "Althaf Nazar",
      "amount": 138.0,
      "currency": "SAR",
      "account": { "id": "a1c4…", "name": "SNB current account", "type": "bank" },
      "billNo": "INV19",
      "billDate": "2026-12-23",
      "project": "",
      "costCenter": "",
      "description": "",
      "settledCount": 1,
      "onAccount": 0.0,
      "version": 1,
      "actions": ["view", "print"]
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 9,
  "hasMore": false
}
```

- **`category`:** `vendor` (a vendor's `partyId`), `employee` (an employee's id) or `other` (an expense account's id).
- **`totals` and `categoryCounts`:** cover every payment the filter matches. `categoryCounts` ignores the `category` filter.

## 6. One payment: `GET Payments/{id}`

The list row (section 5), plus `remark`, `cheque`, `settled[]` (the purchases it closed: `purchaseId`, `number`, `billNo`, `date`, `purchaseAmount`, `amount`, `leaves`), `journal[]`, `party`, `company`, `amountInWords`, `amountInWordsAr`, `createdBy` and `createdAt`. These have the same shapes as section 2.

## 7. New payment form: `GET Payments/FormOptions`

| Field | Meaning |
|---|---|
| `today`, `branch` | the form's defaults (ids) |
| `baseCurrency` | the company currency |
| `numberPrefix`, `nextNumber` | the next payment number, a preview only |
| `accounts` | `[{ id, name, type: cash \| bank, balance }]`: the accounts money can be paid from, with their balances. The app warns when the amount is above the balance |
| `otherParties` | `[{ id, name }]`: the expense accounts for "Other" payments (rent, electricity, fuel) |
| `dropdowns` | the lists to load with `Masters/Dropdowns`: branches, employees, projects, costCenters, currencies |
| `canClose` | the person may set the payment against purchases (`vendor-payments.allocate`) |

## 8. Vendor search: `GET Masters/Vendors/Search`

The same shape as `Masters/Customers/Search`: `search`, `page`, `pageSize`, answering `[{ id, name, nameAr, code, vat, phone, balance, currency }]`. `balance` is what the company owes the vendor, shown in the picker. The purchase invoice requirements ask for this same endpoint. One endpoint serves both.

When a vendor is picked, the app reads `GET Vendors/{id}/Open` (live) for the open purchases.

## 9. Save a payment: `POST Payments/Save`

```json
{
  "date": "2027-01-01",
  "branch": "0d6e…",
  "paymentBranch": "0d6e…",
  "category": "vendor",
  "vendorId": "vi01…",
  "employeeId": null,
  "otherAccountId": null,
  "currency": "SAR",
  "exchangeRate": 1,
  "amount": 2691.0,
  "account": "a1c4…",
  "reference": "",
  "cheque": null,
  "billNo": "INV19",
  "billDate": "2026-12-23",
  "project": null,
  "costCenter": null,
  "description": "",
  "remark": "",
  "allocate": [ { "purchaseId": "9e31…", "amount": 2691.0 } ]
}
```

- **`category`:** `vendor` sends `vendorId`, `employee` sends `employeeId`, and `other` sends `otherAccountId`.
- **`allocate`:** vendor payments only, and optional. Anything not allocated goes to the vendor's wallet.
- **`billNo` and `billDate`:** the vendor's own bill, when the payment is for one.

**The answer:** the saved payment as in section 6.

**Errors:** `400` with a field error when an allocation is above a purchase's balance. `409` when a purchase changed since the form loaded.

**Acceptance:**
- A saved vendor payment appears in the vendor's ledger statement, in `Vendors/{id}/Open` and in the Payments list.
- The account balance in `accounts` goes down by the amount.
- An employee or other payment appears in the Payments list and in the Daily report.

---

## 10. Voucher PDF

- `GET Documents/receipt/{id}/File`
- `GET Documents/payment/{id}/File`

These are the same as the live `GET Documents/sale/{id}/File`: they answer `{ url, fileName, expiresAt }`. The app uses them for Print, Share and PDF on the voucher. Today these three buttons say "Coming soon".

`?part=journal` returns the journal page for "Print journal".

## 11. Export the list

- `GET Receipts/Export`
- `GET Payments/Export`

These work like the live `GET Customers/Export`. They take the list's filters (sections 1 and 5) plus `format`: `pdf`, `pdfLetterhead` or `excel`. They answer `{ url, fileName, expiresAt }`.

---

## Out of scope for this document

- Editing or deleting a receipt or payment. The app shows these after the MVP.
- Receiving money from the sales invoice page. `POST Invoices/Receipt` is live and stays as it is.
- Closing invoices later with money already received. `Customers/CloseInvoices` and `Vendors/CloseInvoices` are live.
- Post-dated cheque clearing. `GET Vendors/{id}/Cheques` is live, and clearing a cheque comes later.

## Questions for the backend team

1. **Modes:** does the web let a person pick the account within a mode, such as two bank accounts? The app is built for this (`modes[].accounts`).
2. **Other parties:** which account groups feed `otherParties`: income accounts for receipts and expense accounts for payments?
3. **Employee payments:** should an employee payment post to an employee advance account, and does it need `allocate`?
4. **Permissions:** which `actions` names guard saving, allocating and printing? The app currently reads `receipts.allocate` and `vendor-payments.allocate` from the Open endpoints.
5. **Dates:** can you give us a target date for each section, so the app can switch each part on as it goes live?
