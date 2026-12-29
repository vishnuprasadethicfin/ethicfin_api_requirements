# Vendors

## GET `Vendors`

Query: `branch`, `search`, `addedBy`, `country`, `filter` (`all`, `outstanding`, `advance`), `sort`, `page`, `pageSize`.

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "currency": "SAR",
      "branch": "HANNA COMPANY",
      "items": [
        {
          "id": "vi01016",
          "code": "VI01016",
          "name": "AL RADDADI",
          "arName": "الردادي",
          "branch": "HANNA COMPANY",
          "phone": "+966553848672",
          "addedBy": "admin",
          "purchases": 5,
          "amount": 10049.00,
          "payment": 30000.00,
          "balance": -19951.00,
          "pending": -11.00,
          "actual": -19940.00,
          "close": false,
          "invoices": [{ "id": "pr00963", "no": "6000", "doc": "PR00963", "date": "2026-07-24", "amount": 1040.00, "paid": 1040.00 }],
          "payments": [{ "no": "PMT00944/BK", "date": "2026-07-30", "amount": 12000.00, "mode": "Bank" }],
          "version": 7,
          "actions": ["view", "quickEdit", "edit", "statement", "closeInvoices", "delete"]
        }
      ],
      "page": 1, "pageSize": 50, "total": 18, "hasMore": false
    }
  ]
}
```

## GET `Vendors/{id}`

The `Vendors/Save` map plus the list fields above.

## POST `Vendors/Save`

Create (`id` null) or update (`id` + `version`). Empty fields may be left out.

```json
{
  "id": null,
  "clientId": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "version": null,
  "lang": "en",
  "branch": "HANNA COMPANY",
  "name": "Gulf Steel Trading",
  "vat": "300456789100003",
  "cr": "2050112233",
  "gstin": "",
  "stateCode": "",
  "building": "2210",
  "street": "Olaya St",
  "district": "Al Olaya",
  "city": "Riyadh",
  "postal": "12211",
  "country": "Saudi Arabia",
  "contact": "+966551234567",
  "secondContact": "",
  "email": "accounts@gulfsteel.sa",
  "opening": 0,
  "openingSide": "credit",
  "creditDays": 30,
  "creditLimit": 50000,
  "contactPerson": "Faisal",
  "contactPersonPhone": "+966559876543",
  "arName": "الخليج للصلب التجارية",
  "arCode": "",
  "arCr": "٢٠٥٠١١٢٢٣٣",
  "arVat": "٣٠٠٤٥٦٧٨٩١٠٠٠٠٣",
  "arStateCode": "",
  "arBuilding": "٢٢١٠",
  "arStreet": "شارع العليا",
  "arDistrict": "العليا",
  "arCity": "الرياض",
  "arPostal": "١٢٢١١",
  "arContact": "",
  "arSecondContact": "",
  "attachments": []
}
```

`openingSide`: `credit` (we owe the vendor), `debit`.

Response: the vendor list item.

## POST `Vendors/QuickUpdate`

List quick edit: name and contact only.

```json
{ "id": "vi01016", "version": 7, "name": "AL RADDADI", "contact": "+966553848672" }
```

## POST `Vendors/Delete`

```json
{ "id": "vi01016", "version": 7 }
```

Errors: `422` when the vendor has purchases.

## POST `Vendors/CloseInvoices`

```json
{
  "id": "vi01016",
  "voucher": "PMT00944/BK",
  "amounts": { "PR00963": 1040.00, "PR00971": 500.00 }
}
```

Response: the vendor list item.

## Shared

`Masters/Places`, `Masters/Translate` (`to: ar`), `Masters/ArabicCandidates` ([11_masters.md](11_masters.md)). Export: `POST Exports` `kind: vendors`.
