# Quickstart

Smallest path from a fresh clone to seeing the feature work end-to-end. Use this to verify the implementation matches `spec.md` before declaring tasks complete. Every command below MUST succeed on a clean machine.

## 1. Prerequisites

- Language toolchain for **HTML and CSS (static files, no framework, no build step)** installed.
- Storage backend ready: **None: static files in the repository, served from the existing WebLogic web application. No backend service from the list is needed.**.
- `.env` populated from `.env.example` (no real secrets committed).

## 2. One-Command Bootstrap

```bash
<install + bootstrap>
```

This MUST install all dependencies, run database migrations, and load the seed dataset described below. If it does not, add a top-level `bootstrap` script that wires those steps together.

## 3. Seed Data

The bootstrap step loads a minimal fixture set covering every entity in `data-model.md`. At minimum, seed at least one row for each of:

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

### Visitor reads the landing page (`wf_visit`)

**Trigger**: An anonymous visitor opens the site address in a browser.

1. **Visitor** → Opens the site address over HTTPS on a desktop or mobile browser. *(system: The server returns the new personal landing page, not 'Hello world', with the hero heading and introduction visible.)*
2. **Visitor** → Scrolls or chooses a section link in the top bar. *(system: The page jumps to the About, Highlights or Contact section and shows it with a visible focus ring.)*
3. **Visitor** → Looks for something to sign in to or fill in. *(system: Nothing is offered: the page has no sign-in, form or other interaction, only readable placeholder content.)*

### Administrator deploys the new page (`wf_deploy`)

**Trigger**: An administrator with existing WebLogic server access has the approved site files from the repository.

1. **Administrator** → Confirms that the previous 'Hello world' version is a tagged commit and that WEB-INF is unchanged. *(system: The repository shows the tag and no change to WEB-INF/web.xml or WEB-INF/weblogic.xml.)*
2. **Administrator** → Installs the updated site in the WebLogic Console under Deployments, following the README steps. *(system: The Console shows the deployment as active and the server log records the deployment.)*
3. **Reviewer** → Opens the site address on a desktop and a mobile browser and checks it against the success criteria. *(system: The new page shows at the same address over HTTPS, styled consistently, with only placeholder content and no interaction.)*

### Administrator rolls back to Hello world (`wf_rollback`)

**Trigger**: The new page is faulty, or the rollback rehearsal is run.

1. **Administrator** → Takes the tagged commit of the previous 'Hello world' version from the repository. *(system: The previous site files are available as they were.)*
2. **Administrator** → Redeploys them through the WebLogic Console following the README steps. *(system: The Console shows the deployment as active and the server log records it.)*
3. **Reviewer** → Opens the site address. *(system: The page shows 'Hello world' at the same address, so the restore is proven; the target time is about 1 hour (assumed).)*

### Operations responds to a page-not-responding alert (`wf_outage`)

**Trigger**: The external check of the site address fails.

1. **Monitoring** → Sends an alert to the customer's operations contact. *(system: The contact receives the alert with the site address and the time of failure.)*
2. **Operations contact** → Follows the runbook: checks the WebLogic server and the deployment status in the Console. *(system: The Console shows whether the deployment is active and the server logs show the cause.)*
3. **Operations contact** → Restarts the deployment or runs the rollback workflow if the cause is the new files. *(system: The external check passes again and the alert clears; the page opens at the site address.)*

## 6. Verification Checklist

- [ ] A visitor who opens the site's address sees a personal landing page about the customer instead of the "Hello world" placeholder page.
- [ ] A reviewer comparing the page with the customer's "stylish" request agrees that it has a deliberate, consistent visual design (layout, colours, typography), not an unstyled page.
- [ ] The page is clearly presented as a personal landing page about the customer, with sections a visitor expects such as a name or heading and a short introduction.
- [ ] Every piece of text and every image on the page is placeholder content, and a check finds no connection to the customer's own data, accounts or content.
- [ ] The page displays correctly in current versions of a desktop browser and a mobile browser, as checked by a person.
- [ ] A visitor can only read the page: it has no sign-in, forms or other interaction.
- [ ] The updated site is installed through the existing WebLogic Console deployment steps in the README and serves the new page at the same address as before.
- [ ] The existing deployment settings in the WEB-INF folder remain in place and the site still deploys and starts after the change.
- [ ] Production grade: a written rollout and rollback procedure exists, and a rehearsal shows the previous "Hello world" version can be restored.
- [ ] Production grade: the site's availability target, the backup of the site files with a stated recovery point, and monitoring that alerts when the page stops responding are written down, and a person can verify each one.
- [ ] Production grade: the page is served over an encrypted connection, as a person can verify by opening the site's address.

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
