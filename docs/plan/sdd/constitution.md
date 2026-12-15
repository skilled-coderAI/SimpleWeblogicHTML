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

- **Problem**: When the customer's visitors open the customer's site, they want to see a simple index page that greets them with the text "good morning" in red, so the customer can prove the idea with the thinnest working page. This is a single static web page with no personal data, no named regulations and no systems to connect to.
- **Stack**: HTML and CSS
- **Storage**: None. The page is one static file with no database or backend service.
- **Runtime target**: One static file host serving HTTPS from a single pinned region, chosen because the request names no host, region or uptime need. The region is to be confirmed with the customer.
- **Plan id**: `4e524bb2-1be3-45c3-8f20-4e14cac42558`
