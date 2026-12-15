# AGENTS.md — Coding Agent Conventions

This file tells the downstream coding agent (Claude Code, Cursor, Zencoder, Aider, etc.) how to work in this repository. Treat the rules below as binding for every change.

## Project Identity

- **Problem**: When the owner and visitors of the customer's existing website find its look dated, the business wants the site modernized, mainly by refreshing its visual design, starting from an exploration of the repository to understand what exists, so the site looks current without losing what it already does. The domain is a public or business website refresh. No regulations or external systems are named; the repository is the source of what exists.
- **Language**: The existing site's language and framework, taken from the repository during exploration; CSS-based styling with named style values
- **Storage**: The site's existing storage, unchanged; daily backups with a 24 h recovery point; no new backend service added. Audit and check records (e_audit_event, e_operations_check) are kept in it, append-only
- **Runtime target**: The customer's current hosting and region, unchanged; one region with daily backups. Monitoring: an external uptime check plus OpenTelemetry-compatible logs and metrics, alerting a named person. Backup: the existing hosting's scheduled backup facility. Deployment: the existing hosting's deployment mechanism driven by a scripted, repeatable release with versioned rollback. Task t1 confirms each facility exists and can meet 99.9% availability and RTO 4 h; if not, the customer is told and the figures or tooling are corrected

## Source-of-Truth Documents (read before editing)

1. `CODING_AGENT_PROMPT.md` — your handoff prompt and execution order.
2. `sdd/specs/<feature>/spec.md` — WHAT and WHY.
3. `sdd/specs/<feature>/plan.md` — HOW (architecture, stack).
4. `sdd/specs/<feature>/data-model.md` — entity schema (authoritative).
5. `sdd/specs/<feature>/contracts/*.md` — API contracts (binding, no drift).
6. `sdd/specs/<feature>/tasks.md` — ordered tasks to execute.
7. `tests/acceptance_tests.md` + `tests/contract_tests.md` — executable ground truth.
8. `sdd/specs/<feature>/quickstart.md` — one-command bootstrap + smoke test.

## Commands

- **Install dependencies**: `<install>`
- **Run in dev**: `<dev>`
- **Build**: `<build>`
- **Test**: `<test>`
- **Lint**: `<lint>`
- **Format**: `<format>`

> Replace these defaults with the actual scripts once the project scaffolds. They are derived from the stack in `plan.md`.

## Naming Conventions

- Adopt the idiomatic conventions of the chosen language; document deviations in this file.

## Do

- Execute tasks in the order given by `tasks.md`. One task per commit where practical.
- Implement API endpoints **exactly** as written in `contracts/`. Method, path, fields, statuses — no drift.
- Derive ORM models / migrations from `data-model.md`. Update the spec first if the schema must change.
- Make every task green against its acceptance criteria in `tests/acceptance_tests.md` before moving on.
- Run the lint + format + test commands above before declaring a task done.
- Keep secrets in environment variables; never commit `.env`.

## Don't

- Don't change the stack, architecture, contracts, or screen list without updating the corresponding spec file in the same change.
- Don't introduce new libraries when an existing one in the stack covers the need.
- Don't write unsolicited refactors, style-only diffs, or cleanup commits.
- Don't generate documentation files unless a task explicitly asks for them.
- Don't merge a task whose acceptance criteria have no corresponding test.
- Don't bypass the test or lint commands — fix the code, not the check.

## Definition of Done (per task)

1. Code compiles / type-checks cleanly.
2. All acceptance criteria for the task pass automated checks.
3. Lint and format commands report no issues.
4. Contract tests still pass for every API endpoint touched.
5. `quickstart.md` smoke walkthrough still succeeds end-to-end.
