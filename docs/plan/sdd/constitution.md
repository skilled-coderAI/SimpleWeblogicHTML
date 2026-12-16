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

- **Problem**: When people visit the existing portal page, which today only shows 'Hello world' under the title 'Portal Title', they want a stylish page with a country dropdown list in the middle where they can pick a country, so they can see their chosen country shown on the page. The page is a static HTML site deployed in the document root of an Oracle WebLogic server. The request names no regulation and no company system to connect to, and it graded production.
- **Stack**: HTML, CSS and JavaScript in the existing index.html, no framework or build step
- **Storage**: None; static files on the WebLogic server's encrypted storage (assumed, to be confirmed by the customer), backed up with a 24 h recovery point
- **Runtime target**: Existing Oracle WebLogic Server, document root, context root /, one region as today. Version not stated by the request: assumed to be a currently supported release that accepts the existing descriptors; the customer confirms the exact version before release.
- **Plan id**: `1baa6195-dadf-403d-9b74-57d4482f03b7`
