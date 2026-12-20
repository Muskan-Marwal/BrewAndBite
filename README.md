# ☕ Brew & Bite
### Cafe Billing & Point of Sale Management System

Brew & Bite is a desktop cafe POS application planned with Python, **PyQt6 (Qt Widgets)**, SQLite and ReportLab. It aims to streamline menu-based ordering, billing, cafe-issued coupons, invoice delivery, kitchen order tracking and sales reporting.

The application follows an offline-first approach. Core business operations and records are stored locally; no paid APIs or cloud database are required.

## Planned Features

- Menu-based ordering, product sizes and modifiers.
- Cart, checkout, configurable GST and discount calculations.
- Cafe-issued physical and digital coupons with one-time redemption.
- PDF invoice generation, printing and reprinting.
- Customer-selected printed, email or WhatsApp-assisted invoice delivery.
- Kitchen order queue and preparation status.
- Owner dashboard, shift management and daily PDF/CSV reports.
- Role-based access for Owner, Staff and Kitchen.

*Features are planned and will be marked complete only after implementation and testing.*

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Application logic |
| PyQt6 / Qt Widgets | Desktop interface |
| SQLite3 | Local database |
| ReportLab | PDF invoices and reports |
| Decimal | Financial calculations |
| unittest / pytest | Testing |

No external REST APIs, paid APIs or cloud database are required for core operations. Email may use configurable SMTP. WhatsApp sharing is a manual handoff in the MVP.

## Architecture

The project uses modular, object-oriented and specification-driven development.

```text
BrewAndBite/
├── SPEC.md
├── AGENTS.md
├── README.md
├── progress.md
├── milestones.md
├── app.py
├── config/
├── database/
├── models/
├── services/
├── ui/
├── reports/
├── assets/
└── tests/
```

The UI uses Qt layouts and reusable widgets. Business rules and database operations remain outside UI classes.

## Setup

**Prerequisites:** Python 3.10+ and Git.

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd BrewAndBite
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
python app.py
```

Setup instructions will be finalized when dependencies and the application entry point are implemented.

## Design & Assets

The visual direction uses forest green, deep green, warm cream and soft gold. Free Magnific assets may be used subject to their individual licences and attribution requirements. JPG/JPEG, WebP and PNG are permitted for product photography; SVG is preferred for icons and vector illustrations. Assets are stored locally and optimized for the UI.

## Development Roadmap

1. Foundation and database.
2. Authentication and roles.
3. Menu and product customization.
4. Cart and pricing.
5. Coupon management.
6. Checkout and payments.
7. Invoice generation and delivery.
8. Kitchen management and shifts.
9. Reports, backup and testing.
10. Final integration and documentation.

- `SPEC.md` — product requirements.
- `AGENTS.md` — engineering and AI development rules.
- `progress.md` — append-only development history.
- `milestones.md` — current verified status and next task.

## Security & Engineering

The project prioritizes DRY principles, modular OOP, service-layer authorization, password hashing, parameterized SQL, database constraints, atomic financial transactions, input validation and automated testing.

## Project Status

**Current stage:** Planning and specification finalization. No application feature should be considered complete until implemented and verified.

## Licensing

PyQt6 is licensed under GPLv3 or a commercial licence. Review and comply with the applicable PyQt licence terms before distributing the application, particularly for closed-source distribution. Third-party assets retain their own licences and attribution requirements.

---

**Brew & Bite — Simplifying Cafe Operations, One Order at a Time.** ☕
