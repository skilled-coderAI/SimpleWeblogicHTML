# Quickstart

Smallest path from a fresh clone to seeing the feature work end-to-end. Use this to verify the implementation matches `spec.md` before declaring tasks complete. Every command below MUST succeed on a clean machine.

## 1. Prerequisites

- Language toolchain for **HTML, CSS and the existing site's language** installed.
- Framework(s) available: Plain CSS (flexbox/grid), no new library.
- Storage backend ready: **None added; page content and configuration stay in the existing repository and hosting, encrypted at rest and backed up**.
- `.env` populated from `.env.example` (no real secrets committed).

## 2. One-Command Bootstrap

```bash
<install + bootstrap>
```

This MUST install all dependencies, run database migrations, and load the seed dataset described below. If it does not, add a top-level `bootstrap` script that wires those steps together.

## 3. Seed Data

The bootstrap step loads a minimal fixture set covering every entity in `data-model.md`. At minimum, seed at least one row for each of:

- `e_audit_event` — Audit Event
- `e_page_version` — Index Page Version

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

### Visitor opens the index page (`w_visit`)

**Trigger**: A visitor opens the index page on a desktop or a phone.

1. **Visitor** → Opens the index page address. *(system: The page loads over an encrypted connection.)*
2. **Visitor** → Reads the top of the page. *(system: The greeting 'Hi, Good Morning!' shows in green text at readable contrast, above the restyled content.)*
3. **Visitor** → Selects an existing link or button. *(system: It opens the same destination as before the change.)*
4. **Visitor** → Resizes the window or uses a phone. *(system: The layout adapts and no text overlaps or is cut off.)*

### Staff publish the restyled page in stages (`w_publish`)

**Trigger**: An authorised staff member decides to release the restyled index page with the greeting.

1. **Staff member** → Signs in with the company's single sign-on and starts a publish. *(system: Access is granted only to authorised roles; otherwise the publish is refused with a reason.)*
2. **Reviewer** → Runs the contrast, phone and desktop, and nothing-lost checks, and compares before and after with the customer. *(system: Each check shows pass or fail; any failed block rule stops the release with the reason shown.)*
3. **Operations** → Confirms the rollback was tested and the runbook is written. *(system: The release is allowed to start only when both exist.)*
4. **Staff member** → Releases the page to a small share of visitors. *(system: The new version is served to that share and an audit event of who, what and when is recorded.)*
5. **Staff member** → Confirms availability and releases to all visitors. *(system: All visitors see the new page, and the page version shows as current.)*

### Operations return to the previous index page (`w_rollback`)

**Trigger**: The index page fails to load or a defect is found after release.

1. **Monitoring** → Detects the index page is not loading. *(system: An alert reaches the responsible team.)*
2. **Operations** → Follows the written runbook to return to the previous page version. *(system: The previous index page version is served again.)*
3. **Operations** → Opens the index page to check it. *(system: The previous page loads and the availability check passes; an audit event records who returned it and when.)*

## 6. Verification Checklist

- [ ] A reviewer comparing the index page before and after the change agrees that it looks more stylish and visually appealing, using a before and after comparison agreed with the customer.
- [ ] The index page shows a greeting message such as "Hi, Good Morning!" when a visitor opens it.
- [ ] The greeting text is green, which a reviewer can see on screen.
- [ ] Everything the index page offered before the change still works and is still visible after the change.
- [ ] The restyled index page with the greeting is readable on a desktop and a phone screen, without text overlapping or being cut off.
- [ ] The greeting colour has enough contrast against its background to be read comfortably, checked against the common accessibility contrast guideline.
- [ ] The change can be released to real customers with a tested way to return to the previous index page, and a person can carry out that return by following a written runbook.
- [ ] After release, monitoring shows whether the index page is available and an alert reaches the responsible team if it stops loading.
- [ ] The index page and the greeting expose no secrets and no personal data, and the page is served over an encrypted connection.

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
