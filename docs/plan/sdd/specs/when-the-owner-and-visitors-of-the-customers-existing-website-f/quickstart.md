# Quickstart

Smallest path from a fresh clone to seeing the feature work end-to-end. Use this to verify the implementation matches `spec.md` before declaring tasks complete. Every command below MUST succeed on a clean machine.

## 1. Prerequisites

- Language toolchain for **The existing site's language and framework, taken from the repository during exploration; CSS-based styling with named style values** installed.
- Storage backend ready: **The site's existing storage, unchanged; daily backups with a 24 h recovery point; no new backend service added. Audit and check records (e_audit_event, e_operations_check) are kept in it, append-only**.
- `.env` populated from `.env.example` (no real secrets committed).

## 2. One-Command Bootstrap

```bash
<install + bootstrap>
```

This MUST install all dependencies, run database migrations, and load the seed dataset described below. If it does not, add a top-level `bootstrap` script that wires those steps together.

## 3. Seed Data

The bootstrap step loads a minimal fixture set covering every entity in `data-model.md`. At minimum, seed at least one row for each of:

- `e_page_inventory` — Page Inventory Entry
- `e_check_result` — Check Result
- `e_release` — Release
- `e_operations_check` — Operations Check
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

### Confirm the site summary (`w_confirm_summary`)

**Trigger**: The exploration of the repository is finished and the written summary is ready.

1. **Reviewer** → Opens the page and check report. *(system: Every page, its content, behaviours and links from e_page_inventory are listed (r_review_access).)*
2. **Reviewer** → Compares the list to the site they know and marks it as matching or notes a difference. *(system: The decision is saved with who and when in e_audit_event (r_changes_recorded).)*
3. **Reviewer** → Reopens the report. *(system: The report shows the summary as confirmed or lists the noted differences for correction.)*

### Approve the new look (`w_approve_look`)

**Trigger**: The refreshed pages are ready for review.

1. **Reviewer** → Opens the design preview and chooses a page. *(system: Before and after views are shown at compact and expanded widths.)*
2. **Reviewer** → Chooses Approve, or Request changes with a reason, and confirms in the dialog. *(system: The decision is saved in e_audit_event (r_changes_recorded).)*
3. **Release owner** → Opens the release. *(system: The release shows Approved, with who and when; if the look was not approved, release shows as blocked (r_approval_before_release).)*

### Check before release (`w_release_checks`)

**Trigger**: The release owner asks for a release.

1. **Release owner** → Starts the regression and accessibility checks on the stated browsers and screen sizes. *(system: Results appear per page in the report.)*
2. **System** → Applies the rules to the results. *(system: The release is blocked with the reason if content, links, functions, contrast or sign-in checks fail (r_content_preserved, r_functions_work, r_contrast_wcag, r_signin_unchanged); warnings show for browsers and page speed.)*
3. **Release owner** → Confirms any warnings once all blocking checks pass. *(system: The release shows Ready for go-live.)*

### Go live with rollback proven (`w_go_live`)

**Trigger**: The release is ready and approved.

1. **Release owner** → Demonstrates a rollback to the previous version once. *(system: The rollback is recorded in e_release and e_audit_event.)*
2. **Release owner** → Requests go-live. *(system: Go-live is refused with the reason if approval or the rollback is missing (r_approval_before_release, r_rollback_proven).)*
3. **Visitor** → Opens any existing page on the live site. *(system: The page appears in the refreshed look with the same content and links as before.)*

### Visitor uses the refreshed site (`w_visitor_use`)

**Trigger**: A visitor opens the live site.

1. **Visitor** → Opens a page and uses the navigation. *(system: The same destinations as before open, in the refreshed look.)*
2. **Visitor** → Uses an existing function. *(system: The function gives the same result as before.)*
3. **Visitor** → Opens a page that needs sign-in without being signed in. *(system: The existing sign-in or access-denied behaviour applies, in the new look (r_signin_unchanged).)*

## 6. Verification Checklist

- [ ] A written summary of the existing site, based on the repository, lists its pages, content and main behaviours, and the customer's reviewer can confirm it matches the site they know
- [ ] The refreshed site shows a visibly updated visual design (colours, typography, layout and imagery) across every page identified in the exploration, and the customer's reviewer approves the new look
- [ ] Every page and function listed in the exploration still works after the refresh, checked by a person or an automated test before release
- [ ] Content and links that existed before the refresh are still present afterwards, except where the customer chose to change them
- [ ] The refreshed site displays correctly on current desktop and mobile browsers, checked on a stated list of browsers and screen sizes
- [ ] The release can be repeated from a documented procedure and rolled back to the previous version, and the rollback is demonstrated once before go-live
- [ ] Monitoring and alerting show whether the live site is up, and a named person receives an alert when it is not
- [ ] A recovery point for the site and its content is stated, and a restore from backup is shown to work once
- [ ] Any sign-in, roles and audit trail that already exist on the site keep working unchanged after the refresh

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
