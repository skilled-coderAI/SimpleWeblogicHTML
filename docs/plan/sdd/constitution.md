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

- **Problem**: When visitors open the existing index page of the customer's site, they want to see a more stylish, visually appealing page that greets them with a message such as "Hi, Good Morning!" in green text, so they feel welcomed and the page reflects well on the organisation. The domain is a small visual and content change to an existing web page. The request names no regulations and no systems to connect to.
- **Stack**: HTML, CSS and the existing site's language
- **Frameworks**: Plain CSS (flexbox/grid), no new library
- **Storage**: None added; page content and configuration stay in the existing repository and hosting, encrypted at rest and backed up
- **Runtime target**: The site's existing hosting and region, unchanged, served over TLS
- **Plan id**: `02634743-ead6-4731-b0b0-f87379ba16c6`
