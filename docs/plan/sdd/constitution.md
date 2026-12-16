# Project Constitution

These are the non-negotiable principles that govern every change made to this codebase. Any task, PR, or refactor that violates a principle below MUST be rejected at review.

## I. Specification First

Every feature begins with a written `spec.md` describing the user-facing WHAT and WHY. Implementation may only start after the spec is approved.

## II. Plan Before Code

Each spec has a matching `plan.md` describing the technical HOW: architecture, stack, data model, and contracts. The plan is the source of truth for engineers and downstream coding agents.

## III. Contracts Are Law

API endpoints and entity schemas defined under `contracts/` and `data-model.md` MUST NOT drift. Any change requires updating the contract first and regenerating dependent code.

## IV. Test-Backed Acceptance

Every task in `tasks.md` carries acceptance criteria. A task is only 'done' when an automated check (test, type-check, lint, or contract assertion) verifies its acceptance criteria.

## V. Traceability

Every line of production code must be traceable to a task, every task to a plan section, every plan section to a spec requirement, and every requirement to the original business problem captured below.

## Project Identity

- **Problem**: When the owner and visitors of the customer's existing website, a static site served from an Oracle WebLogic server, find its look very old, they want the user interface refreshed to a modern, current-day visual style, so the site feels up to date. Only the visual appearance changes: the current framework is kept, and existing screens, features and behaviour stay as they are. Domain: visual refresh of an existing static web site on Oracle WebLogic, delivered to production grade.
- **Stack**: HTML and CSS (static site, no new language or framework)
- **Frameworks**: Existing Java web application packaging for Oracle WebLogic (WEB-INF/web.xml, WEB-INF/weblogic.xml), unchanged
- **Storage**: None: static files only; no database or backend service from the list is needed
- **Runtime target**: The customer's existing Oracle WebLogic server, same region, installed through the WebLogic Console
- **Plan id**: `a597fee3-3790-4619-b38a-78c72226bba7`
