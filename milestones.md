# Brew & Bite — Current Milestones

**Purpose:** This is the concise, current-state tracker for Codex. Use it to decide the next approved task.  
**Last reviewed:** 2026-12-20  
**Rule:** Status must reflect inspected code and executed test evidence, not plans or assumptions.

## Status definitions

- `NOT STARTED` — no implementation exists.
- `IN PROGRESS` — implementation is underway but acceptance checks are incomplete.
- `BLOCKED` — cannot proceed until a dependency or decision is resolved.
- `NEEDS FIX` — implementation exists but tests/acceptance checks fail.
- `DONE` — acceptance checks have passed and evidence is recorded.

## Documentation

| Item | Status | Evidence / notes |
|---|---|---|
| SPEC.md consolidated requirements | DONE | Documentation baseline created 2026-12-20. |
| AGENTS.md engineering/security rules | DONE | DRY, modular/OOP, security, testing and workflow rules documented. |
| progress.md append-only journal | DONE | Initial documentation entry added. |
| milestones.md current-state tracker | DONE | Initial tracker created. |
| Repository inspected by Codex | NOT STARTED | Codex must inspect actual files before coding. |

## Application milestones

| # | Milestone | Status | Exit criteria |
|---:|---|---|---|
| 1 | Foundation and PyQt6 application shell | NOT STARTED | Environment, app entry point, PyQt6 (Qt Widgets) shell, SQLite connection/schema and seed data run successfully. |
| 2 | Authentication and role authorization | NOT STARTED | Secure credential hashing, login throttling and service-layer role checks pass tests. |
| 3 | Menu, sizes and modifiers | NOT STARTED | Owner-managed menu data loads from SQLite; staff can select supported configurations. |
| 4 | Cart and pricing | NOT STARTED | Quantity validation, price snapshots, paise/Decimal calculations, discount and configured GST tests pass. |
| 5 | Cafe-issued coupons | NOT STARTED | Owner can issue/disable coupons; invalid/expired coupons fail; a coupon can be redeemed once only; rollback and duplicate-attempt tests pass. |
| 6 | Checkout and payment records | NOT STARTED | Atomic order/order-line/payment workflow; duplicate checkout prevention and rollback tests pass. |
| 7 | Invoices and delivery choices | NOT STARTED | PDF, print/reprint, configurable email, WhatsApp manual handoff and truthful delivery status work. |
| 8 | Kitchen, pickup and shifts | NOT STARTED | Status workflow, privacy-safe pickup board and cash reconciliation work. |
| 9 | Reports, backup and hardening | NOT STARTED | Daily PDF/CSV reconciles; backup/restore and security/integration tests pass. |
| 10 | Final documentation and demo | NOT STARTED | End-to-end acceptance tests pass; README and demo procedure are complete. |

## Current approved next task

**Task 0 — Repository review only (no code changes yet).**

Codex must:
1. Read `SPEC.md`, `AGENTS.md`, `progress.md` and this file completely.
2. Inspect the existing repository and report its current files, dependencies and implementation state.
3. Check for contradictions, missing decisions or scope risks.
4. Confirm the UI stack is PyQt6 (Qt Widgets) only, with no Streamlit or other unapproved GUI framework.
5. Propose a minimal folder structure and the first implementation task.
6. Do not create or modify application code until the student approves the plan.

## Known decisions / constraints

- UI: PyQt6 (Qt Widgets) only. Tkinter, ttk, PySide6 and Streamlit are prohibited.
- Database: SQLite3, local-first.
- PDF: ReportLab.
- Money: integer paise for storage; `Decimal` for calculations.
- Coupon: cafe-issued only; one successful redemption per coupon; enforce in DB and transaction.
- Invoice choices: print, email, WhatsApp-assisted manual PDF attachment, or print plus digital.
- No automatic SMS/WhatsApp API in MVP.
- Assets: free Magnific assets may be used in supported image formats, subject to individual asset licence and attribution.
- `progress.md` is append-only. Never rewrite previous entries.
- Update this tracker only when status is supported by code inspection and test evidence.

## Documentation clarification — 2026-12-20

- Magnific MCP: not being integrated.
- Asset policy: free Magnific JPG/JPEG, WebP and PNG permitted for product photos; SVG for icons/vector graphics.
- Assets must be individually licence-checked, attributed, stored locally and optimized.
- This is a documentation decision only; no assets have been added yet.

## Architecture decision — 2026-12-20

- Selected UI framework: PyQt6 with Qt Widgets.
- Tkinter, ttk, PySide6 and Streamlit are prohibited.
- No PyQt6 application code has been implemented or tested yet.
