# Reports: what the mobile app needs from the API

**Date:** 1 January 2027
**For:** the EthicFin backend team
**From:** the EthicFin Pro mobile app team

## What this document is

The app's Reports tab has six reports, each built and running on sample data kept on the phone:

| Report | What it shows |
|---|---|
| Date Range Summary | sales, purchases, money in and out and every other document type for a period, with the same period before it for comparison, plus bank, cash, expense and income ledgers |
| Sales report | every sales document in a period with filters, totals, VAT and charts |
| Purchase report | the same for purchases |
| Daily report | day by day: each document, the money moved and the account balances |
| Customer report | every customer with sales, received, balance and credit limit |
| Vendor report | every vendor with purchases, paid, outstanding and their ledger |

Each report opens the documents it lists (an invoice, a return, a credit note, a purchase) and can be exported.

**None of the reports is on the API.**

**All of these are required work for the MVP.**

`18_reports.md` is an older draft of the same calls from the sample stage. It uses names instead of ids, has no paging, and sends whole years of documents at once. Where it and this document differ, this document is the one to build.

## Status on staging (1 January 2027)

No `Reports/*` endpoint is in `openapi.yaml`.

These are live, and the reports will use them instead of asking for the same data again:

| Endpoint | Used by |
|---|---|
| `GET Invoices/{id}`, `GET Documents/sale/{id}/File` | opening and printing a sales invoice from a report |
| `GET Customers/{id}`, `GET Customers/{id}/Open`, `POST Customers/CloseInvoices`, `POST Customers/CloseOpeningBalance` | the Customer report's customer page and "Close invoices" |
| `GET Statements`, `GET Statements/File` | the Vendor report's ledger and statement |
| `GET Masters/Dropdowns` | branches, salespeople (employees), projects, categories for the filters |

## Rules that apply to every endpoint

- **Envelope and headers:** `{ statusCode, statusMessage, response: [ ... ] }`, `Authorization: Bearer <token>`, `Accept-Language`.
- **Ids:** every document, party, branch, project and employee is a UUID. Filters are sent as ids, never names.
- **Period:** `from` and `to` (`YYYY-MM-DD`, both included), in the company's time zone.
- **Branch:** the `branch` query parameter (a branch id). Empty means all the person's branches.
- **The server filters:** the app sends the period and filters and shows what comes back. It no longer downloads everything and filters on the phone.
- **Totals:** every total covers everything the filter matches, not only the current page.
- **Paging:** document and party lists take `page` and `pageSize` (20, 50 or 100), and answer with `page`, `pageSize`, `total` and `hasMore`.
- **Money:** a number, with the report's `currency` (the company currency).
- **Permissions:** `403` when the person may not see a report. `Reports/Options` tells the app which to show.
- **Files:** a file endpoint returns `{ url, fileName, expiresAt }`, a short-lived `Files/Temp` link.

## Summary

| # | Feature | Where in the app | Endpoint |
|---|---|---|---|
| 1 | Reports menu | Reports tab | `GET Reports/Options` |
| 2 | Date Range Summary | Reports › Date Range Summary | `GET Reports/DateRange` |
| 3 | Sales report | Reports › Sales | `GET Reports/Sales` |
| 4 | Purchase report | Reports › Purchase | `GET Reports/Purchase` |
| 5 | Daily report | Reports › Daily | `GET Reports/Daily` |
| 6 | Customer report | Reports › Customers | `GET Reports/Customers` |
| 7 | Vendor report | Reports › Vendors | `GET Reports/Vendors` |
| 8 | Documents a report opens | a row › the document page | `GET SalesReturns/{id}`, `GET CreditNotes/{id}`, `GET PurchaseReturns/{id}` |
| 9 | Document PDF | the document page › Print, Share | `GET Documents/{kind}/{id}/File` |
| 10 | Export a report | each report › Export | `GET Reports/Export` |

Suggested order: 1, 2, 3, 5, 6, 4, 7, 8, 9, 10.

`Purchases/{id}` and `Documents/purchase/{id}/File` are asked for in `purchase_invoice_requirements.md`.

---

## 1. Reports menu: `GET Reports/Options`

```json
{
  "today": "2027-01-01",
  "lastDayWithFigures": "2026-12-31",
  "currency": "SAR",
  "fyStartMonth": 1,
  "vatRate": 15,
  "branch": "0d6e…",
  "company": { "nameEn": "HANNA COMPANY", "nameAr": "…", "vat": "…", "cr": "…" },
  "reports": [
    { "id": "dateRange", "enabled": true },
    { "id": "sales", "enabled": true },
    { "id": "purchase", "enabled": true },
    { "id": "daily", "enabled": true },
    { "id": "customers", "enabled": true },
    { "id": "vendors", "enabled": false }
  ]
}
```

- **`enabled`:** whether the signed-in person may open that report. The app hides the others.
- **`fyStartMonth`:** sets the "This financial year" period.
- **`lastDayWithFigures`:** the day a report opens on when today has nothing yet.
- **Branch, employee, project and category lists:** these come from `Masters/Dropdowns`.

## 2. Date Range Summary: `GET Reports/DateRange`

Query: `from`, `to`, `branch`, `compare` (`previous`, the same number of days just before, or `lastYear`, the same dates a year earlier).

```json
{
  "from": "2026-12-01",
  "to": "2026-12-31",
  "branch": "0d6e…",
  "currency": "SAR",
  "documents": {
    "sale":           { "amount": 48536.73, "count": 2 },
    "purchase":       { "amount": 1794.0,   "count": 3 },
    "payIn":          { "amount": 48168.73, "count": 1 },
    "payOut":         { "amount": 5605.0,   "count": 5 },
    "salesReturn":    { "amount": 265.0,    "count": 1 },
    "salesOrder":     { "amount": 2300.0,   "count": 1 },
    "quotation":      { "amount": 44.86,    "count": 2 },
    "purchaseOrder":  { "amount": 0,        "count": 0 },
    "purchaseReturn": { "amount": 0,        "count": 1 },
    "creditNote":     { "amount": 1299.5,   "count": 2 }
  },
  "shop": { "transfers": 0 },
  "ledgers": {
    "payment": [ { "id": "a9b3…", "name": "ALRAJHI BANK", "type": "bank", "opening": 202824.24, "in": 0, "out": 0, "closing": 202824.24 } ],
    "expense": [ { "id": "e1f2…", "name": "Car Fuel", "opening": 0, "in": 200, "out": 0, "closing": 200 } ],
    "income":  [ { "id": "i4d5…", "name": "Delivery Charge", "opening": 0, "in": 0, "out": 150, "closing": -150 } ]
  },
  "compare": {
    "from": "2026-11-01",
    "to": "2026-11-30",
    "documents": { "sale": { "amount": 31200.0, "count": 4 } }
  }
}
```

- **`documents`:** every document type with its total and count for the period. A type with nothing is sent with zeros, not left out.
- **`ledgers.payment`:** every bank and cash account. `opening` is the balance the day before `from`, and `closing` is the balance at the end of `to`.
- **`compare`:** the same `documents` block for the comparison period, used by the arrows (up or down against before).
- **Tapping a figure:** the app opens the matching list: `GET Invoices`, `GET Receipts`, `GET Payments` or `GET Purchases` with the same period.

**Acceptance:** the figures match the web's Date Range Summary for the same period and branch.

## 3. Sales report: `GET Reports/Sales`

| Query | Meaning |
|---|---|
| `from`, `to`, `branch` | period and branch |
| `type` | `all`, `sale`, `salesReturn`, `creditNote` |
| `status` | `all`, `unpaid`, `paid`, `overdue` |
| `customerId`, `salesperson`, `project`, `category` | ids |
| `search` | document number, customer name, PO or job number |
| `page`, `pageSize` | paging of `documents` |

```json
{
  "currency": "SAR",
  "vatRate": 15,
  "totals": { "sales": 182450.0, "returns": 1300.0, "net": 181150.0, "tax": 23810.4, "expectedTax": 23990.1, "received": 96000.0, "pending": 85150.0, "count": 22 },
  "charts": {
    "buckets": "day",
    "bars": [ { "date": "2026-12-01", "sales": 48168.73, "back": 0, "net": 48168.73 } ],
    "split": { "sales": 182450.0, "back": 1300.0 },
    "paid": { "paid": 96000.0, "total": 181150.0 }
  },
  "documents": [
    {
      "id": "78aa…",
      "type": "sale",
      "number": "INV0078-2026",
      "date": "2026-12-01",
      "time": "08:28",
      "dueDate": "2026-12-11",
      "branch": "0d6e…",
      "customerId": "c2c2…",
      "customer": "101 meter away from home east",
      "vatNo": "",
      "salesperson": "admin",
      "project": "",
      "categories": ["Construction material", "Services"],
      "jobNo": "",
      "poNo": "1",
      "invoiceType": "standard",
      "received": 0,
      "balance": 48168.73,
      "status": "unpaid",
      "delivered": false,
      "zatca": "cleared",
      "taxable": 48168.73,
      "tax": 0.0,
      "expectedTax": 7225.31,
      "total": 48168.73
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 22,
  "hasMore": true
}
```

- **`totals`:** cover every document the filter matches. `returns` counts sales returns and credit notes.
- **`expectedTax`:** the VAT the taxable amount should carry at its rate. The app's VAT card warns when `tax` is lower, such as a zero-rated line on a standard invoice.
- **`charts.buckets`:** `day` for up to 31 days, otherwise `month`. `bars` has one entry per bucket, including empty ones.
- **Lines:** the report does not need `lines`. Opening a document reads `GET Invoices/{id}` (section 8).

**Acceptance:** `totals` and the document count match the web's Sales Report for the same filters.

## 4. Purchase report: `GET Reports/Purchase`

Query: `from`, `to`, `branch`, `type` (`all`, `purchase`, `purchaseReturn`), `vendorId`, `project`, `origin` (`local`, `import`, `export`), `search`, `page`, `pageSize`.

```json
{
  "currency": "SAR",
  "totals": { "purchases": 48210.0, "returns": 0, "net": 48210.0, "tax": 6288.26, "paid": 21040.0, "balance": 27170.0, "count": 39 },
  "charts": {
    "buckets": "day",
    "bars": [ { "date": "2026-12-03", "purchases": 1656.0, "back": 0, "net": 1656.0 } ],
    "split": { "purchases": 48210.0, "back": 0 },
    "paid": { "paid": 21040.0, "total": 48210.0 }
  },
  "documents": [
    { "id": "1056…", "type": "purchase", "number": "PR01056", "billNo": "6666", "date": "2026-12-03", "branch": "0d6e…", "vendorId": "vi01…", "vendor": "Althaf Nazar", "project": "hilite mall", "origin": "local", "taxable": 1440.0, "tax": 216.0, "total": 1656.0, "paid": 0, "balance": 1656.0 }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 39,
  "hasMore": true
}
```

**Acceptance:** `totals` match the web's Purchase Report for the same filters.

## 5. Daily report: `GET Reports/Daily`

Query: `branch`, and `from` and `to` (the app asks for up to 31 days at a time).

```json
{
  "currency": "SAR",
  "firstDay": "2025-09-21",
  "accounts": [
    { "id": "a9b3…", "group": "asset", "kind": "bank", "name": "ALRAJHI BANK", "opening": 202824.24, "closing": 202824.24 },
    { "id": "e1f2…", "group": "expense", "kind": null, "name": "Car Fuel", "opening": 0, "closing": 200.0 }
  ],
  "days": [
    {
      "date": "2026-12-01",
      "docs": [
        { "type": "sale", "id": "78aa…", "number": "INV0078-2026", "party": "101 meter away from home east", "amount": 48168.73, "account": null },
        { "type": "payIn", "id": "8f1c…", "number": "RCT0038", "party": "101 meter away from home east", "amount": 48168.73, "account": "Cash" },
        { "type": "payOut", "id": "5d2e…", "number": "PAY0100", "party": "AL RADDADI edite", "amount": 2576.0, "account": "ALRAJHI BANK" }
      ],
      "moves": [ { "account": "Accounts Payable", "debit": 48368.73, "credit": 2576.0 } ],
      "totals": { "in": 48168.73, "out": 2576.0, "sales": 48168.73, "purchases": 0, "expenses": 0, "income": 0 }
    }
  ]
}
```

- **`firstDay`:** the first day the company has any figures. The app does not let the person go back further.
- **`accounts`:** every bank, cash, expense and income account, with the balance at the start of `from` (`opening`) and the end of `to` (`closing`).
- **`days`:** only days with something on them, newest first.
- **`docs[].type`:** `sale`, `purchase`, `payIn`, `payOut`, `expense`, `income`, `salesReturn`, `purchaseReturn`, `creditNote`, `journal`. Tapping a document opens it by `type` and `id`.
- **`moves`:** the journal totals of the day, per account.

**Acceptance:** each day's `in` and `out` match the web's Daily Report, and the closing balances match the ledger.

## 6. Customer report: `GET Reports/Customers`

Query: `branch`, `from`, `to` (for `sales` and `payment`, empty means all time), `category`, `addedBy`, `filter` (`all`, `outstanding`, `overLimit`, `advance`), `search`, `sort` (`balance`, `sales`, `name`), `page`, `pageSize`.

```json
{
  "currency": "SAR",
  "totals": { "count": 312, "sales": 31209513.84, "payment": 1159725.23, "balance": 30049788.61, "overLimit": 14, "advance": 9 },
  "customers": [
    {
      "id": "c2c2…",
      "code": "C01024",
      "name": "Al Waha Trading",
      "phone": "",
      "type": "business",
      "category": "Default",
      "addedBy": "admin",
      "opening": 100.0,
      "creditLimit": 600,
      "invoices": 4,
      "sales": 1048909.8,
      "payment": 8590.01,
      "balance": 1042984.79,
      "pending": -1320.0,
      "actual": 1044304.79,
      "canClose": true
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 312,
  "hasMore": true
}
```

- **`balance`:** what the customer owes now.
- **`pending`:** receipts not yet set against invoices (a minus number is money held for them).
- **`actual`:** `balance` minus `pending`.
- **`filter`:** `overLimit` keeps customers whose balance is above `creditLimit`, and `advance` keeps those with money on account.
- **Opening a customer:** the app uses the live `GET Customers/{id}`, `GET Customers/{id}/Open` and `POST Customers/CloseInvoices`. The report adds nothing to the customer page.

If `GET Customers` can take `from`, `to` and `filter` and return these figures and `totals`, the app can use it instead of a new endpoint. Tell us which you prefer.

**Acceptance:** `totals` match the web's Customer Report for the same filters.

## 7. Vendor report: `GET Reports/Vendors`

Query: `branch`, `from`, `to`, `group`, `filter` (`all`, `outstanding`, `overLimit`), `search`, `page`, `pageSize`.

```json
{
  "currency": "SAR",
  "totals": { "count": 48, "purchase": 512040.0, "payment": 380200.0, "outstanding": 131840.0 },
  "vendors": [
    { "id": "vi01…", "code": "V-1019", "name": "Nandha vendor", "group": "Liability", "subGroup": "Current Liabilities", "opening": 0, "purchase": 100.0, "invoices": 1, "payment": 0, "outstanding": 100.0, "creditLimit": 600 }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 48,
  "hasMore": true
}
```

- **Ledger:** the old draft put each vendor's ledger `entries` inside the report. The app now reads them from the live `GET Statements` when a vendor is opened, so `entries` is not needed here.

**Acceptance:** `totals` match the web's Vendor Report for the same filters.

## 8. Documents a report opens

A report row opens the document page. These are still needed:

- `GET SalesReturns/{id}`
- `GET CreditNotes/{id}`
- `GET PurchaseReturns/{id}`

Use the same shape as the live `GET Invoices/{id}`: party, lines, totals, `paid`, `balance`, `amountInWords` / `amountInWordsAr`, `zatca` (status and QR) and `actions`. Add `sourceId` and `sourceNumber` for the invoice or purchase the return came from.

## 9. Document PDF: `GET Documents/{kind}/{id}/File`

The live `Documents/sale/{id}/File` works. The app needs the same for `salesReturn`, `creditNote`, `purchase`, `purchaseReturn`, `receipt` and `payment`.

`?template=letterhead` asks for the letterhead version, which is the report's "PDF (letterhead)".

## 10. Export a report: `GET Reports/Export`

Query: `report` (`dateRange`, `sales`, `purchase`, `daily`, `customers`, `vendors`), `format`, and the same filters as the report.

| `format` | Meaning | Reports |
|---|---|---|
| `pdf` | the report as a PDF | all |
| `pdfLetterhead` | the PDF on the company letterhead | sales, purchase |
| `excel` | the report's rows as a spreadsheet | all |
| `pdfOutstanding`, `excelOutstanding` | only the unpaid documents | sales |
| `customerList` | one row per customer with their totals | sales |

This works like the live `GET Customers/Export`, and answers `{ url, fileName, expiresAt }`. `503` means the server cannot make a PDF right now.

---

## Out of scope for this document

- Sales Analysis, Sales Representative, Products, Services and the three profit reports. The Reports menu lists them under Sales, and they come after the MVP.
- The Comparison report beyond `compare` on the Date Range Summary.
- Charts on the Dashboard. These are in `12_dashboard.md` and `05_charts.md`.

## Questions for the backend team

1. **Customer report:** should the app use a new `Reports/Customers`, or can `GET Customers` take the period and `filter` (section 6)?
2. **Daily report:** can you return more than 31 days at once, or should the app page by month?
3. **Comparison:** does the web's Date Range Summary compare with the previous period, with last year, or with both?
4. **Permissions:** which permission names guard each report?
5. **Dates:** can you give us a target date for each report, so the app can switch each on as it goes live?
