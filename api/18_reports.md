# Reports

Common query for every report: `branch` (empty = all), `from`, `to` (dates in the chosen time zone, both included).

## GET `Reports/Options`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "company": "HANNA COMPANY",
      "currency": "SAR",
      "asOf": "2026-10-06",
      "fyStartMonth": 1,
      "branch": "HANNA COMPANY",
      "branches": ["HANNA COMPANY", "branch A"],
      "reports": [
        { "id": "dateRange", "name": "Date Range Summary", "enabled": true },
        { "id": "sales", "name": "Sales Report", "enabled": true },
        { "id": "purchase", "name": "Purchase Report", "enabled": true },
        { "id": "daily", "name": "Daily Report", "enabled": true },
        { "id": "customers", "name": "Customer Report", "enabled": true },
        { "id": "vendors", "name": "Vendor Report", "enabled": true }
      ]
    }
  ]
}
```

## GET `Reports/DateRange`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "from": "2026-10-01",
      "to": "2026-10-06",
      "branch": "HANNA COMPANY",
      "currency": "SAR",
      "documents": {
        "sale":           { "amount": 48536.73, "count": 2 },
        "purchase":       { "amount": 1794.00,  "count": 3 },
        "payIn":          { "amount": 48168.73, "count": 1 },
        "payOut":         { "amount": 5605.00,  "count": 5 },
        "salesReturn":    { "amount": 265.00,   "count": 1 },
        "salesOrder":     { "amount": 2300.00,  "count": 1 },
        "quotation":      { "amount": 44.86,    "count": 2 },
        "purchaseOrder":  { "amount": 0,        "count": 0 },
        "purchaseReturn": { "amount": 0,        "count": 1 },
        "creditNote":     { "amount": 1299.50,  "count": 2 }
      },
      "shop": { "transfers": 0 },
      "ledgers": {
        "payment": [{ "name": "ALRAJHI BANK", "type": "bank", "opening": 202824.24, "in": 0, "out": 0, "closing": 202824.24 }],
        "expense": [{ "name": "Car Fuel", "opening": 0, "in": 200, "out": 0, "closing": 200 }],
        "income":  [{ "name": "Delivery Charge", "opening": 0, "in": 0, "out": 150, "closing": -150 }]
      },
      "previous": { "from": "2026-09-25", "to": "2026-09-30", "documents": { "sale": { "amount": 31200.00, "count": 4 } } }
    }
  ]
}
```

`previous`: the same span just before, for the comparison arrows.

## GET `Reports/Sales`

Extra query: `salesperson`, `project`, `category`, `customer`, `status` (`all`, `unpaid`, `paid`, `overdue`), `type` (`sale`, `salesReturn`, `creditNote`).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "vatRate": 15,
      "seller": { "name": "Ethicfin Al Ghamdi Contracting", "nameAr": "مؤسسة ...", "vatNo": "1234567456467", "crNo": "798796645324" },
      "totals": { "sales": 182450.00, "returns": 1300.00, "net": 181150.00, "tax": 23810.40, "received": 96000.00, "pending": 85150.00, "count": 22 },
      "documents": [
        {
          "id": "78",
          "type": "sale",
          "number": "INV0078-2026",
          "date": "2026-10-01",
          "time": "08:28",
          "dueDate": "2026-10-11",
          "branch": "HANNA COMPANY",
          "customer": "101 meter away from home east",
          "salesperson": "admin",
          "project": "",
          "invoiceType": "Complete",
          "received": 0,
          "delivered": false,
          "zatca": "cleared",
          "taxable": 48168.73,
          "tax": 0.0,
          "total": 48168.73
        }
      ],
      "charts": {
        "buckets": "day",
        "bars": [{ "date": "2026-10-01", "sales": 48168.73, "back": 0, "net": 48168.73 }],
        "split": { "sales": 182450.00, "back": 1300.00 },
        "paid": { "paid": 96000.00, "total": 181150.00 }
      }
    }
  ]
}
```

`charts.buckets`: `day` up to 31 days, else `month`.

## GET `Reports/Purchase`

Extra query: `vendor`, `project`, `type` (`purchase`, `purchaseReturn`).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "totals": { "purchases": 48210.00, "returns": 0, "net": 48210.00, "tax": 6288.26, "paid": 21040.00, "count": 39 },
      "documents": [
        { "id": "1056", "type": "purchase", "number": "PR01056", "invoiceNo": "6666", "date": "2026-10-03", "branch": "HANNA COMPANY", "vendor": "Althaf Nazar", "project": "hilite mall", "salesperson": "admin", "origin": "local", "taxable": 1440.00, "tax": 216.00, "total": 1656.00, "paid": 0 }
      ],
      "charts": {
        "buckets": "day",
        "bars": [{ "date": "2026-10-03", "purchases": 1656.00, "back": 0, "net": 1656.00 }],
        "split": { "purchases": 48210.00, "back": 0 },
        "paid": { "paid": 21040.00, "total": 48210.00 }
      }
    }
  ]
}
```

`origin`: `local`, `import`, `export`.

## GET `Reports/Daily`

Query: `branch`, `date` (one day) or `from` / `to`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "asOf": "2026-10-10",
      "firstDay": "2026-09-21",
      "accounts": [
        { "group": "asset", "name": "ALRAJHI BANK", "balance": 202824.24, "kind": "bank" },
        { "group": "expense", "name": "Car Fuel", "balance": 200.00, "kind": null }
      ],
      "days": [
        {
          "date": "2026-09-22",
          "docs": [
            { "type": "sale", "number": "INV0065-2026", "party": "Gulf Star Contracting", "amount": 3680.00, "account": null, "document": { "type": "sale", "id": "65" } },
            { "type": "payIn", "number": "RCT0035", "party": "Gulf Star Contracting", "amount": 1500.00, "account": "Riyad Bank", "document": { "type": "receipt", "id": "r_35" } }
          ],
          "moves": [{ "account": "Accounts Payable", "debit": 0, "credit": 1656.00 }],
          "totals": { "in": 1500.00, "out": 0, "sales": 3680.00, "purchases": 0, "expenses": 0 }
        }
      ]
    }
  ]
}
```

`type`: `sale`, `purchase`, `payIn`, `payOut`, `expense`, `income`, `salesReturn`, `purchaseReturn`, `creditNote`, `journal`.

## GET `Reports/Customers`

Extra query: `category`, `addedBy`, `filter` (`all`, `outstanding`, `overLimit`, `advance`).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "totals": { "sales": 31209513.84, "payment": 1159725.23, "balance": 30049788.61 },
      "customers": [
        { "id": "c01024", "code": "C01024", "name": "Al Waha Trading", "phone": "", "type": "business", "category": "Default", "addedBy": "admin", "opening": 100.00, "creditLimit": 600, "invoices": 4, "sales": 1048909.80, "payment": 8590.01, "balance": 1042984.79, "pending": -1320.00, "actual": 1044304.79, "close": true }
      ]
    }
  ]
}
```

`GET Reports/Customers/{id}`: same as `Customers/{id}`.

## GET `Reports/Vendors`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "vendors": [
        {
          "id": "v1", "no": 1, "name": "Nandha vendor", "group": "Liability", "subGroup": "Current Liabilities",
          "opening": 0, "purchase": 100.00, "invoices": 1, "payment": 0, "outstanding": 100.00, "creditLimit": 600,
          "entries": [{ "date": "2026-09-18", "ref": "PR01012", "kind": "purchase", "ledgers": ["Purchase"], "description": "", "debit": 0, "credit": 100.00 }]
        }
      ]
    }
  ]
}
```

## Report documents (VIEW page)

`GET Invoices/{id}`, `SalesReturns/{id}`, `CreditNotes/{id}`, `Purchases/{id}`, `PurchaseReturns/{id}`. Shared shape:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "id": "78",
      "kind": "sale",
      "number": "INV0078-2026",
      "date": "2026-10-01",
      "dueDate": "2026-10-11",
      "currency": "SAR",
      "seller": { "name": "Ethicfin Al Ghamdi Contracting", "nameAr": "مؤسسة ...", "address": "Al-Muzahimiyah, Wasila, 19658", "addressAr": "المزاحمية، وسيلة", "vatNo": "1234567456467", "crNo": "798796645324" },
      "buyer": { "name": "101 meter away from home east", "address": "Prince Sultan St, Al Khobar 34", "vatNo": "", "crNo": "2051234567" },
      "lines": [{ "description": "12121212", "unit": "CTN", "qty": 1, "rate": 17000.00, "vatRate": 0, "amount": 17000.00 }],
      "taxable": 48168.73,
      "tax": 0,
      "total": 48168.73,
      "paid": 0,
      "balance": 48168.73,
      "amountInWords": "Forty-eight thousand one hundred sixty-eight riyals and 73 halalas",
      "amountInWordsAr": "ثمانية وأربعون ألفًا ومائة وثمانية وستون ريالًا و73 هللة",
      "zatca": { "status": "cleared", "qr": "AQ1IYW5uYSBDb21wYW55AhAzMDAw..." },
      "actions": ["share", "print", "download", "convertSalesReturn", "convertCreditNote", "convertDeliveryNote", "deliveryNotes"]
    }
  ]
}
```

## Export

`POST Exports` with `kind`: `dateRangeReport`, `salesReport`, `purchaseReport`, `dailyReport`, `customerReport`, `vendorReport` and the report's query as `filters` ([04_files.md](04_files.md)).
