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

- **Problem**: When the customer wants a public web presence, they want a stylish personal landing page about themselves, so visitors get a good first impression. The page replaces the existing placeholder "Hello world" page in the existing static site that is deployed to a WebLogic server's document root, and it uses placeholder content rather than the customer's own data, accounts or content. The domain is a read-only static personal website on Oracle WebLogic; no regulation is named and no personal data is collected.
- **Stack**: HTML and CSS (static files, no framework, no build step)
- **Storage**: None: static files in the repository, served from the existing WebLogic web application. No backend service from the list is needed.
- **Runtime target**: The customer's existing Oracle WebLogic Server, one region, deployed manually through the WebLogic Console. The WebLogic version is not known; the plan assumes any release that already runs the existing site, and no version-specific feature is used. The document root is the existing web application with context root '/' (repo-4).
- **Plan id**: `a6f73cf7-9d5a-42ef-8fb7-06bbee9fcc0c`
