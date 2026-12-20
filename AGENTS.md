# AGENTS.md — Codex Development Instructions

## 1. Authority and project files

- `SPEC.md` defines product scope, requirements, technology choices and acceptance criteria.
- `AGENTS.md` defines how you must work and the engineering/security standards.
- `milestones.md` is the current verified implementation state and the source for choosing the next approved task.
- `progress.md` is an append-only chronological history for the student. It is not the source of truth for what to implement next.
- If these files conflict, stop and explain the conflict. Do not silently choose one, rewrite requirements or invent a resolution.
- Do not modify requirements without explicit approval.

## 2. Mandatory technology restrictions

- Python 3.10+.
- PyQt6 (Qt Widgets) for the desktop UI.
- SQLite3 for local persistence.
- ReportLab for PDF generation.
- `Decimal` and integer paise for money.
- Standard-library email/SMTP support may be used for configurable email delivery.
- Do not use Streamlit.
- Do not use Tkinter, ttk, PySide6, Streamlit or combine GUI frameworks.
- Do not introduce paid APIs, cloud databases or paid services without approval.
- Core POS checkout must work offline.

## PyQt6 licensing and UI rules

- Use PyQt6 with Qt Widgets as the only desktop UI framework.
- Do not introduce Tkinter, ttk, PySide6, Streamlit or another GUI framework.
- Prefer Qt layouts over fixed pixel positioning so the interface resizes correctly.
- Use signals and slots for communication between widgets and application services.
- Keep business logic out of widget classes; UI components call services.
- Build reusable widgets with focused responsibilities and understandable interfaces.
- Review and comply with PyQt6 GPLv3/commercial licensing terms before distribution.

## 3. Specification-driven workflow

Before every task:
1. Read the relevant `SPEC.md` sections.
2. Read this `AGENTS.md`.
3. Read `milestones.md` and identify the first approved incomplete/unblocked milestone or the explicitly assigned task.
4. Inspect the existing code and tests before proposing edits.
5. State the goal, requirements, dependencies, files likely to change and acceptance criteria.
6. Identify security, privacy, financial-integrity and failure-mode implications.
7. Ask a concise clarification if a requirement is genuinely ambiguous or contradictory.

Do not start a new feature while the current milestone has failing tests or unresolved blockers, unless the student explicitly reprioritizes it.

## 4. DRY and maintainable engineering

- Follow DRY: avoid duplicated business rules, validation, calculations, SQL workflows and formatting logic.
- Reuse existing functions/classes/services when they are genuinely appropriate.
- Keep each business rule in one authoritative place.
- Do not create a giant generic helper or abstraction solely to reduce line count.
- Prefer clear, maintainable code over clever or compressed code.
- Use modular, object-oriented design where it improves separation of responsibilities.
- Apply single responsibility, encapsulation and composition sensibly.
- Avoid giant classes/functions, circular imports and unnecessary inheritance.
- Keep PyQt6 event handlers thin. They should call services rather than contain pricing or database logic.
- Separate UI, services, models, repositories/database, reports, configuration and tests.
- Do not duplicate SQL in UI modules.

## 5. Code quality

- Use meaningful names, consistent formatting and PEP 8 conventions where practical.
- Add type hints to important functions and methods.
- Add docstrings for public classes/functions where useful.
- Add comments to explain non-obvious logic, important design decisions, security checks and financial calculations.
- Do not add comments that merely restate the code.
- Avoid dead code, unused imports, unexplained magic numbers and unnecessary dependencies.
- Handle expected exceptions explicitly. Do not silently swallow exceptions.
- Do not claim code works unless it was actually executed and tested.
- Identify untested assumptions and limitations.

## 6. Security — never weaken for convenience

### Authentication and authorization
- No public admin registration.
- Only authorized owner actions can create users, assign roles, change prices or issue/disable coupons.
- Hash credentials with a suitable salted password-hashing method such as PBKDF2-HMAC and a unique random salt.
- Never store plaintext passwords/PINs or log credentials.
- Implement login throttling/backoff.
- Enforce authorization in service methods for every sensitive action. Hiding a button is not authorization.
- Check the current user's permission and relevant record ownership/state before mutation.

### Database and SQL
- Use parameterized SQL for every user-controlled value.
- Never concatenate untrusted input into SQL.
- Whitelist dynamic SQL identifiers such as sort columns.
- Enable foreign keys on every SQLite connection.
- Use constraints and indexes appropriately.
- Use explicit transactions for checkout, payment and coupon redemption.
- Roll back all related writes if any step fails.
- Recheck price, availability, shift state, authorization and coupon eligibility within the transaction.
- Prevent duplicate checkout/payment submissions.

### Input validation and pricing
- Validate at the service boundary, not only in UI widgets.
- Reject negative/zero quantities, invalid discounts and unreasonable values.
- Never trust prices/totals supplied by the UI.
- Fetch authoritative prices from the database and recalculate in business logic.
- Store money as integer paise; use `Decimal` for calculations. Never use SQLite REAL for currency.
- Preserve order/invoice snapshots so menu edits do not alter past transactions.

### Coupon security
- Only coupons recorded as issued by the cafe are valid.
- Normalize and validate coupon codes.
- Enforce one-time redemption with a database uniqueness constraint and transaction, not just a UI check.
- Coupon redemption and checkout must commit or roll back together.
- Never allow staff to invent coupon values or bypass expiry/status/minimum-spend rules.
- Do not delete redemption history.

### Secrets and privacy
- Never hardcode secrets or commit real `.env` files.
- Keep `.env`, local databases, backups and private credentials out of Git where appropriate.
- Provide `.env.example` with placeholders only.
- Do not expose secrets in logs, error messages, invoices or UI.
- Collect email/phone only when needed for the customer's chosen invoice delivery.
- Do not expose contact details on kitchen/pickup displays.
- Email delivery failure must not undo a committed sale.
- WhatsApp handoff must not be represented as confirmed delivery.
- Never invent a hosted invoice URL or claim a message was sent if only a chat window was opened.

### File and AI safety
- No file uploads are in the MVP. If later approved, validate actual file content, size and allowed type; defend against path traversal.
- Never execute user-provided strings as Python, shell commands or SQL.
- If AI features are later introduced, treat prompts and external content as untrusted. AI output cannot grant permissions or bypass application controls.
- Remember that a local desktop app cannot protect data from a person with unrestricted access to its machine, source code and database.

## 7. Database and financial integrity

- Use normalized tables, foreign keys, constraints and migrations where appropriate.
- Preserve historical product, modifier, coupon, discount and tax snapshots.
- Keep order, order lines, payment and coupon redemption atomic.
- Use audit records for privileged actions such as price changes, role changes and coupon issuance/redemption.
- Do not delete completed financial records to correct mistakes; use a documented reversal/refund record.
- Use SQLite's backup API or a WAL-safe backup method. Do not blindly copy only the main DB file while WAL is active.

## 8. Magnific asset restrictions

- Use only assets explicitly marked Free on Magnific.com and whose individual licence permits the intended project use.
- Select formats by purpose:
  - JPG/JPEG, WebP or PNG for product photographs (coffee, bakery and food menu items).
  - SVG for interface icons, vector illustrations and decorative graphics.
- Do not use paid/premium assets.
- Check the individual asset page for its available download formats, licence and attribution requirements.
- Store approved assets locally; do not scrape or hotlink assets or make runtime UI depend on Magnific connectivity.
- Optimize image dimensions and file sizes. Use consistent aspect ratios/crops and non-distorting scaling; provide graceful placeholders for missing images.
- Keep asset source URL, author, download date, format and licence/attribution details in `assets/ATTRIBUTION.md`.
- Retain licence documents where available and provide required attribution.
- Do not use Magnific assets as the Brew & Bite logo/trademark.
- Never assume all assets are free or that a particular asset is available in every format.

## 9. Testing requirements

- Add unit tests for business rules, pricing, coupon validation and other reusable logic.
- Test normal, invalid, boundary and unauthorized cases.
- Test SQL injection-style input as data.
- Test rollback when checkout fails partway through.
- Test repeated and concurrent coupon redemption attempts.
- Test duplicate checkout/payment attempts.
- Test historical invoice accuracy after menu edits.
- Test print/email/WhatsApp delivery failure handling.
- Test daily report totals against database records.
- Test backup and restore.
- Run relevant tests after each logical implementation unit.
- Report exact commands and actual results. Never fabricate test results.

## 10. Progress and milestone management

After meaningful implementation or testing:
- Append a dated entry to `progress.md`. Never overwrite, truncate, reorder or delete previous entries. Add the new entry at the bottom.
- Update `milestones.md` to reflect only verified status: `NOT STARTED`, `IN PROGRESS`, `BLOCKED`, `NEEDS FIX`, or `DONE`.
- Record test evidence, changed files, known issues and next task.
- Do not mark a milestone DONE unless its acceptance checks pass.
- Do not infer progress from chat history alone; inspect code and test evidence.
- Do not treat a plan, generated code or unexecuted command as completed work.
- `milestones.md` decides the next task; `progress.md` is historical context only.

## 11. Student learning and response format

For each implementation task:
1. Explain what the feature does.
2. Explain the design and why the files are separated that way.
3. Explain important classes/functions, inputs and outputs.
4. Explain security checks and failure handling.
5. Give exact file paths and commands.
6. Give manual test steps and expected results.
7. Explain what was actually tested and what remains untested.
8. Stop and wait for student confirmation before moving to the next major milestone.

The student must understand and be able to explain the project. Do not generate the entire application at once, silently replace working files, or make unrelated changes.
