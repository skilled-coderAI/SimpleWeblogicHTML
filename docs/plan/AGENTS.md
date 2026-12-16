# AGENTS.md — Coding Agent Conventions

This file tells the downstream coding agent (Claude Code, Cursor, Zencoder, Aider, etc.) how to work in this repository. Treat the rules below as binding for every change.

## Project Identity

- **Problem**: When people visit the existing portal page, which today only shows 'Hello world' under the title 'Portal Title', they want a stylish page with a country dropdown list in the middle where they can pick a country, so they can see their chosen country shown on the page. The page is a static HTML site deployed in the document root of an Oracle WebLogic server. The request names no regulation and no company system to connect to, and it graded production.
- **Language**: HTML, CSS and JavaScript in the existing index.html, no framework or build step
- **Storage**: None; static files on the WebLogic server's encrypted storage (assumed, to be confirmed by the customer), backed up with a 24 h recovery point
- **Runtime target**: Existing Oracle WebLogic Server, document root, context root /, one region as today. Version not stated by the request: assumed to be a currently supported release that accepts the existing descriptors; the customer confirms the exact version before release.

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

- **Install dependencies**: `npm install`
- **Run in dev**: `npm run dev`
- **Build**: `npm run build`
- **Test**: `npm test`
- **Lint**: `npm run lint`
- **Format**: `npm run format`

> Replace these defaults with the actual scripts once the project scaffolds. They are derived from the stack in `plan.md`.

## Naming Conventions

- Components `PascalCase`, hooks `useCamelCase`, files `kebab-case.ts(x)`.
- Prettier + ESLint; 2-space indent; strict TypeScript where applicable.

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
