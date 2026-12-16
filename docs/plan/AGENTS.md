# AGENTS.md — Coding Agent Conventions

This file tells the downstream coding agent (Claude Code, Cursor, Zencoder, Aider, etc.) how to work in this repository. Treat the rules below as binding for every change.

## Project Identity

- **Problem**: When the customer wants a public web presence, they want a stylish personal landing page about themselves, so visitors get a good first impression. The page replaces the existing placeholder "Hello world" page in the existing static site that is deployed to a WebLogic server's document root, and it uses placeholder content rather than the customer's own data, accounts or content. The domain is a read-only static personal website on Oracle WebLogic; no regulation is named and no personal data is collected.
- **Language**: HTML and CSS (static files, no framework, no build step)
- **Storage**: None: static files in the repository, served from the existing WebLogic web application. No backend service from the list is needed.
- **Runtime target**: The customer's existing Oracle WebLogic Server, one region, deployed manually through the WebLogic Console. The WebLogic version is not known; the plan assumes any release that already runs the existing site, and no version-specific feature is used. The document root is the existing web application with context root '/' (repo-4).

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
