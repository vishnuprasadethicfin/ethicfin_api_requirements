# Purchases

## GET `Purchases`

Query: `branch`, `from`, `to`, `search`, `state` (`all`, `notPaid`, `partPaid`, `paid`, `settled`), `page`, `pageSize`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "asOf": "2026-10-15",
      "branch": "HANNA COMPANY",
      "totals": { "count": 17, "total": 48210.00, "paid": 21040.00, "balance": 27170.00 },
      "items": [
        {
          "id": "pr01056",
          "docNo": "PR01056",
          "billNo": "6666",
          "invoiceDate": "2026-10-03",
          "entryDate": "2026-10-03",
          "vendorId": "v2",
          "vendor": "Althaf Nazar",
          "branch": "HANNA COMPANY",
          "project": "hilite mall",
          "mode": "credit",
          "taxable": 1440.00,
          "tax": 216.00,
          "total": 1656.00,
          "paid": 0,
          "balance": 1656.00,
          "state": "notPaid",
          "payments": [],
          "settlement": null,
          "duty": null,
          "files": [{ "fileId": "f_1b2c3d", "name": "bill_6666.jpg" }],
          "version": 3,
          "actions": ["view", "edit", "pay", "discount", "settle", "customs", "delete", "share", "print"]
        }
      ],
      "page": 1, "pageSize": 50, "total": 17, "hasMore": false
    }
  ]
}
```

## GET `Purchases/FormOptions`

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "company": { "name": "HANNA COMPANY", "vat": "30008687268326822", "cr": "316836186318" },
      "docPrefix": "PR0",
      "nextDoc": 1058,
      "branch": "HANNA COMPANY",
      "employee": "admin",
      "warehouse": "HANNA COMPANY",
      "foreignRates": { "KWD": 12.2 },
      "dropdowns": ["branches", "employees", "warehouses", "purchaseAccounts", "costCenters", "jobs", "projects", "units", "currencies", "discountReasons", "costCategories", "payAccounts"],
      "recentVendors": ["v8", "v2"],
      "bills": [{ "vendorId": "v8", "invoiceNo": "2333", "doc": "PR01049" }]
    }
  ]
}
```

`bills`: vendor bill numbers already entered, to warn about a duplicate.

## POST `Purchases/Save`

Create (`id` null) or update (`id` + `version`; payments made stay). Request map:

```json
{
  "id": null,
  "clientId": "5e6f7a8b-9c0d-4e1f-a2b3-c4d5e6f7a8b9",
  "version": null,
  "lang": "en",
  "docNo": "PR01058",
  "vendorId": "v8",
  "billNo": "2333",
  "invoiceDate": "2026-10-03",
  "entryDate": "2026-10-03",
  "type": "normal",
  "account": "fUEL",
  "branch": "HANNA COMPANY",
  "employee": "admin",
  "warehouse": "HANNA COMPANY",
  "currency": "SAR",
  "rate": 1,
  "project": "hilite mall",
  "costCenter": "",
  "job": "",
  "orderNo": "",
  "jobNo": "",
  "blNo": "",
  "terms": "",
  "lines": [
    {
      "productId": "p20",
      "title": "BRICKS",
      "code": "PI01002",
      "price": 120,
      "qty": 12,
      "unit": "CTN",
      "project": "",
      "nos": 0,
      "discountPercent": 0,
      "discountAmount": 0,
      "vatPercent": 15,
      "costOnGoods": 230,
      "remark": ""
    }
  ],
  "discounts": [{ "amount": 50, "reason": "Promotional discount" }],
  "roundOff": 0,
  "additionalDiscount": 0,
  "paymentBranch": "HANNA COMPANY",
  "mode": "credit",
  "paid": 0,
  "updateStock": true,
  "remark": "",
  "costs": [
    { "category": "Freight", "currency": "SAR", "rate": 1, "description": "Truck Dammam", "date": "2026-10-03", "billNo": "F-221", "amount": 230, "taxPercent": 15, "vendorOrMop": "Cash in hand" }
  ],
  "files": [{ "fileId": "f_1b2c3d", "name": "bill_2333.jpg" }],
  "newVendors": [],
  "newProducts": []
}
```

| Field | Rule |
|---|---|
| `type` | `normal`, `import` |
| `mode` | `credit`, `cash`, `bank` (`paid` = amount paid now) |
| `newVendors`, `newProducts` | Made during this purchase; same maps as `Vendors/Save` and product create. Lines refer to them by `clientId` |

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Saved successfully",
  "response": [
    {
      "id": "pr01058",
      "docNo": "PR01058",
      "version": 1,
      "vendorName": "CI4 Parent",
      "currency": "SAR",
      "total": 1867.50,
      "lines": 1,
      "stockUpdated": true,
      "files": {
        "pdf": "Documents/purchase/pr01058/File?format=pdf",
        "share": "Documents/purchase/pr01058/ShareLink"
      }
    }
  ]
}
```

Errors: `409` (same vendor and bill number), `422` (business rule).

## GET `Purchases/{id}`

The save map as entered (for Edit and View), plus `payments`, `settlement`, `duty`, totals, `state`, `actions`. Also used by reports (`ReportDocKind.purchase`).

## POST `Purchases/Delete`

```json
{ "id": "pr01056", "version": 3 }
```

## POST `Purchases/Payment`

Payment, or a discount from the vendor.

```json
{
  "clientId": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "id": "pr01056",
  "kind": "payment",
  "date": "2026-10-15",
  "amount": 1000,
  "account": "Cash in hand",
  "branch": "HANNA COMPANY",
  "remark": ""
}
```

`kind`: `payment`, `discount` (`account` then from `discountAccounts`).

## POST `Purchases/Settle`

Closes the balance without a payment.

```json
{ "id": "pr01056", "settlement": "purchaseReturn", "remark": "Damaged bricks returned" }
```

`settlement`: `purchaseReturn`, `settled`.

## POST `Purchases/Duty`

Adds or replaces the customs duty.

```json
{
  "id": "pr01056",
  "date": "2026-10-15",
  "payable": 420.00,
  "cifPercent": 2,
  "dutyPercent": 5,
  "vatPercent": 15,
  "otherCharges": 35,
  "method": "byValue",
  "account": "Cash in hand"
}
```

`method`: `equally`, `byValue`, `byQuantity` (how the duty is spread over the lines as cost).

Response (payment, settle, duty): the updated list item.

## Other purchase documents

| Endpoint | Note |
|---|---|
| `GET PurchaseReturns/{id}` | Same shape as `Purchases/{id}` |
| `GET Documents/purchase/{id}/File` | PDF for view, print, download |
| `POST Documents/purchase/{id}/ShareLink` | Share |
| `POST Exports` `kind: purchases` | List export |
