# All endpoints

Base: `{API_BASE_URL}/api/v1/`. Token: `Bearer` access token needed. Offline: can be saved offline and synced.

| Method | Path | Purpose | Token | Offline |
|---|---|---|---|---|
| GET | `App/Config` | Versions, languages, time zones, features | no | cached |
| GET | `Auth/PublicKey` | Password encryption key | no | — |
| POST | `Auth/Login` | Sign in (username or email) | no | — |
| POST | `Auth/RefreshToken` | New token pair; fingerprint sign-in | no | — |
| POST | `Auth/Logout` | Sign out, revoke refresh token | yes | — |
| GET | `Auth/Profile` | Current user | yes | cached |
| POST | `Auth/Preferences` | Save app language and time zone (Settings) | yes | queued |
| POST | `Auth/ProfilePhoto` | Set / remove photo | yes | queued |
| POST | `Sync/Push` | Send offline changes | yes | — |
| GET | `Sync/Pull` | Changes since cursor | yes | — |
| GET | `Sync/Status` | Last sync times | yes | — |
| POST | `Files/Upload` | Upload file (multipart) | yes | queued |
| GET | `Files/{fileId}` | Signed URL | yes | — |
| POST | `Files/Delete` | Remove file | yes | queued |
| GET | `Files/ImportTemplates` | Excel import templates | yes | — |
| GET | `Documents/{type}/{id}/File` | Document PDF / Excel | yes | — |
| POST | `Documents/{type}/{id}/ShareLink` | Public share link | yes | — |
| POST | `Documents/{type}/{id}/ShareLink/Revoke` | Revoke link | yes | — |
| POST | `Exports` | List / report file | yes | — |
| GET | `Exports/{jobId}` | Export status | yes | — |
| GET | `Masters/Dropdowns` | Any dropdown lists | yes | cached |
| GET | `Masters/Customers/Search` | Customer picker | yes | cached |
| GET | `Masters/Products/Search` | Product picker | yes | cached |
| GET | `Masters/Places` | Address search | yes | — |
| POST | `Masters/Translate` | English to second language | yes | — |
| GET | `Masters/ArabicCandidates` | Arabic keyboard suggestions | yes | — |
| GET | `Menus` | Menu catalogue, intents, quick actions | yes | cached |
| GET | `Menus/Shortcuts` | Pinned menus | yes | cached |
| POST | `Menus/Shortcuts` | Save pinned menus | yes | queued |
| GET | `Dashboard` | Home cards and graphs | yes | cached |
| GET | `Customers` | Customer list | yes | cached |
| GET | `Customers/FormOptions` | New customer dropdowns | yes | cached |
| POST | `Customers/Save` | Create / update customer | yes | queued |
| GET | `Customers/{id}` | Customer page | yes | cached |
| POST | `Customers/Delete` | Delete customer | yes | queued |
| POST | `Customers/CloseOpeningBalance` | Close opening balance | yes | queued |
| POST | `Customers/CloseInvoices` | Set amounts against invoices | yes | queued |
| GET | `Invoices` | Invoice list | yes | cached |
| GET | `Invoices/FormOptions` | New invoice setup | yes | cached |
| POST | `Invoices/Save` | Create / update invoice | yes | queued |
| GET | `Invoices/{id}` | Invoice | yes | cached |
| POST | `Invoices/Receipt` | Take a receipt | yes | queued |
| POST | `Invoices/Clone` | Copy as new draft | yes | — |
| POST | `Invoices/ZatcaClear` | ZATCA clearance (Step 2) | yes | — |
| GET | `SalesReturns/{id}` | Sales return | yes | cached |
| GET | `CreditNotes/{id}` | Credit note | yes | cached |
| GET | `Purchases` | Purchase list | yes | cached |
| GET | `Purchases/FormOptions` | New purchase setup | yes | cached |
| POST | `Purchases/Save` | Create / update purchase | yes | queued |
| GET | `Purchases/{id}` | Purchase | yes | cached |
| POST | `Purchases/Delete` | Delete purchase | yes | queued |
| POST | `Purchases/Payment` | Payment or vendor discount | yes | queued |
| POST | `Purchases/Settle` | Close by return / settled | yes | queued |
| POST | `Purchases/Duty` | Customs duty | yes | queued |
| GET | `PurchaseReturns/{id}` | Purchase return | yes | cached |
| GET | `Vendors` | Vendor list | yes | cached |
| GET | `Vendors/{id}` | Vendor | yes | cached |
| POST | `Vendors/Save` | Create / update vendor | yes | queued |
| POST | `Vendors/QuickUpdate` | Name and contact | yes | queued |
| POST | `Vendors/Delete` | Delete vendor | yes | queued |
| POST | `Vendors/CloseInvoices` | Set voucher against purchases | yes | queued |
| GET | `Statements` | Customer statement / vendor ledger | yes | cached |
| POST | `Statements/ShareLink` | Share a statement | yes | — |
| GET | `Reports/Options` | Report list, branches | yes | cached |
| GET | `Reports/DateRange` | Date range summary | yes | cached |
| GET | `Reports/Sales` | Sales report | yes | cached |
| GET | `Reports/Purchase` | Purchase report | yes | cached |
| GET | `Reports/Daily` | Daily report | yes | cached |
| GET | `Reports/Customers` | Customer report | yes | cached |
| GET | `Reports/Customers/{id}` | One customer | yes | cached |
| GET | `Reports/Vendors` | Vendor report | yes | cached |

"cached": last response kept in encrypted Hive and shown offline. "queued": saved offline and sent by `Sync/Push`.
