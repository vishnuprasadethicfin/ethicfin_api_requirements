# EthicFin API delivery status

Which of the requested endpoints are live on staging and connected in the mobile app, which are live but waiting for a final check, and what the app still needs from the backend.

Checked against `openapi.yaml` and staging on 1 January 2027. Sources: `customer_vendor_pending_features_requirements.md`, `14_invoices.md`, `purchase_invoice_requirements.md`, `receipt_payment_requirements.md`, `report_requirements.md`.

| Status | Meaning | Count |
|---|---|---|
| **Done** | Live on staging and used by the app | 24 endpoints |
| **App ready** | Live; the app screen is built and switched on after a staging check | 2 items |
| **Needed** | Not in the contract; staging answers 404 | 8 items |
| **Later** | Not in this sprint | 1 item |

## Sales invoices

From `14_invoices.md`. All connected, including New sales invoice, Convert to invoice and Clone.

| Feature | Endpoints | Status | Note |
|---|---|---|---|
| Invoice list | `GET Invoices` | Done | Status chips, search, dates, salesperson, `branch`, paging and totals |
| One invoice | `GET Invoices/{id}` | Done | |
| Invoice PDF | `GET Documents/sale/{id}/File` | Done | Print, Share and Download |
| Receive payment on an invoice | `POST Invoices/Receipt` | Done | |
| New sales invoice | `GET Invoices/FormOptions`, `GET Masters/Dropdowns`, `GET Masters/Customers/Search`, `GET Masters/Products/Search`, `POST Invoices/Save` | Done | Save, Save as draft and Save with payment, with an `Idempotency-Key` |
| Quotation to invoice | `POST Quotations/ToInvoice` | Done | |
| Clone an invoice | `POST Invoices/Clone` | Done | |
| ZATCA clearance | `POST Invoices/ZatcaClear` | Later | Not in this sprint; the app shows Coming soon |

## Customers and vendors

The 13 items in `customer_vendor_pending_features_requirements.md`.

| # | Feature | Endpoints | Status | Note |
|---|---|---|---|---|
| 1 | Statement and ledger statement | `GET Statements`, `GET Statements/File` | App ready | Switched on after a check with real answers |
| 2 | A customer's invoices, a vendor's documents | `GET Customers/{id}/Invoices`, `GET Vendors/{id}/Documents` | Done | |
| 3 | Close invoices | `GET Customers/{id}/Open`, `GET Vendors/{id}/Open`, `POST Customers/CloseInvoices`, `POST Vendors/CloseInvoices` | Done | |
| 4 | Close opening balance | `POST Customers/CloseOpeningBalance` | Done | |
| 5 | New receipt and new payment | `POST Receipts/Save`, `POST Payments/Save`, `GET Receipts/FormOptions`, `GET Payments/FormOptions` | Needed | Not in the contract; staging answers 404. The app saves these on the phone only for now |
| 6 | Print invoices | `GET Customers/{id}/Invoices/File`, `GET Vendors/{id}/Documents/File` | Done | |
| 7 | Aging report | `GET Customers/{id}/Aging` | Done | |
| 8 | Post-dated cheques | `GET Vendors/{id}/Cheques` | Done | |
| 9 | Vendor summary card | `summary` on `GET Vendors/{id}` | Needed | The app's card is built and waits for this block |
| 10 | List figures and filters | `GET Customers`, `GET Vendors` | Done | Sales, paid, pending, `flag`, `addedBy`, sorts and `version` are in use. Still missing: the `branch` filter on both lists |
| 11 | Form fields on Save | `POST Customers/Save`, `POST Vendors/Save` | App ready | `openingBalance`, `billing` and `shipping` are live and sent behind a switch, turned on after a check. The other fields are still needed (below) |
| 12 | Export list | `GET Customers/Export`, `GET Vendors/Export` | Done | Excel comes from the server; the PDF is made on the phone from the list |
| 13 | Import vendors | `POST Vendors/Import`, `GET Vendors/Import/Template` | Needed | Not in the contract; staging answers 404 |

## Receipts, payments and reports

| Feature | Requirement doc | Status | Note |
|---|---|---|---|
| Receipts: list, page, New receipt, voucher | `receipt_payment_requirements.md` | Needed | Not in the contract; `Receipts/Save` and `Receipts/FormOptions` answer 404. The app runs on sample data and keeps saved receipts on the phone |
| Payments: list, page, New payment, voucher | `receipt_payment_requirements.md` | Needed | The same; `Payments/Save` and `Payments/FormOptions` answer 404 |
| Reports: Date Range, Sales, Purchase, Daily, Customer, Vendor | `report_requirements.md` | Needed | No `Reports/*` endpoint in the contract. The app runs on sample data |

## Also connected

| Feature | Endpoints | Status |
|---|---|---|
| Company logo | `photoUrl` on `GET Auth/Profile`, `GET Files/CompanyLogo/{company}` | Done |

## Still needed from the backend

In priority order for the app.

1. **Receipts and payments:** the full modules in `receipt_payment_requirements.md`: `GET Receipts`, `GET Receipts/{id}`, `GET Receipts/FormOptions`, `POST Receipts/Save`, the same four for `Payments`, `GET Masters/Vendors/Search`, the voucher PDFs and the list exports (11 sections).
2. **Import vendors:** `POST Vendors/Import` and `GET Vendors/Import/Template` (section 13).
3. **Vendor summary:** the `summary` block on `GET Vendors/{id}` (section 9).
4. **List branch filter:** `branch` on `GET Customers` and `GET Vendors` (section 10).
5. **Remaining form fields (section 11):** `location`, `branch`, `shipTo`, `category`, `tax`, `secondLanguage`, `gstin`, `stateCode`, `secondPhone`, `alt.code` / `alt.cr` / `alt.vat` / `alt.stateCode`, and `address.alt.building` / `.postal` / `.state`.
6. **Reports:** the six reports in `report_requirements.md`: `GET Reports/Options`, `Reports/DateRange`, `Reports/Sales`, `Reports/Purchase`, `Reports/Daily`, `Reports/Customers`, `Reports/Vendors`, the return and credit note pages, their PDFs and `GET Reports/Export`. None is in the contract yet.
7. **Purchase invoices:** the 12 endpoints in `purchase_invoice_requirements.md` (`Purchases`, `Purchases/FormOptions`, `Purchases/Save` and the rest), plus section 13: the vendor page's Print invoices as a list of invoices, each printed with a template. None is in the contract yet.

ZATCA clearance (`POST Invoices/ZatcaClear`) is not needed in this sprint.

## Found on staging while connecting

The app works around each of these today; fixing them on the server would remove the workaround.

1. **`Invoices/FormOptions` sends `numberPrefix: null` and `nextNumber: null`.** The app shows no number until the invoice is saved. Please send the preview, as in the contract example (`INV-0003`).
2. **`lastInvoiceLines` has only `productId` and `qty`.** Repeat last invoice cannot show the items without another lookup. Please add `title`, `unit` and `rate` to each line.
3. **Empty objects arrive as `[]`.** For example `lastInvoiceLines: []` in FormOptions. Please send `{}` for an empty object.
4. **`Quotations/ToInvoice` and `Invoices/Clone` have no `time`.** The app uses the current time. Please confirm that is intended, or add `time`.
5. **Currencies in `Masters/Dropdowns` have a UUID `id` and the code in `label`,** while `Invoices/Save` takes the code (`currency: SAR`). The app sends the code. Please confirm.
6. **`Masters/Products/Search` has no MRP.** The item sheet shows MRP 0.00. Please add it if the web keeps one.
