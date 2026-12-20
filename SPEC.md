# Brew & Bite — Project Specification

**Project:** Cafe Billing and Point of Sale Management System  
**Version:** 2.0  
**Status:** Development specification  
**Primary currency:** INR (₹)  
**Deployment target:** Single-outlet, offline-first desktop application  
**Development approach:** Student-led implementation with AI assistance

---

## 1. Product overview

Brew & Bite is an offline-first cafe POS application for a single cafe outlet. It supports menu-based ordering, product customization, checkout, GST and discounts, cafe-issued coupons, payment recording, customer invoice delivery, kitchen order tracking, daily sales reports and shift accountability.

The visual direction may take inspiration from premium coffee shops, but Brew & Bite must use its own name, identity and original presentation. It must not use Starbucks logos, proprietary assets, or imply affiliation with another brand.

### 1.1 Problem statement

Manual ordering and billing can cause slow service, calculation errors, inconsistent discounts, missing transaction records and poor visibility into order preparation and daily sales. Brew & Bite centralizes these activities in one desktop application with a local SQLite database.

### 1.2 Goals

1. Provide fast menu-based ordering.
2. Support sizes and selected product modifiers.
3. Calculate prices, discounts and configured GST consistently.
4. Record payments and completed orders reliably.
5. Let each customer choose a printed or digital invoice.
6. Issue, track and redeem cafe-owned coupons with a one-time usage limit.
7. Generate invoices and daily sales reports.
8. Support staff, kitchen and owner permissions.
9. Keep core POS operations usable without internet access.
10. Keep the code understandable, modular, secure and maintainable.

### 1.3 Definition of a successful MVP

A demonstrator can:
- Sign in with an authorized role.
- Open a shift before taking orders.
- Select menu items, sizes and supported modifiers.
- Add, edit and remove cart lines.
- Apply an authorized normal discount or a valid cafe-issued coupon.
- Choose a payment method and complete checkout.
- Choose printed, email, WhatsApp-assisted, or combined invoice delivery.
- Generate and reprint a PDF invoice.
- See the order in the kitchen queue and update its status.
- Generate a date-based daily sales report.
- Close a shift and reconcile cash.
- Demonstrate that an issued coupon cannot be redeemed a second time.

---

## 2. Technology and architecture decisions

### 2.1 Mandatory technology stack

**UI framework decision:** Use **PyQt6 with Qt Widgets** as the only desktop UI framework. Do not use Tkinter, PySide6 or Streamlit.

**PyQt6 licensing and distribution:** PyQt6 is available under GPLv3 or a commercial licence. Review and comply with the applicable licence terms before distributing the application, particularly if a closed-source/proprietary distribution is intended.


| Area | Technology | Responsibility |
|---|---|---|
| Language | Python 3.10+ | Application and business logic |
| Desktop UI | PyQt6 (Qt Widgets) | All application screens |
| Database | SQLite3 | Local persistent data |
| PDF | ReportLab | Invoices and sales reports |
| Money calculations | `decimal.Decimal` and integer paise | Accurate financial calculations |
| Email | Python standard library SMTP support | Optional configured email delivery |
| Testing | `unittest` or `pytest` | Automated tests |
| Version control | Git | Change history |

**PyQt6 (Qt Widgets) is the only approved UI framework.** Do not use Tkinter, ttk, PySide6, Streamlit or another GUI framework. Do not mix GUI frameworks.

Use free Python libraries and standard-library capabilities wherever possible. Do not introduce a paid API or service without explicit approval.

### 2.2 Offline-first operation

- The POS, menu, cart, checkout, coupon validation, invoice PDF generation, kitchen queue and reports must work locally.
- SQLite is the source of truth for orders, prices, coupons, payments and redemptions.
- Internet access is not required for normal counter operations.
- Email delivery requires an internet connection and configured SMTP credentials.
- WhatsApp-assisted delivery requires WhatsApp/Web access and staff action.
- Failure of an online delivery attempt must not undo a successfully recorded sale.
- Never claim an invoice was delivered unless the delivery mechanism reports success.

### 2.3 Architecture principles

Use a modular, object-oriented architecture with clear separation of responsibilities. A suggested structure:

```text
BrewAndBite/
├── SPEC.md
├── AGENTS.md
├── progress.md
├── milestones.md
├── README.md
├── .gitignore
├── .env.example
├── requirements.txt
├── app.py
├── config/
├── database/
│   ├── connection.py
│   ├── schema.sql
│   ├── migrations/
│   └── repositories/
├── models/
├── services/
│   ├── auth_service.py
│   ├── pricing_service.py
│   ├── coupon_service.py
│   ├── checkout_service.py
│   ├── invoice_service.py
│   └── delivery_service.py
├── ui/
│   ├── screens/
│   └── components/
├── reports/
├── assets/
│   ├── icons/
│   └── ATTRIBUTION.md
├── tests/
└── backups/
```

This is a guide, not a demand to create empty files in advance. Add modules when needed. Keep UI event handlers thin; business rules belong in services; SQL belongs in database/repository modules.

---

## 3. Scope

### 3.1 MVP — required

- SQLite schema, initialization and sample data.
- Owner, staff and kitchen roles.
- Secure login and service-layer authorization.
- Shift opening and closing.
- Menu categories, products, sizes and selected modifiers.
- Cart and order type selection (dine-in/takeaway).
- Pricing, discount and configurable GST calculation.
- Cafe-issued coupon management and one-time redemption.
- Cash, UPI and card payment recording (no payment gateway).
- Atomic checkout and historical order snapshots.
- PDF invoice generation and reprinting.
- Customer choice of printed or digital invoice.
- Configurable email delivery.
- WhatsApp-assisted invoice sharing to a customer phone number.
- Kitchen queue and order status.
- Owner dashboard and daily PDF/CSV report.
- Safe database backup and restore guidance.

### 3.2 Stretch scope — only after MVP tests pass

- Automatic SMS delivery through an approved provider.
- Automated WhatsApp Business API delivery.
- QR ordering from another device.
- Multi-register or multi-outlet support.
- Advanced inventory accounting.
- Customer loyalty programme.

### 3.3 Explicit non-goals

- Any UI framework other than the approved PyQt6 (Qt Widgets) stack.
- Public internet hosting or a cloud database.
- Real payment processing or payment gateway integration.
- Automated SMS/WhatsApp provider integration in the MVP.
- Payroll, supplier purchasing or full accounting.
- AI features.
- Multi-branch operations.

---

## 4. Roles, authentication and authorization

| Role | Permissions |
|---|---|
| OWNER | Manage users, menu, prices, coupons, reports, shifts, backups and all orders |
| STAFF | Open/close own shift, create counter orders, checkout, apply permitted discounts, view authorized order history and reprint invoices |
| KITCHEN | View the kitchen queue, update preparation status, reject eligible orders with a reason, update product availability |

### 4.1 Security rules

- No public admin registration.
- Only an authorized owner can create users, assign roles, manage prices and issue coupons.
- Store passwords/PINs as salted password hashes using an appropriate password-hashing method such as PBKDF2-HMAC with per-user random salt.
- Never store plaintext credentials or ship production default credentials.
- Add login attempt throttling/backoff.
- Enforce authorization in the service layer for every sensitive action; hiding a button is not authorization.
- Validate all inputs at the service boundary.
- Use parameterized SQL for every query involving variable values.
- Use database constraints and transactions to protect data integrity.
- Do not expose secrets or sensitive customer information in logs, error messages or the pickup board.
- Treat user-entered text, imported data and future external content as untrusted.
- Do not execute user-provided strings as Python or SQL.
- Local desktop security has limits: anyone with unrestricted access to the machine, application source and database file may tamper with local data. Do not claim server-grade tamper resistance.

---

## 5. Core workflows

### 5.1 Counter order and checkout

1. Staff signs in and opens an active shift.
2. Staff selects dine-in or takeaway.
3. Staff adds products, sizes and supported modifiers.
4. Staff reviews quantities and cart lines.
5. Staff optionally applies an authorized normal discount and/or an eligible cafe coupon, subject to discount stacking rules configured by the owner.
6. The application recalculates all prices and taxes using authoritative database values and trusted business logic.
7. Staff records Cash, UPI or Card as the payment method. No real payment gateway is used.
8. Staff selects the customer's invoice preference: printed, email, WhatsApp-assisted, or printed plus digital.
9. The application validates the order, coupon, shift and payment and commits the order, line items, payment and coupon redemption atomically.
10. The application generates and saves the PDF invoice.
11. Printing or online delivery is attempted separately. A delivery failure does not erase or reverse the completed sale.

### 5.2 Invoice preference and delivery

At checkout, ask the customer how they want the invoice:
- **Printed:** Generate PDF and send it to the configured printer through the operating system's print workflow.
- **Email:** Collect and validate the email address, then send the invoice PDF using SMTP settings configured by the owner.
- **WhatsApp:** Collect and validate the phone number, open a WhatsApp chat with a prepared message, and let staff attach the generated PDF and send it manually.
- **Printed + digital:** Perform the selected print action and one digital option.

Requirements:
- Do not require an email address or phone number when the customer chooses print-only.
- Collect only the contact detail needed for the chosen delivery method.
- Tell the customer if delivery is manual or depends on internet/configuration.
- Store delivery method, destination, attempt time and status where appropriate.
- Do not store SMTP passwords in source code or the database in plaintext. Use environment/configuration secrets and document setup.
- Email failure must be recorded and shown clearly, with a retry option.
- WhatsApp handoff is not proof of delivery. Mark it as `HANDED_OFF` or `PENDING_MANUAL_SEND`, not `DELIVERED`.
- Do not invent a hosted invoice URL. The MVP is local; it can attach a PDF to email. WhatsApp requires the operator to attach the local PDF manually.
- If no SMTP configuration exists, disable email delivery with a clear explanation rather than pretending it works.

### 5.3 Coupon issue and redemption

Coupons are created and issued by Brew & Bite only. A coupon may be physical (printed code/card) or digital (message, email or digital card), but both use the same database-backed code.

Owner issuance fields:
- Unique coupon code (generated securely; normalized for case/whitespace).
- Discount type: percentage or fixed amount.
- Discount value.
- Optional maximum discount for percentage coupons.
- Optional minimum order subtotal.
- Valid-from and expiry date/time.
- Active/disabled state.
- Issued-to note or customer reference (optional and privacy-minimized).
- Issuance channel: physical or digital.
- Issued by and issued timestamp.

Redemption rules:
- Every coupon code must exist in the database and have been issued by the cafe.
- Each coupon can be successfully redeemed **once only**.
- A coupon must be active, within its validity period and meet its minimum-spend/eligibility rules.
- Validate the coupon again inside the checkout transaction.
- Enforce one-time use with a database uniqueness constraint on the redemption record, not only a UI check.
- Coupon redemption and order/payment creation must be atomic. If checkout fails, the coupon must remain unused.
- Concurrent or repeated attempts must not redeem the same coupon twice.
- Record the order, coupon, discount amount, staff member and redemption timestamp.
- Never allow staff to create arbitrary coupon codes or change coupon value.
- Owner can disable an unredeemed coupon. Do not delete redemption history.
- Define and test whether coupon discounts can stack with manual discounts. Default MVP rule: **do not stack** unless owner configuration and specification are explicitly updated.

Suggested tables: `coupons`, `coupon_redemptions`. A unique constraint on `coupon_redemptions.coupon_id` enforces one successful redemption per coupon.

### 5.4 Kitchen workflow

- Kitchen user sees active orders oldest-first.
- Status flow: `PENDING` → `PREPARING` → `READY` → `COMPLETED`.
- Eligible rejection requires a reason and audit record.
- Rejected/cancelled orders must not be counted as completed sales.
- Pickup display shows order number and status only; do not expose phone/email.

### 5.5 Owner workflow

- View date-filtered sales KPIs.
- Review payment method totals, discounts, tax and refunds/reversals separately.
- Manage products, sizes, modifiers and availability.
- Issue, disable and inspect coupons and redemption history.
- View shifts and cash variance.
- Export daily report as PDF and CSV.
- Create and restore backups using a safe SQLite-aware procedure.

---

## 6. Functional requirements

### FR-01 — Menu management

Menu items include ID, name, category, description, base price in paise, preparation estimate, availability and active status. Owner manages products/prices; kitchen may update availability but cannot change prices.

### FR-02 — Product customization

Support sizes and selected modifiers such as milk choice and extra espresso shots. Each priced modifier has a price in paise. Snapshot product name, size, selected modifiers and prices on the order line so old invoices remain accurate after menu changes.

### FR-03 — Cart

Support add, quantity update and remove. Prevent zero/negative quantities and unreasonable values. Different customizations of the same product are separate lines.

### FR-04 — Pricing, discount and GST

- Use integer paise for stored monetary values and `Decimal` for calculations.
- Do not use SQLite `REAL` or binary floating-point for money.
- Retrieve authoritative prices from the database; never trust prices supplied by UI widgets.
- Discount calculation must validate type, amount, limits, authorization and eligibility.
- GST rates must be configurable and clearly labelled as project assumptions pending coordinator/business confirmation.
- For the demonstration, an intra-state example may use 5% total GST split into 2.5% CGST and 2.5% SGST, but do not hard-code this as universally applicable tax advice.
- Document the order of discount and tax calculation and test it.
- Store invoice tax and discount snapshots.

### FR-05 — Coupon management

Implement the owner issue/disable/list workflow and one-time coupon redemption defined in Section 5.3. Coupon issuance and redemption must be auditable and protected by role permissions.

### FR-06 — Checkout and payments

- Support Cash, UPI and Card as recorded payment methods only.
- No real payment gateway or payment verification is implied.
- Store payment records separately from orders.
- MVP supports one payment method per order unless explicitly expanded.
- Checkout must be atomic: order, order lines, payment and coupon redemption either all commit or all roll back.
- Recheck prices, availability, shift state, permissions and coupon status inside the transaction.
- Prevent duplicate checkout/payment submissions.

### FR-07 — Invoice generation and delivery

- Generate a PDF invoice with unique invoice/order number, date/time, item snapshots, quantities, subtotal, discount, coupon details where applicable, tax breakdown, total, payment method and cafe details.
- Save invoices in a predictable local output directory.
- Support print and reprint.
- Offer printed, email, WhatsApp-assisted or combined delivery choices.
- Email uses configurable SMTP and sends the PDF attachment.
- WhatsApp-assisted delivery opens a prepared chat; staff attaches and sends the PDF manually.
- Track delivery attempt/status accurately.
- Invoice generation or delivery failure must not silently change a committed sale.
- Do not store unnecessary customer contact details.

### FR-08 — Order history

Authorized staff/owner can search by order number/date and reprint. Access to customer contact details must be limited to roles that need them.

### FR-09 — Kitchen and pickup

Implement the status flow and read-only pickup display described in Section 5.4.

### FR-10 — Shifts

- Staff opens a shift with opening cash.
- Closed shifts cannot accept new orders.
- Closing records actual cash and calculates expected cash.
- Expected cash = opening cash + cash payments − cash refunds, plus/minus any explicitly recorded cash movements.
- Variance = actual closing cash − expected cash.
- UPI/card payments are excluded from physical cash reconciliation.

### FR-11 — Reports

Daily report distinguishes gross item sales, discounts, taxable sales, tax components, completed sales, refunds/reversals, payment method totals and order counts. Exclude rejected/cancelled orders from completed sales. Export PDF and CSV.

### FR-12 — Backup and restore

Use SQLite's backup API or another WAL-safe backup method. Do not blindly copy only the main database file while WAL mode is active. Document backup location, restore procedure and validation.

### FR-13 — UI assets

- Use only assets explicitly marked **Free** on Magnific.com and whose individual licence permits the intended project use.
- Select formats according to purpose:
  - **JPG/JPEG, WebP or PNG:** product photographs such as latte, cappuccino, espresso, bakery and food menu images.
  - **SVG:** interface icons, simple illustrations and decorative vector graphics.
- Do not use paid/premium assets.
- Prefer optimized, appropriately sized local image files. Do not fetch product images from external URLs at runtime.
- Keep product images visually consistent: use planned aspect ratios, predictable crops, suitable resolution and non-distorting scaling. Missing or failed images must fall back gracefully without breaking the menu layout.
- Avoid oversized files that slow menu loading. Resize/compress copies for the application while retaining the original downloaded asset and its licence record as appropriate.
- Keep the original asset name, source URL, creator/author, download date, format and licence/attribution details in `assets/ATTRIBUTION.md`.
- Retain the licence certificate/document where available.
- Include required attribution in an appropriate credits/about area and project documentation.
- Use assets as supporting UI content, not as the Brew & Bite logo or a third-party trademark.
- If a suitable free asset is unavailable, use a simple original PyQt6-drawn shape or text label; do not silently use a paid asset.
- Verify the current asset-specific licence and permitted use before adding each asset. The source site's general rules do not replace the individual asset licence.

---

## 7. Suggested database design

Use normalized tables with foreign keys and constraints. Exact schema can evolve through reviewed migrations.

| Table | Purpose |
|---|---|
| `users` | User accounts, role and password hash/salt |
| `shifts` | Staff shifts and cash reconciliation |
| `categories` | Menu categories |
| `menu_items` | Products and base prices |
| `product_sizes` | Size options and price adjustments |
| `modifier_groups` | Modifier group rules |
| `modifiers` | Modifier options and price adjustments |
| `orders` | Order header, status, totals and customer invoice preference |
| `order_items` | Historical line snapshots |
| `order_item_modifiers` | Historical selected modifier snapshots |
| `payments` | Payment method, amount and status |
| `coupons` | Cafe-issued coupon definitions and status |
| `coupon_redemptions` | One-time redemption record; unique coupon constraint |
| `invoice_deliveries` | Method, destination, status and attempt timestamps |
| `settings` | Cafe details, tax settings and preferences |
| `audit_logs` | Sensitive actions such as price changes, coupon issuance/redemption and role changes |

### 7.1 Data integrity requirements

- Enable SQLite foreign keys on every connection.
- Use parameterized SQL.
- Use appropriate unique/check constraints and indexes.
- Use explicit transactions for financial workflows.
- Preserve historical product, modifier, coupon and tax snapshots.
- Use UTC timestamps in storage where practical and display local time consistently.
- Avoid storing customer contact details unless needed for the chosen invoice delivery; define retention/cleanup policy.
- Keep audit logs for privileged actions without logging passwords, tokens or unnecessary personal data.

---

## 8. UI/UX direction

Use an independent premium cafe visual identity:
- Forest green `#006241`
- Deep green `#1E3932`
- Warm cream `#F5F3EF`
- White `#FFFFFF`
- Soft gold `#CBA258`
- Charcoal `#242424`

Screens:
1. Login
2. Staff dashboard / POS
3. Menu and product customization
4. Cart and checkout
5. Invoice preference and delivery result
6. Order history
7. Kitchen queue
8. Pickup board
9. Owner dashboard
10. Menu and modifier management
11. Coupon management
12. Shift and daily reports

Prioritize clear typography, readable prices, visible totals, keyboard-friendly controls and understandable error messages. Do not sacrifice accessibility for decoration.

---

## 9. Non-functional requirements

- **Reliability:** Financial transactions must be atomic.
- **Security:** Enforce authorization and validation in service logic.
- **Maintainability:** DRY, modular, object-oriented code with clear responsibilities.
- **Readability:** Meaningful names, type hints where useful, docstrings and purposeful comments.
- **Performance:** Local menu/cart operations should feel immediate for a single outlet.
- **Recoverability:** Safe backup and documented restore.
- **Privacy:** Collect only contact details needed for invoice delivery.
- **Offline operation:** Core counter operations must not depend on online delivery.
- **Testability:** Business logic should be testable without launching PyQt6 screens.

---

## 10. Development sequence and milestones

The original six-day schedule is superseded. Use the following 10 milestone sequence; adjust estimates based on actual progress, not by skipping tests.

1. **Foundation:** repository, environment, PyQt6 shell, SQLite connection/schema, seed data.
2. **Authentication:** users, roles, hashing, service-layer authorization.
3. **Menu:** categories, products, sizes and modifiers.
4. **Cart and pricing:** quantities, snapshots, Decimal/paise calculations, GST.
5. **Coupons:** owner issuance, validation, one-time redemption and transaction tests.
6. **Checkout and payments:** atomic order/payment workflow, duplicate-submit protection.
7. **Invoices:** PDF, print/reprint, email configuration and WhatsApp-assisted handoff.
8. **Kitchen and shifts:** order status, pickup board, opening/closing and reconciliation.
9. **Reports and hardening:** daily PDF/CSV, backup/restore, security and integration tests.
10. **Finalization:** bug fixes, documentation, demo data, end-to-end acceptance test and presentation.

Do not move a milestone to Done until its acceptance checks have actually passed. If an item is blocked or partially implemented, record that honestly in `milestones.md` and append details to `progress.md`.

---

## 11. Testing and acceptance checklist

- [ ] Application starts using PyQt6 (Qt Widgets) only.
- [ ] No Tkinter, ttk, PySide6 or Streamlit dependency/import exists; PyQt6 is the desktop UI framework.
- [ ] Unauthorized users cannot perform protected service actions.
- [ ] Passwords/PINs are not stored in plaintext.
- [ ] SQL injection-style input is treated as data, not SQL.
- [ ] Negative/zero quantities and invalid discounts are rejected.
- [ ] Prices and totals are recalculated by trusted business logic.
- [ ] Monetary calculations use paise/Decimal.
- [ ] Failed checkout rolls back order, payment and coupon redemption.
- [ ] Duplicate checkout does not create duplicate payment/order records.
- [ ] A coupon not issued by the cafe is rejected.
- [ ] A coupon can be redeemed once only, including concurrent/repeated attempts.
- [ ] Expired/disabled/ineligible coupons are rejected.
- [ ] Coupon stacking follows the configured rule.
- [ ] Historical invoices remain unchanged after menu price edits.
- [ ] Print-only checkout does not require customer contact details.
- [ ] Email failure is visible and does not undo the sale.
- [ ] WhatsApp handoff is not falsely marked delivered.
- [ ] Kitchen/pickup screens do not expose customer contact information.
- [ ] Daily report totals reconcile with database transactions.
- [ ] Backup and restore are tested.
- [ ] Magnific assets are free SVGs with recorded license/attribution.
- [ ] Documentation and progress records reflect actual tested work.

---

## 12. AI-assisted development protocol

The student remains responsible for understanding, running and testing the application. AI may assist with planning, explanations, scaffolding, code review and debugging.

For each task, AI must:
1. Read the relevant requirements in `SPEC.md`.
2. Read `AGENTS.md`.
3. Read `milestones.md` to identify the current approved next task.
4. Inspect the existing implementation before editing.
5. Explain the plan, affected modules and acceptance criteria.
6. Reuse existing code where appropriate and avoid duplication.
7. Implement one logical unit at a time.
8. Run relevant tests and report actual results.
9. Append a dated entry to `progress.md` after meaningful work.
10. Update `milestones.md` only to reflect verified current status.

`progress.md` is append-only history. Never rewrite, truncate, summarize over, or delete earlier entries. `milestones.md` is the concise current-state tracker and may be updated as work progresses. Neither file is permission to invent completed work.

---

## 13. References and licensing notes

Magnific's published documentation indicates that free assets require attribution, that available formats vary by asset, and that SVG availability must be checked on the individual resource. Keep the specific license for every downloaded asset.

- Magnific downloads: https://www.magnific.com/ai/docs/downloading-content
- Magnific file formats: https://www.magnific.com/ai/docs/file-formats
- Magnific licenses and attribution: https://www.magnific.com/ai/docs/licenses-attribution
- Magnific digital usage rights: https://www.magnific.com/ai/docs/usage-rights-digital

This specification is a student project design, not legal, tax or payment compliance advice. Confirm actual GST treatment and operational policies with the project coordinator or an appropriately qualified person before real-world deployment.
