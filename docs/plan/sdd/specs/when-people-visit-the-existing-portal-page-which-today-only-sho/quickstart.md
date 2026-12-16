# Quickstart

Smallest path from a fresh clone to seeing the feature work end-to-end. Use this to verify the implementation matches `spec.md` before declaring tasks complete. Every command below MUST succeed on a clean machine.

## 1. Prerequisites

- Language toolchain for **HTML, CSS and JavaScript in the existing index.html, no framework or build step** installed.
- Storage backend ready: **None; static files on the WebLogic server's encrypted storage (assumed, to be confirmed by the customer), backed up with a 24 h recovery point**.
- `.env` populated from `.env.example` (no real secrets committed).

## 2. One-Command Bootstrap

```bash
npm install && npm run bootstrap
```

This MUST install all dependencies, run database migrations, and load the seed dataset described below. If it does not, add a top-level `bootstrap` script that wires those steps together.

## 3. Seed Data

The bootstrap step loads a minimal fixture set covering every entity in `data-model.md`. At minimum, seed at least one row for each of:

- `e_country_option` — Country option (fixed list inside index.html, not stored)
- `e_selected_country` — Selected country (in the browser only, not saved)
- `e_audit_event` — Audit event (kept by the customer's WebLogic and deployment process, not by the page)

Fixtures live under `tests/fixtures/` and are loaded by the bootstrap script.

## 4. Run in Development

```bash
npm run dev
```

## 5. Smoke Test

Run the project's test command — it MUST exit zero before any task is considered done:

```bash
npm test
```

Then walk through each primary workflow manually:

### Visitor selects a country (`w_select_country`)

**Trigger**: A visitor opens the page and wants to choose a country.

1. **Visitor** → Opens the page at its current address. *(system: The restyled page shows the centred dropdown on the prompt 'Select a country' and 'No country selected yet' (rule r_start_empty).)*
2. **Visitor** → Opens the dropdown by click, tap or keyboard. *(system: The alphabetical list of country names is shown.)*
3. **Visitor** → Picks one country name. *(system: The dropdown shows the name and the page shows 'Selected country: <name>' straight away; a screen reader announces it (rules r_one_country_shown, r_accessible).)*
4. **Nobody (system)** → Keeps the choice in the browser only. *(system: Nothing is saved or sent; a reload returns to the prompt (rule r_no_storage).)*

### Visitor changes the country (`w_change_country`)

**Trigger**: A visitor who has already picked a country picks a different one.

1. **Visitor** → Opens the dropdown again and picks another country. *(system: The dropdown shows the new name.)*
2. **Visitor** → Reads the page. *(system: The page shows only the new country and no longer shows the previous one (rule r_one_country_shown).)*

### Administrator releases and rolls back the page (`w_release_and_rollback`)

**Trigger**: A WebLogic administrator prepares the restyled page for release.

1. **Tester** → Runs the named test pass for the dropdown, the display, keyboard use and screen reader on desktop and phone sizes. *(system: The pass result is recorded; release stops if a check fails (rules r_release_pass, r_accessible).)*
2. **WebLogic administrator** → Deploys the tagged version by the documented steps. *(system: The page opens at its current address with the new look, the descriptors behave as before and the deployment is audited (rules r_descriptors_unchanged, r_change_audit).)*
3. **WebLogic administrator** → If the page fails, redeploys the earlier tagged version. *(system: The previous 'Hello world' page is served at the same address and the rollback is audited (rule r_change_audit).)*

## 6. Verification Checklist

- [ ] A visitor opening the existing page sees a restyled, visually polished layout instead of the plain 'Hello world' page, and a reviewer confirms the new look against the agreed design.
- [ ] A visitor sees a country dropdown list placed in the middle of the page, horizontally and vertically centred, on a desktop and on a phone-sized screen.
- [ ] A visitor can open the dropdown, see country names, and select one country name.
- [ ] After a visitor picks a country, the selected country name appears on the page straight away.
- [ ] If the visitor picks a different country, the page shows the new country and no longer shows the previous one.
- [ ] The existing page still opens at its current address on WebLogic after the change, and the deployment descriptors are unchanged in behaviour.
- [ ] The change can be deployed to WebLogic by the documented steps and rolled back to the previous page by redeploying the earlier version, and a named test pass confirms the dropdown and the display of the selected country before release.
- [ ] The page and its dropdown can be reached and used with a keyboard alone, and the selected country is readable by a screen reader.
- [ ] Monitoring shows whether the page is being served, and an alert is raised when it stops responding.
- [ ] A written backup of the deployed site files exists with a stated recovery point, and a runbook describes how to restore the page.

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
