# App config, dropdowns, menus, bottom sheets

Labels in this file come back in the request language. The app caches them per language; switching language reloads them.

## GET `App/Config`

Called at start (before sign in). `timeZones` fills the Settings time zone picker; `label` comes in the request language.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "minVersion": "1.0.0",
      "latestVersion": "1.2.0",
      "storeUrl": "https://play.google.com/store/apps/details?id=com.ethicfin.pro",
      "maintenance": false,
      "defaultTimeZone": "Asia/Riyadh",
      "serverTime": "2026-11-06T14:05:00+03:00",
      "timeZones": [
        { "id": "Asia/Riyadh", "country": "SA", "label": "Saudi Arabia (GMT+3)", "offset": "+03:00" },
        { "id": "Asia/Dubai", "country": "AE", "label": "United Arab Emirates (GMT+4)", "offset": "+04:00" },
        { "id": "Asia/Muscat", "country": "OM", "label": "Oman (GMT+4)", "offset": "+04:00" },
        { "id": "Asia/Qatar", "country": "QA", "label": "Qatar (GMT+3)", "offset": "+03:00" },
        { "id": "Asia/Bahrain", "country": "BH", "label": "Bahrain (GMT+3)", "offset": "+03:00" },
        { "id": "Asia/Kolkata", "country": "IN", "label": "India (GMT+5:30)", "offset": "+05:30" },
        { "id": "Asia/Kuala_Lumpur", "country": "MY", "label": "Malaysia (GMT+8)", "offset": "+08:00" }
      ],
      "languages": [
        { "code": "en", "name": "English", "dir": "ltr" },
        { "code": "ar", "name": "العربية", "dir": "rtl" },
        { "code": "ur", "name": "اردو", "dir": "rtl" },
        { "code": "hi", "name": "हिन्दी", "dir": "ltr" },
        { "code": "ms", "name": "Bahasa Melayu", "dir": "ltr" }
      ],
      "privacyPolicyUrl": "https://ethicfin.com/privacy",
      "features": { "zatca": false, "fingerprint": false }
    }
  ]
}
```

---

## GET `Masters/Dropdowns`

One call for any set of dropdowns. Query: `types` (comma list), `branch` (optional).

`GET Masters/Dropdowns?types=branches,warehouses,paymentModes,units,taxCategories`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "branches": [
        { "id": "HANNA COMPANY", "label": "HANNA COMPANY" },
        { "id": "Riyadh Main", "label": "Riyadh Main" }
      ],
      "warehouses": [
        { "id": "HANNA COMPANY", "label": "HANNA COMPANY" }
      ],
      "paymentModes": [
        { "id": "cash", "label": "نقدًا" },
        { "id": "bank", "label": "تحويل بنكي" },
        { "id": "card", "label": "بطاقة" },
        { "id": "cheque", "label": "شيك" }
      ],
      "units": [
        { "id": "CTN", "label": "CTN" },
        { "id": "BOX", "label": "BOX" }
      ],
      "taxCategories": [
        { "id": "standard", "label": "النسبة الأساسية (15%)", "rate": 15, "exempt": false },
        { "id": "zero", "label": "نسبة صفرية", "rate": 0, "exempt": false },
        { "id": "exempt", "label": "معفى", "rate": 0, "exempt": true }
      ]
    }
  ]
}
```

Item shape: `{ "id", "label", ...extra }`. `id` is saved; `label` is shown.

| `types` | Used in | Extra fields |
|---|---|---|
| `branches` | All forms, filters, reports | — |
| `warehouses` | Invoice, purchase | — |
| `employees` / `salespeople` | Invoice, purchase, filters | — |
| `paymentModes` | Receipt, invoice payment | — |
| `payAccounts` | Purchase payment, invoice payment | `type` (`cash`, `bank`) |
| `discountAccounts`, `dutyAccounts` | Purchase pay / duty sheets | — |
| `saleAccounts`, `purchaseAccounts` | Invoice, purchase | — |
| `costCenters`, `jobs`, `projects`, `categories` | Invoice, purchase, reports | — |
| `units` | Lines | — |
| `currencies` | Customer, invoice, purchase | `rate`, `updatedOn` |
| `vatTypes` | Invoice | `rate`, `applies` |
| `taxCategories` | Lines | `rate`, `exempt` |
| `exemptReasons` | Lines (ZATCA VATEX codes) | `code` |
| `discountReasons`, `chargeReasons` | Invoice, purchase | — |
| `costCategories` | Purchase costs | — |
| `priceCategories` | Customer | — |
| `customerTaxes` | Customer | — |
| `invoiceTypes` | Invoice | — |
| `termsTemplates` | Invoice | `text` |
| `bankAccounts` | Invoice | `bankName`, `accountName`, `accountNumber`, `iban`, `swift` |
| `templates` | Print / download | — |
| `countries` | Customer, vendor | `dialCode`, `postalLength`, `states[]` |
| `addedBy` | Customer, vendor filters | — |

## GET `Masters/Customers/Search`

Customer picker. Query: `search`, `page`, `pageSize`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "items": [
        {
          "id": "c1",
          "code": "C01024",
          "name": "Al Waha Trading",
          "nameAlt": "مؤسسة الواحة التجارية",
          "phone": "+966501234567",
          "vat": "310245678900003",
          "creditLimit": 10000,
          "creditDays": 30,
          "priceCategory": "Default",
          "balance": 48713.41,
          "active": true
        }
      ],
      "page": 1, "pageSize": 30, "total": 21, "hasMore": false
    }
  ]
}
```

## GET `Masters/Products/Search`

Product picker (invoice and purchase). Query: `search` (name, code or barcode), `customerId` or `vendorId` (for last prices), `warehouse`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "items": [
        {
          "id": "p1",
          "name": "PRO02",
          "code": "PI01004",
          "barcode": "6281000100042",
          "service": false,
          "unit": "CTN",
          "units": ["CTN", "PCS"],
          "price": 900,
          "purchasePrice": 23,
          "available": -52,
          "lastPrice": 880,
          "lastDate": "2026-08-05",
          "taxCategory": "standard"
        }
      ],
      "page": 1, "pageSize": 30, "total": 9, "hasMore": false
    }
  ]
}
```

## GET `Masters/Places`

Address search for customer and vendor forms. Query: `search`, `country`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "items": [
        {
          "title": "King Fahd Rd, Al Olaya",
          "building": "7458",
          "street": "King Fahd Rd",
          "district": "Al Olaya",
          "city": "Riyadh",
          "state": "Riyadh Region",
          "postal": "12214",
          "country": "SA",
          "lat": 24.7136,
          "lng": 46.6753
        }
      ]
    }
  ]
}
```

## POST `Masters/Translate`

English text into the second language (customer and vendor "Copy from English").

```json
{ "text": "King Fahd Rd, Al Olaya", "to": "ar" }
```

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    { "text": "طريق الملك فهد، العليا", "converted": true, "source": "dictionary" }
  ]
}
```

`to`: `ar`, `ms`. `converted: false` when nothing matched.

## GET `Masters/ArabicCandidates`

Arabic spellings for the in-app Arabic keyboard. Query: `text`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    { "candidates": ["الراجحي", "الراجحى"] }
  ]
}
```

---

## GET `Menus`

All menus sheet and search.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "menus": [
        {
          "id": "sales",
          "icon": "receipt",
          "hue": "teal",
          "name": "المبيعات",
          "description": "العملاء والفواتير والمرتجعات.",
          "screens": [
            { "id": "sales.customers", "icon": "users", "route": "customers", "name": "العملاء", "description": "قائمة العملاء", "enabled": true },
            { "id": "sales.invoices", "icon": "receipt", "route": "invoices", "name": "الفواتير", "description": "فواتير المبيعات", "enabled": true },
            { "id": "sales.salesReturn", "icon": "undo", "route": null, "name": "مرتجع المبيعات", "description": "قريبًا", "enabled": false }
          ]
        }
      ],
      "intents": [
        { "id": "billCustomer", "screen": "sales.invoices", "icon": "receipt", "label": "فوترة عميل" }
      ],
      "quickActions": ["newCustomer", "newInvoice", "newQuotation", "newReceipt", "newPurchase"]
    }
  ]
}
```

`route` null or `enabled: false`: shown as "Coming soon". Menus the user has no permission for are not sent.

## GET `Menus/Shortcuts`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    { "pinned": ["sales.customers", "masters.products", "logistics.waybill"] }
  ]
}
```

## POST `Menus/Shortcuts`

```json
{ "pinned": ["sales.customers", "sales.invoices", "reports.sales"] }
```

Response: `[]`.

---

## Bottom-sheet actions

Each list item and document returns `actions`: the sheet options this user may use on this record now. The app shows only these, in this order.

```json
"actions": ["view", "receipt", "share", "print", "clone", "zatca", "info"]
```

| Sheet | Action ids | Endpoint |
|---|---|---|
| Invoice actions | `view`, `receipt`, `share`, `print`, `download`, `clone`, `zatca`, `info` | `Invoices/{id}`, `Invoices/Receipt`, `Documents/sale/{id}/File`, `.../ShareLink`, `Invoices/Clone`, `Invoices/ZatcaClear` |
| Invoice download | `pdf`, `letterhead` | `Documents/sale/{id}/File` |
| Invoice list (top) | `filter`, `export`, `import` | `Exports`, `Files/ImportTemplates` |
| Purchase actions | `view`, `edit`, `pay`, `discount`, `settle`, `customs`, `delete`, `share`, `print` | `Purchases/*`, `Documents/purchase/{id}/*` |
| Customer actions | `view`, `edit`, `call`, `whatsapp`, `statement`, `closeInvoices`, `delete` | `Customers/*`, `Statements` |
| Customer list (top) | `sort`, `filter`, `export` | `Exports` |
| Vendor actions | `view`, `quickEdit`, `edit`, `statement`, `closeInvoices`, `delete` | `Vendors/*`, `Statements` |
| Report document | `share`, `print`, `download`, `convertSalesReturn`, `convertCreditNote`, `convertDeliveryNote`, `newDeliveryNote`, `deliveryNotes` | `Documents/{type}/{id}/*` |
| Report (top) | `branch`, `period`, `filter`, `export` | `Reports/*`, `Exports` |
| Home quick add (+) | `quickActions` from `Menus` | Feature save APIs |
