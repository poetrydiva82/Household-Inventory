# Household Inventory

A simple QR-accessible household pantry inventory and shopping list.

## Current state

The working system is a private Google Sheets workbook, with QR labels that open its inventory sections. It currently includes a Home dashboard, freshness tracking and a formula-driven Shopping List.

The GitHub repository contains project documentation and agent guidance; no standalone app source or backend has been added. See [Project Status](docs/PROJECT_STATUS.md) for the current workflow and its limits. The dated [Changelog](CHANGELOG.md) summarizes discussions and verified changes.

## How the shopping list works

An item appears when it is expired, marked `Soon` or `Yes` in `Restock?`, or its amount is marked almost empty, empty, or last one. Update the item's inventory row when it is restocked or its status changes. “Use Soon” alone does not automatically add it to the list.

## Project guidance

- Read [AGENTS.md](AGENTS.md) before making project changes.
- Keep the private workbook link, household identities and inventory rows out of this public repository.
- No app build or test commands are configured yet.
