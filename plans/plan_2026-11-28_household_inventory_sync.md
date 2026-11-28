# Plan — Household Inventory Repository Sync

Status: COMPLETE
Created: 2026-11-28

## Goal
Bring the public `poetrydiva82/Household-Inventory` repository up to date with the current household inventory work and add a project-specific `AGENTS.md` adapted from `poetrydiva82/agent-rules/AGENTS.md`.

## Acceptance criteria
- Inspect and preserve the existing default branch and files.
- Add project-specific agent instructions based on the master template, keeping the template's safety and workflow sections while filling in inventory-specific configuration.
- Update the README, status document, and dated changelog so they distinguish discussion, live Google Sheets behavior, and work not yet present in the repository.
- Record the current spreadsheet UI and shopping-list behavior accurately.
- Require every agent to tag its own changelog entry and new commits; tag Codex's current work.
- Keep the private workbook URL, household identities, inventory contents, secrets, and personal contact information out of this public repository.
- Verify the resulting files and commit on the requested repository branch.

## Scope and owned paths
- `AGENTS.md`
- `README.md`
- `docs/PROJECT_STATUS.md`
- `CHANGELOG.md`
- `plans/plan_2026-11-28_household_inventory_sync.md`

## Exclusions
- Do not copy unrelated Appliance Timer label assets into this repository.
- Do not claim that an app, backend, deployment, SMS notifications, or automated testing exists when it is not in the repository.
- Do not publish the private Google Sheet or change its sharing settings.
- Do not invent an app framework or build workflow.

## Baseline and findings
- Repository: `poetrydiva82/Household-Inventory`
- Branch: `main`
- Baseline commit: `1c61ec52615344c93288826482d1ac388ca2a9ef`
- Baseline tree contains only `README.md`; no source code, app build, or test configuration is present.
- The current working inventory implementation is a private Google Sheets workbook. It now has a Home dashboard and an auto-updating Shopping List, with category tabs and status/date formulas.
- The requested rules template is `poetrydiva82/agent-rules/AGENTS.md`.

## Risks and dependencies
- The repository is public, while the working spreadsheet is private. Documentation must describe behavior without embedding workbook identifiers or household data.
- The repository has no established application stack or deployment workflow; later implementation should inspect requirements and choose one only when directed.

## Verification
- Compare repository contents before and after changes.
- Read back the added and updated Markdown files from GitHub.
- Confirm the default branch points to the new commit and no private data or unsupported implementation claims were added.

## Current state
- Added the project-specific agent agreement, project status, README summary, dated changelog, and agent attribution rules.
- Read back repository files and confirmed the documented workbook behavior, QR-code continuity, and public/private data boundary.
- Tagged current Codex work in the changelog and used the agent-name prefix for follow-up commits.
- Repository documentation is current as of 2026-11-28. No application source code, backend, notifications, or deployment existed to sync.
