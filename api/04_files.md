# Files: upload, PDF, Excel, export, share

## Rules

| Item | Rule |
|---|---|
| Upload types | `pdf`, `jpg`, `jpeg`, `png`, `heic`, `xlsx`, `xls`, `csv`, `docx` (checked by content) |
| Upload size | 10 MB per file, 10 files per document |
| Download | Signed URL, valid 10 min, no `Authorization` header needed, opened by the viewer or share sheet |
| Share link | Public signed URL valid 7 days, for WhatsApp / email. Can be revoked |
| File language | `lang` query; RTL layout for `ar` `ur`. Bilingual templates print both |
| Offline | Uploads wait in the sync queue; the document keeps a local path until the upload is done |

---

## POST `Files/Upload` (multipart, `dio`)

Fields:

| Field | Type | Example |
|---|---|---|
| `file` | binary | `bill_6666.pdf` |
| `purpose` | string | `invoiceAttachment`, `purchaseBill`, `customerDocument`, `vendorDocument`, `profilePhoto` |
| `clientId` | string | UUID, repeat-safe |

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "fileId": "f_9c2e71a0",
      "fileName": "bill_6666.pdf",
      "mimeType": "application/pdf",
      "size": 482113,
      "url": "https://files.ethicfin.com/f_9c2e71a0?sig=...&exp=1762428300",
      "expiresAt": "2026-11-06T14:15:00+03:00"
    }
  ]
}
```

Saves then send `"attachments": [{ "fileId": "f_9c2e71a0", "name": "bill_6666.pdf", "description": "Vendor bill" }]`.

## GET `Files/{fileId}`

Fresh signed URL for an uploaded file. Same response as upload.

## POST `Files/Delete`

```json
{ "fileId": "f_9c2e71a0" }
```

Response: `[]`.

---

## GET `Documents/{type}/{id}/File`

The PDF or Excel of one document, used for View, Download, Print and Share, and right after saving an invoice, purchase or other document.

`{type}`: `sale`, `salesReturn`, `creditNote`, `quotation`, `salesOrder`, `deliveryNote`, `receipt`, `purchase`, `purchaseReturn`, `purchaseOrder`, `payment`, `expense`, `miscellaneous`.

Query:

| Param | Example | Note |
|---|---|---|
| `format` | `pdf` | `pdf`, `excel` |
| `template` | `150` | Optional, company default when empty |
| `letterhead` | `true` | Print on letterhead paper (no header/footer) |
| `orientation` | `portrait` | `portrait`, `landscape` |
| `lang` | `ar` | File language |

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "fileName": "INV0068-2026.pdf",
      "mimeType": "application/pdf",
      "size": 128440,
      "url": "https://files.ethicfin.com/doc/sale/68.pdf?sig=...&exp=1762428300",
      "expiresAt": "2026-11-06T14:15:00+03:00"
    }
  ]
}
```

## POST `Documents/{type}/{id}/ShareLink`

```json
{ "format": "pdf", "template": "150", "lang": "ar", "channel": "whatsapp" }
```

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "shareUrl": "https://share.ethicfin.com/d/Xk29aQ",
      "expiresAt": "2026-11-13T14:05:00+03:00",
      "message": "Invoice INV0068-2026 from HANNA COMPANY: SAR 368.00. https://share.ethicfin.com/d/Xk29aQ"
    }
  ]
}
```

`message` is in `lang`, ready for the share sheet.

## POST `Documents/{type}/{id}/ShareLink/Revoke`

```json
{ "shareUrl": "https://share.ethicfin.com/d/Xk29aQ" }
```

---

## POST `Exports`

Lists and reports as a file.

```json
{
  "kind": "invoices",
  "format": "pdfPortrait",
  "fileName": "Invoices_01-Oct-2026_31-Oct-2026",
  "lang": "en",
  "filters": {
    "branch": "HANNA COMPANY",
    "from": "2026-10-01",
    "to": "2026-10-31",
    "scope": "all",
    "search": ""
  }
}
```

| `kind` | `format` values |
|---|---|
| `customers` | `pdf`, `excel` (`scope`: `view`, `outstanding`, `all`) |
| `invoices` | `pdfPortrait`, `pdfLandscape`, `excel`, `excelDetailed`, `excelSao`, `zip`, `dispatchList` |
| `purchases`, `vendors` | `pdf`, `excel` |
| `salesReport` | `pdf`, `pdfLetterhead`, `excel`, `pdfOutstanding`, `excelOutstanding`, `customerList` |
| `purchaseReport`, `dailyReport`, `dateRangeReport`, `customerReport`, `vendorReport` | `pdf`, `excel` |
| `statement` | `pdf`, `excel` (filters: `party`, `id`, `from`, `to`) |

Response (ready):

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "status": "ready",
      "jobId": "exp_5521",
      "count": 42,
      "file": {
        "fileName": "Invoices_01-Oct-2026_31-Oct-2026.pdf",
        "mimeType": "application/pdf",
        "size": 904211,
        "url": "https://files.ethicfin.com/exp/exp_5521.pdf?sig=...",
        "expiresAt": "2026-11-06T14:15:00+03:00"
      }
    }
  ]
}
```

Large exports return `"status": "processing"` and `"file": null`; the app polls `GET Exports/{jobId}` every 3 s (same response) until `ready` or `failed`.

## GET `Files/ImportTemplates`

Excel import templates (import itself stays on the web).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "items": [
        { "id": "T1", "title": "Sales invoices", "fileName": "T1_sales_invoices.xlsx", "url": "https://files.ethicfin.com/tpl/T1.xlsx?sig=..." },
        { "id": "T2", "title": "Customers", "fileName": "T2_customers.xlsx", "url": "https://files.ethicfin.com/tpl/T2.xlsx?sig=..." }
      ]
    }
  ]
}
```
