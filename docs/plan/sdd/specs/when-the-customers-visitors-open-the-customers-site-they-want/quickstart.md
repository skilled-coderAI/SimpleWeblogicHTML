# Quickstart

Smallest path from a fresh clone to seeing the feature work end-to-end. Use this to verify the implementation matches `spec.md` before declaring tasks complete. Every command below MUST succeed on a clean machine.

## 1. Prerequisites

- Language toolchain for **HTML and CSS** installed.
- Storage backend ready: **None. The page is one static file with no database or backend service.**.
- `.env` populated from `.env.example` (no real secrets committed).

## 2. One-Command Bootstrap

```bash
<install + bootstrap>
```

This MUST install all dependencies, run database migrations, and load the seed dataset described below. If it does not, add a top-level `bootstrap` script that wires those steps together.

## 3. Seed Data

The bootstrap step loads a minimal fixture set covering every entity in `data-model.md`. At minimum, seed at least one row for each of:

- `e_index_page` — Index Page Content
- `e_audit_event` — Audit Event

Fixtures live under `tests/fixtures/` and are loaded by the bootstrap script.

## 4. Run in Development

```bash
<dev>
```

## 5. Smoke Test

Run the project's test command — it MUST exit zero before any task is considered done:

```bash
<test>
```

Then walk through each primary workflow manually:

### Visitor views the greeting (`wf_view_greeting`)

**Trigger**: A visitor opens the site's index address in a browser.

1. **Visitor** → Opens the site's index address over HTTPS. *(system: The host returns the index page with no errors.)*
2. **System** → Renders the page. *(system: The page shows exactly "good morning" and nothing else (br_greeting_text).)*
3. **Visitor** → Looks at the page. *(system: The visitor sees "good morning" in red, readable at 4.5:1 contrast or more on the page background (br_greeting_red).)*

## 6. Verification Checklist

- [ ] A visitor who opens the site's index address sees a simple page load without errors.
- [ ] A visitor on the index page sees the exact text "good morning" on it.
- [ ] A visitor sees the text "good morning" displayed in red.
- [ ] A reviewer comparing the page with the request confirms it is simple, containing the greeting and nothing the customer did not ask for.

## 7. Related Documents

- `spec.md` — WHAT the system does and WHY.
- `plan.md` — HOW it is built (architecture, stack).
- `data-model.md` — authoritative entity schema.
- `contracts/` — binding API contracts (one file per endpoint).
- `tasks.md` — ordered execution plan.
- `../../../tests/acceptance_tests.md` — per-task acceptance tests.
- `../../../tests/contract_tests.md` — per-endpoint contract tests.
- `../../../AGENTS.md` — coding-agent conventions and commands.
- `../../../COST_ESTIMATE.md` — projected AI-credit cost to build.
