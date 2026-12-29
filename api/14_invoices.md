# Invoices

## GET `Invoices`

Query: `branch`, `from`, `to`, `search`, `status` (`all`, `unpaid`, `partlyPaid`, `paid`, `overdue`, `needsClearance`), `salesperson`, `page`, `pageSize`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "today": "2026-10-05",
      "branch": "HANNA COMPANY",
      "currency": "SAR",
      "totals": { "count": 10, "grandTotal": 58420.00, "received": 21300.00, "balance": 37120.00 },
      "items": [
        {
          "id": "68",
          "number": "INV0068-2026",
          "date": "2026-10-03",
          "time": "16:12",
          "dueDate": "2026-11-02",
          "createdBy": "admin",
          "branch": "HANNA COMPANY",
          "customerId": "c01055",
          "customerName": "Al Waha Trading",
          "customerCode": "C01055",
          "total": 320.00,
          "vat": 48.00,
          "grandTotal": 368.00,
          "received": 0,
          "balance": 368.00,
          "status": "unpaid",
          "zatca": "pending",
          "lines": [{ "description": "Service charge", "qty": 1, "unit": "S", "rate": 320 }],
          "version": 2,
          "actions": ["view", "receipt", "share", "print", "clone", "zatca", "info"]
        }
      ],
      "page": 1, "pageSize": 50, "total": 10, "hasMore": false
    }
  ]
}
```

`zatca`: `notRequired`, `pending`, `cleared`, `reported`, `rejected`.

## GET `Invoices/FormOptions`

New invoice setup. Query: `branch`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "branch": "HANNA COMPANY",
      "employee": "admin",
      "warehouse": "HANNA COMPANY",
      "numberPrefix": "INV",
      "numberSuffix": "-2026",
      "nextNumber": 68,
      "invoicesToday": 2,
      "defaultVatType": "standard",
      "company": {
        "nameEn": "Ethicfin Al Ghamdi Contracting",
        "nameAr": "مؤسسة بن علي بن سعد ال محي الغامدي للمقاولات",
        "addressEn": "Al-Muzahimiyah, Wasila, 19658",
        "addressAr": "المزاحمية، وسيلة، 19658",
        "vatEn": "1234567456467",
        "crEn": "798796645324"
      },
      "dropdowns": ["branches", "warehouses", "employees", "vatTypes", "currencies", "projects", "categories", "costCenters", "jobs", "saleAccounts", "units", "invoiceTypes", "taxCategories", "exemptReasons", "discountReasons", "chargeReasons", "termsTemplates", "bankAccounts", "payAccounts"],
      "advanceInvoices": [{ "id": "INV0061-2026", "amount": 2000 }],
      "recentCustomers": ["c2", "c1"],
      "lastInvoiceLines": { "c2": [{ "productId": "p2", "qty": 1 }] }
    }
  ]
}
```

`dropdowns` lists what to load with `Masters/Dropdowns`; customers and products come from the picker searches.

## POST `Invoices/Save`

Request map:

```json
{
  "id": null,
  "clientId": "8c0e4b2f-6a1d-4e3b-b9c2-1d7e5f3a9b60",
  "version": null,
  "lang": "en",
  "number": "INV0068-2026",
  "date": "2026-10-03",
  "time": "16:12",
  "branch": "HANNA COMPANY",
  "employee": "admin",
  "warehouse": "HANNA COMPANY",
  "customerId": "c01055",
  "vatType": "standard",
  "currency": "SAR",
  "conversionRate": 1,
  "dueDate": "2026-11-02",
  "dueAuto": true,
  "project": "Riyadh Metro fit-out",
  "category": "Local sales",
  "details": {
    "saleAccount": "sale",
    "costCenter": "",
    "orderNo": "",
    "poNo": "PO-7781",
    "refNo": "",
    "jobNo": "",
    "supplyDate": "2026-10-03",
    "deliveryNoteNo": "",
    "invoiceType": "Complete",
    "contactName": "",
    "subject": "",
    "paymentTerms": "30 days",
    "deliveryTerms": ""
  },
  "lines": [
    {
      "productId": "p4",
      "title": "Steel bracket 40mm",
      "qty": 2,
      "unit": "PCS",
      "rate": 160,
      "discount": { "mode": "percent", "value": 5, "reason": "Promotional discount" },
      "charge": null,
      "taxCategory": "standard",
      "taxPercent": 15,
      "exemptReason": "",
      "remark": ""
    }
  ],
  "discounts": [{ "reason": "Promotional discount", "mode": "amount", "value": 10, "taxCategory": "standard", "exemptReason": "" }],
  "charges": [{ "reason": "Packing", "mode": "amount", "value": 20, "taxCategory": "standard", "exemptReason": "" }],
  "delivery": 0,
  "advanceInvoice": "",
  "updateStock": true,
  "paymentBranch": "HANNA COMPANY",
  "payments": [{ "method": "cash", "amount": 100, "date": "2026-10-03", "reference": "", "account": "Cash in hand" }],
  "termsTemplate": "def 2",
  "terms": "Goods once sold will not be taken back.",
  "bankAccount": "11 -[11111]",
  "remarks": "",
  "attachments": [{ "fileId": "f_9c2e71a0", "name": "PO-7781.pdf", "description": "Customer PO" }]
}
```

| Field | Rule |
|---|---|
| `number` | Suggested by the app; server confirms or gives the next one |
| `mode` | `percent`, `amount` |
| `method` | `cash`, `bank`, `card`, `cheque` |
| Totals | Not sent. Server works out line totals, VAT, rounding and balance |

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Saved successfully",
  "response": [
    {
      "id": "68",
      "number": "INV0068-2026",
      "version": 1,
      "customerName": "Al Waha Trading",
      "total": 368.00,
      "received": 100.00,
      "balance": 268.00,
      "dueDate": "2026-11-02",
      "paidInFull": false,
      "invoicesToday": 3,
      "zatca": "pending",
      "files": {
        "pdf": "Documents/sale/68/File?format=pdf",
        "share": "Documents/sale/68/ShareLink"
      }
    }
  ]
}
```

Errors: `422` (credit limit, stock, closed period), `409` (number used).

## GET `Invoices/{id}`

Same fields as the save request plus server totals, `status`, `zatca`, `received`, `balance`, `payments`, `actions`. Also used for report documents (`ReportDocKind.sale`).

## POST `Invoices/Receipt`

```json
{
  "clientId": "0f3e5d6c-1a2b-4c3d-8e9f-a0b1c2d3e4f5",
  "invoiceId": "68",
  "amount": 268.00,
  "paymentMode": "bank",
  "date": "2026-10-05",
  "receivedBy": "admin",
  "branch": "HANNA COMPANY",
  "description": "Transfer ref 55123",
  "remark": ""
}
```

Response: the invoice list item with new `received`, `balance`, `status`, plus `"receipt": { "id": "r_301", "number": "RECV0031", "files": { "pdf": "Documents/receipt/r_301/File?format=pdf" } }`.

Errors: `422` when `amount` is more than the balance.

## POST `Invoices/Clone`

```json
{ "invoiceId": "68" }
```

Response: a New invoice draft (save request map) with a new number, today's date and no payments.

## POST `Invoices/ZatcaClear` (Step 2)

```json
{ "invoiceId": "68" }
```

Response: the invoice list item with `zatca` `cleared` / `reported` / `rejected`, plus `"zatcaMessages": [{ "type": "warning", "code": "BR-KSA-EN16931-11", "message": "..." }]`. Needs internet; never queued offline.

## Other sale documents

| Endpoint | Note |
|---|---|
| `GET SalesReturns/{id}` | Same shape as `Invoices/{id}` |
| `GET CreditNotes/{id}` | Same shape as `Invoices/{id}` |
| `GET Documents/sale/{id}/File` | PDF for view, print, download ([04_files.md](04_files.md)) |
| `POST Documents/sale/{id}/ShareLink` | Share after save or from actions |
| `POST Exports` `kind: invoices` | List export |
