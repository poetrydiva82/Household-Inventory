# Changelog

Dated notes on project discussions and verified changes. Dates describe when the discussion or change happened; no earlier dates are inferred where the repository had no record.

## 2026-11-28 — Shopping list and Home view

**Agent:** Codex  
**Scope:** Google Sheets inventory dashboard and shopping-list workflow; Household-Inventory repository documentation.

### Discussed
- Items that are expired, nearly empty, or otherwise due for replacement should show up on a shared shopping list, with the reason visible.
- The inventory needs a simple, readable interface. The existing Spice List look is the style reference.
- Keep the current QR codes through this phase. They point directly to existing Google Sheets tabs; changing to a separate app later would require new codes unless stable redirects are put in place.

### Changed in the workbook
- Added a Home dashboard with shopping-list, expired, and restock counts plus quick links to all ten inventory sections.
- Added a formula-driven Shopping List.
- Added calculated days remaining and freshness status to the nine non-spice pantry sections.
- Added a `Restock?` dropdown with `No`, `Soon`, and `Yes` choices to those sections.
- Shopping List entries now appear for expired items, items marked `Soon` or `Yes` for restock, or amounts marked almost empty, empty, or last one.
- Set the workbook time zone to America/Chicago.

### Changed in GitHub
- Added project-specific `AGENTS.md` rules based on the owner's `agent-rules` template.
- Updated the README and added the project status, repository sync plan, and this changelog.
- Added a rule for every agent to label its own changelog entries and new commits.

### Not changed
- QR codes and their existing category destinations were left unchanged.
- No standalone application, backend, push/SMS/email notification, or deployment was added. The active inventory system remains the private Google Sheets workbook.

## Earlier setup — date not recorded here

The existing workbook already had inventory category tabs, a Spice List tracker, and QR links to the relevant tabs. The repository did not contain a dated record of when those pieces were created.
