# Customers

## GET `Customers`

Query: `branch`, `search`, `sort` (`name`, `-balance`, `-sales`, `-date`), `filter` (`all`, `outstanding`, `noPhone`), `page`, `pageSize`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "branch": "HANNA COMPANY",
      "currency": "SAR",
      "totals": { "customers": 23, "sales": 31209513.84, "paid": 1159725.23, "balance": 30049788.61 },
      "items": [
        {
          "id": "c01029",
          "code": "C01029",
          "name": "Al Noor Trading",
          "nameAlt": "مؤسسة النور التجارية",
          "phone": "+966501234567",
          "invoices": 41,
          "sales": 29759513.84,
          "paid": 1059725.23,
          "balance": 28697187.61,
          "closeInvoice": true,
          "onMap": false,
          "version": 4,
          "actions": ["view", "edit", "call", "whatsapp", "statement", "closeInvoices", "delete"]
        }
      ],
      "page": 1, "pageSize": 50, "total": 23, "hasMore": false
    }
  ]
}
```

## GET `Customers/FormOptions`

Dropdowns of the New customer form. Same item shape as `Masters/Dropdowns`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "branches": [{ "id": "HANNA COMPANY", "label": "HANNA COMPANY" }],
      "priceCategories": [{ "id": "default", "label": "Default" }, { "id": "wholesale", "label": "Wholesale" }],
      "taxes": [{ "id": "none", "label": "Not applicable by default" }, { "id": "standard", "label": "Standard rate (15%)" }],
      "currencies": [{ "id": "SAR", "label": "SAR · Saudi riyal" }],
      "countries": [
        {
          "id": "SA", "label": "Saudi Arabia", "dialCode": "+966", "postalLength": 5,
          "states": [{ "code": "01", "label": "Riyadh Region" }]
        }
      ],
      "creditDays": [0, 15, 30, 45, 60, 90],
      "nextCode": "C01060"
    }
  ]
}
```

## POST `Customers/Save`

Create (`id` null) or update (`id` + `version`). Request map:

```json
{
  "id": null,
  "clientId": "2b8f1d3a-91c4-4f0e-8a77-5f3c0b1e2d4f",
  "version": null,
  "lang": "en",
  "isBusiness": true,
  "name": "Al Noor Trading",
  "nameAlt": "مؤسسة النور التجارية",
  "secondLanguage": "ar",
  "mobile": "+966501234567",
  "email": "info@alnoor.sa",
  "branch": "HANNA COMPANY",
  "code": "C01060",
  "category": "Construction",
  "priceCategory": "wholesale",
  "tax": "standard",
  "currency": "SAR",
  "vat": "310245678900003",
  "cr": "2055001122",
  "additionalNo": "8228",
  "opening": 0,
  "creditLimit": 10000,
  "paidInAdvance": false,
  "creditDays": 30,
  "contact": { "name": "Khalid Al Harbi", "phone": "+966551112233", "email": "khalid@alnoor.sa" },
  "address": {
    "building": "7458", "street": "King Fahd Rd", "district": "Al Olaya", "city": "Riyadh",
    "state": "Riyadh Region", "postal": "12214", "country": "SA",
    "lat": 24.7136, "lng": 46.6753,
    "alt": { "building": "٧٤٥٨", "street": "طريق الملك فهد", "district": "العليا", "city": "الرياض", "state": "منطقة الرياض", "postal": "١٢٢١٤", "country": "المملكة العربية السعودية" }
  },
  "sameBilling": true,
  "billing": null,
  "shipTo": "customer",
  "shipping": null,
  "attachments": [{ "fileId": "f_77aa01", "name": "VAT_Certificate.pdf", "description": "VAT certificate" }]
}
```

| Field | Rule |
|---|---|
| `isBusiness` | `true`: `vat` and `cr` required, `vat` 15 digits starting and ending with 3 |
| `secondLanguage` | `ar`, `ms` |
| `shipTo` | `customer`, `billing`, `own` (`own` needs `shipping`) |
| `billing`, `shipping` | Same shape as `address`, or `null` |
| `opening` | Positive = customer owes (Dr) |

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Saved successfully",
  "response": [
    {
      "id": "c01060",
      "code": "C01060",
      "name": "Al Noor Trading",
      "version": 1,
      "createdAt": "2026-11-06T10:12:00+03:00"
    }
  ]
}
```

Errors: `400` (wrong fields in `response`), `409` (same VAT or mobile, or changed on another device).

## GET `Customers/{id}`

Customer page (summary, addresses, invoices to close).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "id": "c01024",
      "code": "C01024",
      "name": "Al Waha Trading",
      "nameAlt": "مؤسسة الواحة التجارية",
      "type": "business",
      "phone": "+966501234567",
      "email": "accounts@alwaha.sa",
      "vat": "310245678900003",
      "crNo": "2051234567",
      "category": "Default",
      "priceCat": "Default",
      "creditLimit": 600,
      "creditPeriod": 10,
      "contactName": "Contact Person Name",
      "addedBy": "admin",
      "version": 12,
      "summary": {
        "orders": 2, "invoices": 4, "returns": 1,
        "invoiceValue": 1048909.80, "returnValue": 1035.00,
        "received": 8590.01, "pending": -1320.00,
        "opening": 100.00, "openingSide": "Dr",
        "balance": 1042984.79, "actual": 1044304.79
      },
      "billed":  { "lines": ["Al Waha Trading", "King Fahd Rd, Al Olaya", "Riyadh 12214"], "linesAlt": ["مؤسسة الواحة", "طريق الملك فهد، العليا", "الرياض ١٢٢١٤"], "vat": "310245678900003" },
      "shipped": { "lines": ["Al Waha Trading", "King Fahd Rd, Al Olaya", "Riyadh 12214"], "linesAlt": [], "vat": "" },
      "close": {
        "wallet": 5128.00,
        "opening": 28.00,
        "receipts": [{ "no": "RECV0012", "date": "2026-07-06", "amount": 2000.00 }],
        "invoices": [{ "id": "29", "no": "INV0029-2026", "date": "2026-03-07", "amount": 535.30, "paid": 44.00, "balance": 491.30 }]
      },
      "actions": ["edit", "call", "whatsapp", "statement", "closeInvoices", "delete"]
    }
  ]
}
```

## POST `Customers/Delete`

```json
{ "id": "c01024", "version": 12 }
```

Errors: `422` when the customer has documents.

## POST `Customers/CloseOpeningBalance`

```json
{ "id": "c01024", "receipt": "RECV0012", "amount": 28.00 }
```

## POST `Customers/CloseInvoices`

Sets receipt or wallet amounts against invoices.

```json
{
  "id": "c01024",
  "receipt": "RECV0012",
  "amounts": { "INV0029-2026": 491.30, "INV0031-2026": 200.00 }
}
```

Response (both close calls): the updated `close` object of `Customers/{id}`.

## Export

`POST Exports` with `kind: customers` ([04_files.md](04_files.md)).
