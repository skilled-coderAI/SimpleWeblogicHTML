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

- **Problem**: When the owner and visitors of the customer's existing website find its look dated, the business wants the site modernized, mainly by refreshing its visual design, starting from an exploration of the repository to understand what exists, so the site looks current without losing what it already does. The domain is a public or business website refresh. No regulations or external systems are named; the repository is the source of what exists.
- **Stack**: The existing site's language and framework, taken from the repository during exploration; CSS-based styling with named style values
- **Storage**: The site's existing storage, unchanged; daily backups with a 24 h recovery point; no new backend service added. Audit and check records (e_audit_event, e_operations_check) are kept in it, append-only
- **Runtime target**: The customer's current hosting and region, unchanged; one region with daily backups. Monitoring: an external uptime check plus OpenTelemetry-compatible logs and metrics, alerting a named person. Backup: the existing hosting's scheduled backup facility. Deployment: the existing hosting's deployment mechanism driven by a scripted, repeatable release with versioned rollback. Task t1 confirms each facility exists and can meet 99.9% availability and RTO 4 h; if not, the customer is told and the figures or tooling are corrected
- **Plan id**: `db252d6c-5bd8-487b-9ce4-a06e110e7268`
