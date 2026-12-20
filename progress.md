# Brew & Bite — Progress History

> Append-only project journal. Add new entries at the bottom. Never overwrite or delete earlier entries.
> This file records what happened; it does not decide the next implementation task. See `milestones.md` for current verified status.

---

## 2026-12-20 — Documentation baseline and scope revision

**Type:** Planning / specification update  
**Implementation status:** No application feature is claimed as implemented by this entry.

### Decisions recorded
- Confirmed PyQt6 (Qt Widgets) as the only UI framework. Tkinter, ttk, PySide6 and Streamlit are excluded.
- Confirmed Python, SQLite3 and ReportLab as the required application stack.
- Added customer invoice preference: printed, email, WhatsApp-assisted, or printed plus digital.
- Defined email as configurable SMTP delivery. WhatsApp is a manual handoff in the MVP: open a prepared chat and have staff attach/send the locally generated PDF. No automatic delivery is claimed.
- Added cafe-issued physical/digital coupons with database tracking and a one-time redemption limit.
- Coupon validation/redemption must be enforced by a database uniqueness constraint and an atomic checkout transaction.
- Restricted visual assets to Magnific.com assets explicitly marked Free and downloaded as SVG, with asset-specific license checks and required attribution.
- Established `progress.md` as append-only history and `milestones.md` as the concise current-state tracker.
- Consolidated DRY, modular/OOP design, service-layer authorization, SQL parameterization, financial integrity, testing and student-learning rules.

### Files created or revised in this documentation pass
- `SPEC.md` — consolidated product requirements and technical decisions.
- `AGENTS.md` — Codex engineering, security and workflow rules.
- `progress.md` — this initial historical entry.
- `milestones.md` — initial verified project status.

### Verification
- Documentation consistency reviewed as a set.
- No application code has been implemented or executed as part of this documentation update.
- No milestone for application functionality is marked complete.

### Next step
Ask Codex to read all four project documents, inspect the actual repository (without changing code), report any contradictions or missing decisions, and propose the first implementation task. Wait for approval before coding.

## 2026-12-20 — UI asset format policy clarified

**Type:** Specification clarification  
**Implementation status:** No application feature is claimed as implemented by this entry.

### Decision
- Magnific MCP will not be integrated.
- Free Magnific assets may be selected manually when needed.
- Raster formats (JPG/JPEG, WebP and PNG) are permitted for product photography, such as coffee, bakery and food menu images.
- SVG remains preferred for interface icons, vector illustrations and decorative graphics.
- Assets must be free, individually licensed for the intended use, locally stored, optimized and attributed.
- UI layout must use consistent image sizing/cropping, non-distorting scaling and graceful placeholders so images do not break the interface.

### Files revised
- `SPEC.md` — FR-13 asset requirements updated.
- `AGENTS.md` — Magnific asset handling rules updated.

### Verification
- Documentation updated. No asset has yet been downloaded or integrated into the application.

## 2026-12-20 — Desktop UI framework decision changed to PyQt6

**Type:** Architecture decision  
**Implementation status:** UI framework selected; application UI is not yet implemented.

### Decision
- PyQt6 with Qt Widgets is now the sole desktop UI framework.
- Tkinter, ttk, PySide6 and Streamlit are excluded.
- Prefer Qt layouts, signals/slots and reusable focused widgets.
- PyQt6 licensing (GPLv3 or commercial) must be considered before distributing the application.

### Verification
- Documentation updated only. PyQt6 has not yet been installed and no application UI has been implemented or tested.

## 2026-12-20 — Documentation contradiction corrected

- Corrected contradictory wording in the documentation that incorrectly listed PyQt as prohibited.
- Current and authoritative UI decision remains PyQt6 (Qt Widgets) only.
- Tkinter, ttk, PySide6 and Streamlit are prohibited.
- No implementation status changed; PyQt6 application code remains unimplemented and untested until verified.
