# Household Inventory — Project Status

Updated: 2026-11-28

Agent contributions are tagged in the dated changelog; new commits should use the same agent-name prefix.

## Current implementation

The working inventory system is a private Google Sheets workbook. QR labels open the relevant inventory tab. A standalone app or backend is not part of this repository yet.

The workbook now includes:
- **Home:** a compact overview with counts for shopping-list items, expired items, and items marked for restock, plus quick links to the inventory sections.
- **Shopping List:** a live formula-driven list that pulls items needing replacement.
- **Inventory sections:** Spices, Grab & Go, Pasta, Rice & Beans, Canned Food, Tea, Coffee & Other Drinks, Bread, Chips, Cereal, Crackers & Cookies, and Meals & Sides.

## Status and shopping-list behavior

For the nine non-spice pantry sections:
- **Days Remaining** is calculated from Best By Date and the current date.
- **Freshness Status** shows **Expired** after the best-by date, **Use Soon** at 30 days remaining or fewer, **Fresh** when more than 30 days remain, and **No date** when no date is entered.
- The **Restock?** field accepts **No**, **Soon**, or **Yes**.
- The Shopping List includes an item if its freshness status is **Expired**, Restock? is **Soon** or **Yes**, or Amount contains an “almost empty,” “empty,” or “last one” marker.
- **Use Soon** by itself does not add an item to the Shopping List. Mark it for restock when appropriate.
- The list stops showing an item after its source status or amount is updated so it no longer meets a trigger.

The Spices tab retains its existing category-specific shelf-life calculations and has its own Restock? field. Expired spices and spices marked for restock appear on the shared list.

## What is and is not in this repository

**Present in the live workbook:** category tracking, date-based freshness, a Home overview, and an automatically calculated shopping list.

**Present in GitHub:** project documentation, a dated changelog, project plan, and agent guidance only.

**Not present or verified here:** a standalone mobile app, app source code, backend, push/SMS/email alerts, or a deployment pipeline. Google Sheets formulas update spreadsheet values; they do not send expiry notifications by themselves.

The live workbook remains private. Its URL, ID, household data and item rows are intentionally not recorded in this public repository.

## Next step

Continue with the spreadsheet workflow for household use. If a standalone app is later requested, first choose its requirements and technology, then create a plan and implement it in this repository. Do not assume a paid service or an existing app deployment.
