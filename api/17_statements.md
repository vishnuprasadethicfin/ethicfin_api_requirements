# Statements and ledgers

## GET `Statements`

Customer statement or vendor ledger. Query: `party` (`customer`, `vendor`), `id`, `from`, `to` (empty = all entries from the first).

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "party": "customer",
      "id": "c01024",
      "name": "Al Waha Trading",
      "currency": "SAR",
      "asOf": "2026-10-24",
      "fyStartMonth": 1,
      "opening": 100.00,
      "openingSide": "Dr",
      "openingDate": "2026-03-07",
      "closing": 1042984.79,
      "entries": [
        { "date": "2026-03-07", "voucher": "MINU000029INV", "type": "sale", "description": "Sale", "account": "", "debit": 535.30, "credit": 0, "balance": 635.30, "document": { "type": "sale", "id": "29" } },
        { "date": "2026-07-06", "voucher": "RECV0012", "type": "receipt", "description": "Receipt - bank", "account": "ALRAJHI BANK", "debit": 0, "credit": 2000.00, "balance": -1364.70, "document": { "type": "receipt", "id": "r_12" } }
      ],
      "cheques": [
        { "date": "2026-10-01", "dueDate": "2026-10-27", "bank": "ALRAJHI BANK", "chequeNo": "CHQ 004512", "amount": 11.00 }
      ],
      "insights": {
        "lastPayment": { "date": "2026-07-06", "amount": 2000.00 },
        "biggestSale": { "date": "2026-09-30", "amount": 48168.73, "voucher": "INV0078-2026" },
        "biggestPurchase": null
      },
      "balanceTrend": [
        { "date": "2026-03-07", "balance": 635.30 },
        { "date": "2026-07-06", "balance": -1364.70 },
        { "date": "2026-10-24", "balance": 1042984.79 }
      ]
    }
  ]
}
```

| Field | Rule |
|---|---|
| `type` | `sale`, `receipt`, `salesReturn`, `creditNote`, `purchase`, `payment`, `purchaseReturn` |
| `balance` | Running balance after the entry. Customer: Dr positive. Vendor: Cr positive |
| `document` | Opens the document; `null` for opening and journal lines |
| `balanceTrend` | Sparkline points ([05_charts.md](05_charts.md)) |

## Files

| Endpoint | Note |
|---|---|
| `POST Exports` `kind: statement`, `filters: { party, id, from, to }` | PDF / Excel |
| `POST Statements/ShareLink` | Share with the customer or vendor. Body: `{ "party", "id", "from", "to", "format", "lang" }`. Response as `Documents/.../ShareLink` |
