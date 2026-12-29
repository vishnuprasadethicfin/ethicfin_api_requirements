# Graph data

Every graph in the app and the response field it reads. Graphs are drawn on the phone; the API sends numbers only (no colours, no labels to draw). Points are in time order, oldest first; the app reverses them for RTL.

| Screen | Graph | Endpoint | Field |
|---|---|---|---|
| Home | Daily sales (bars, scrub) | `Dashboard` | `dailySales[]` |
| Home | Monthly sales, this year vs last (grouped bars) | `Dashboard` | `monthlySales` |
| Home | Profit and loss, income vs expense (grouped bars) | `Dashboard` | `profitAndLoss` |
| Home | Expenses by ledger (donut) | `Dashboard` | `expenses.<period>[]` |
| Home | Cash position per account (fill bars) | `Dashboard` | `cashPosition.accounts[]` |
| Home | Receivables / payables split (fill bars) | `Dashboard` | `receivables`, `payables` |
| Sales report | Net sales by day or month (up/down bars) | `Reports/Sales` | `charts.bars[]` |
| Sales report | Sales vs returns (split bar) | `Reports/Sales` | `charts.split` |
| Sales report | Received share (report bar) | `Reports/Sales` | `charts.paid` |
| Purchase report | Net purchases by day or month | `Reports/Purchase` | `charts.bars[]` |
| Purchase report | Purchases vs returns, paid share | `Reports/Purchase` | `charts.split`, `charts.paid` |
| Date range summary | Period vs previous period | `Reports/DateRange` | `documents`, `previous.documents` |
| Customer report / page | Paid vs total (report bar) | `Reports/Customers`, `Customers/{id}` | `payment` / `sales`, `summary.received` / `summary.invoiceValue` |
| Statement | Running balance (sparkline) | `Statements` | `balanceTrend[]` |

## Shapes

Daily series:

```json
"dailySales": [
  { "date": "2026-09-03", "amount": 6400.00 },
  { "date": "2026-09-04", "amount": 0 }
]
```

Every day in the range is present, zero when empty.

Monthly comparison (12 values, financial-year order from `fyStartMonth`):

```json
"monthlySales": { "year": 2026, "thisYear": [210000, 185000, 0], "lastYear": [4200, 9800, 15000] },
"profitAndLoss": { "year": 2026, "income": [190000, 172000, 0], "expense": [8200, 7600, 0] }
```

Months not reached yet are `0`; the app stops the line at `asOf`.

Donut:

```json
"expenses": { "currentMonth": [{ "ledger": "Fuel", "amount": 2270.00 }, { "ledger": "Electricity", "amount": 1164.50 }] }
```

Sorted largest first. The app groups items after the sixth into "Other". Periods: `today`, `yesterday`, `currentMonth`, `lastMonth`, `currentFy`, `lastFy`.

Up/down bars:

```json
"charts": {
  "buckets": "day",
  "bars": [
    { "date": "2026-10-01", "sales": 48168.73, "back": 0, "net": 48168.73 },
    { "date": "2026-10-02", "sales": 0, "back": 265.00, "net": -265.00 }
  ]
}
```

`buckets`: `day` (range up to 31 days, `date` = day) or `month` (`date` = first of the month). `net` below zero draws down.

Split and share bars:

```json
"split": { "sales": 182450.00, "back": 1300.00 },
"paid":  { "paid": 96000.00, "total": 181150.00 }
```

Sparkline:

```json
"balanceTrend": [
  { "date": "2026-03-07", "balance": 635.30 },
  { "date": "2026-10-24", "balance": 1042984.79 }
]
```

At most 60 points; the server thins long histories, always keeping the first and last.
