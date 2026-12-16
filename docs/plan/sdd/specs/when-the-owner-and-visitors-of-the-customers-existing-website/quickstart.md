# Quickstart

Smallest path from a fresh clone to seeing the feature work end-to-end. Use this to verify the implementation matches `spec.md` before declaring tasks complete. Every command below MUST succeed on a clean machine.

## 1. Prerequisites

- Language toolchain for **HTML and CSS (static site, no new language or framework)** installed.
- Framework(s) available: Existing Java web application packaging for Oracle WebLogic (WEB-INF/web.xml, WEB-INF/weblogic.xml), unchanged.
- Storage backend ready: **None: static files only; no database or backend service from the list is needed**.
- `.env` populated from `.env.example` (no real secrets committed).

## 2. One-Command Bootstrap

```bash
<install + bootstrap>
```

This MUST install all dependencies, run database migrations, and load the seed dataset described below. If it does not, add a top-level `bootstrap` script that wires those steps together.

## 3. Seed Data

The bootstrap step loads a minimal fixture set covering every entity in `data-model.md`. At minimum, seed at least one row for each of:

- `e_audit_event` — Audit event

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

## 6. Verification Checklist

- [ ] A visitor opening the site sees a modern, current-day visual style on every existing screen, and the customer's reviewer confirms the new look against a before and after comparison
- [ ] Every existing screen is still reachable at the same address and shows the same content and functions as before the refresh
- [ ] No new feature, screen or behaviour appears, and a comparison of behaviour before and after finds no difference
- [ ] The site is still built on the current framework, and no replacement framework is introduced
- [ ] The refreshed site installs on the existing WebLogic server through the same steps as today and serves its pages correctly
- [ ] The refreshed site displays correctly in the browsers the customer's visitors use, on desktop and mobile screen sizes
- [ ] The change can be rolled back to the previous look by redeploying the earlier version, and a test of this succeeds
- [ ] Text stays readable, with sufficient colour contrast, on the refreshed pages
- [ ] Monitoring shows the site is up after release, and an alert fires if it stops serving pages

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
