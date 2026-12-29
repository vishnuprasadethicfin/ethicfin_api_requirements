# Dashboard

## GET `Dashboard`

Query: `branch` (empty = all), `from`, `to` (the period chosen on Home; default this month).

Response:

```json
{
  "statusCode": 200,
  "statusMessage": "Success",
  "response": [
    {
      "company": "Hanna Company",
      "currency": "SAR",
      "asOf": "2026-10-02",
      "fyStartMonth": 1,
      "zatcaConnected": false,
      "quickActions": ["newCustomer", "newInvoice", "newQuotation", "newReceipt", "newPurchase"],
      "today": {
        "sales": 12450.00, "salesCount": 6,
        "receipts": 8200.00, "receiptsCount": 3,
        "expenses": 1320.00, "expensesCount": 2
      },
      "thisMonth": {
        "sales": 61050.00, "salesCount": 19,
        "receipts": 32400.00, "receiptsCount": 9,
        "expenses": 4520.00, "expensesCount": 7
      },
      "cashPosition": {
        "total": 285266.54,
        "lastTransaction": "2026-10-01",
        "accounts": [
          { "name": "CASH", "type": "cash", "balance": 101910.00 },
          { "name": "ALRAJHI BANK", "type": "bank", "balance": 202824.24 },
          { "name": "SPAN", "type": "cash", "balance": 0, "subtitle": "Saudi Payments Network" },
          { "name": "HANNA CASH", "type": "cash", "balance": -6770.00 }
        ]
      },
      "receivables": {
        "total": 53971493.99,
        "overdue": 29119052.76,
        "notDue": 60948.53,
        "notAssigned": 24913389.76,
        "lastInvoiced": "2026-10-29"
      },
      "payables": {
        "total": 187135.69,
        "overdue": 178592.69,
        "notDue": 0,
        "notAssigned": 8543.00,
        "lastInvoiced": "2026-10-01"
      },
      "profitOrLoss": {
        "net": 47036.73,
        "income": 140318.27,
        "expense": 93281.54,
        "lastTransaction": "2026-10-01"
      },
      "expenses": {
        "today":        [{ "ledger": "Fuel", "amount": 860.00 }, { "ledger": "Electricity", "amount": 460.00 }],
        "yesterday":    [{ "ledger": "Fuel", "amount": 1410.00 }],
        "currentMonth": [{ "ledger": "Fuel", "amount": 2270.00 }, { "ledger": "Electricity", "amount": 1164.50 }],
        "lastMonth":    [{ "ledger": "Fuel", "amount": 5600.00 }],
        "currentFy":    [{ "ledger": "Fuel", "amount": 37948.20 }],
        "lastFy":       [{ "ledger": "Wages & Salaries", "amount": 994.48 }]
      },
      "dailySales": [
        { "date": "2026-09-03", "amount": 6400 },
        { "date": "2026-09-04", "amount": 0 },
        { "date": "2026-09-05", "amount": 11250 }
      ],
      "monthlySales": {
        "year": 2026,
        "thisYear": [210000, 185000, 240500, 198000, 260000, 230000, 215000, 248000, 226500, 61050, 0, 0],
        "lastYear": [4200, 9800, 15000, 22000, 30500, 41000, 52000, 60000, 71000, 88000, 95000, 120000]
      },
      "profitAndLoss": {
        "year": 2026,
        "income":  [190000, 172000, 221000, 180000, 240000, 210000, 200000, 229000, 205000, 58000, 0, 0],
        "expense": [8200, 7600, 9100, 8800, 10200, 9900, 9400, 10100, 9700, 4520, 0, 0]
      }
    }
  ]
}
```

- `dailySales`: last 31 days, one item per day, zero days included.
- Monthly arrays: 12 numbers, month 1 to 12 of the financial year (from `fyStartMonth`).
- Graphs: see [05_charts.md](05_charts.md).
