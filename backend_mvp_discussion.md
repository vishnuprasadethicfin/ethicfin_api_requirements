# EthicFin Pro MVP: backend discussion

The main decisions and questions to agree with the Laravel team before the MVP API is built. Endpoint details are in the API contract ([api/](api/README.md)).

## 1. Scope

- **In the MVP:**
  - Sign-in
  - Dashboard
  - Customers
  - Invoices and receipts
  - Purchases and payments
  - Vendors
  - Statements
  - Reports
  - Offline work with sync
- **Not in the MVP (Step 2):**
  - Rafiq assistant
  - AI bill scanning
  - AI translation
  - Google and fingerprint sign-in
  - ZATCA clearance
  - "Coming soon" screens
- **Build order:**
  1. App config and masters
  2. Menus
  3. Dashboard
  4. Customers
  5. Invoices
  6. Purchases
  7. Vendors
  8. Statements
  9. Reports
- **Start sync early.** It is the largest piece of work.

## 2. Authentication

- **Mechanism:** Laravel Sanctum.
- **Tokens:** a short-lived access token (15 minutes) and a longer refresh token (30 days).
  - Each refresh token can be used only once.
  - Tokens are tied to one device.
- **Refresh flow:** Sanctum has no refresh flow built in, so the backend builds it.
- **Revoking access:** signing out, a password change or an admin reset ends the user's sessions on the server.

## 3. Backend control over the app

The backend decides what each user sees and can do, so changes don't need a new app release.

- **Features:** the server turns features on or off. Step 2 features stay off until they are ready.
- **Menus:** the server sends the menu for each user, including which screens show as "Coming soon".
- **Permissions:** the server says which actions a user may take on each record. The app shows only those.
- **Branches:** every list and report shows only the user's branches.
- **Control switches:** maintenance mode, forced update, and turning off a broken feature remotely.

**To decide:**
- Can features be set per company or per plan?
- Should the backend also control the dashboard layout?
- How does the app learn about a role change while the user is signed in?

## 4. No duplicate records

A save that is sent twice, after a timeout, a retry or offline sync, must never create a second invoice, receipt or payment.

- **Ids made on the phone:** the phone gives each new record a unique id.
- **Server recognises repeats:** the backend uses that id to spot a repeat and returns the first result instead.
- **Server-owned numbers:** record ids and document numbers always come from the server. Numbers made offline are temporary.

## 5. Offline sync

- **Saving offline:** users can save while offline. The changes are sent when the phone reconnects.
- **Endpoints:** the backend provides one endpoint to receive the phone's changes and one to send the server's changes.
- **Conflicts:** the server's copy wins. A posted document is never overwritten by an offline edit.
- **Time zone:** the server calculates dates, "today" and periods in the time zone the user chose.

## 6. Security and certificate pinning

- **HTTPS:** HTTPS only, and the app accepts only the agreed certificate.
- **Cost:** pinning costs no money. It needs a stable certificate and advance notice before any change.
- **Owner:** this is for whoever manages the servers. The Laravel code is not involved.
- **Needed from them:**
  - Where HTTPS ends.
  - Which certificate authority signs the certificate, plus a backup.
  - The certificate chain files.
  - At least 2 months' notice before any certificate change.

## 7. Needed from the backend team

- Staging URL
- Test data and test users for each role
- API documentation (Swagger or OpenAPI)
- Delivery dates
- One contact on each side
