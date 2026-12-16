# Execution Plan (PRD)

Plan 1, saved from TeksPlan on 2026-12-16.

## Request

give  me a stylish  page  for me

Decisions the customer confirmed before planning (settled; don't ask about them again):
- Q: What should the page be for, and what must it show or let visitors do?
  A: Personal landing page about me
- Q: Should the page connect to your own data, accounts or content?
  A: No, use placeholder content

## Proposal

When the customer wants a public web presence, they want a stylish personal landing page about themselves, so visitors get a good first impression. The page replaces the existing placeholder "Hello world" page in the existing static site that is deployed to a WebLogic server's document root, and it uses placeholder content rather than the customer's own data, accounts or content. The domain is a read-only static personal website on Oracle WebLogic; no regulation is named and no personal data is collected.

## Requirements

- Set up an HTTP availability check with an alert to the operations contact, because production grade requires monitoring that alerts when the page stops responding (R6).

## Acceptance checks

- A visitor who opens the site's address sees a personal landing page about the customer instead of the "Hello world" placeholder page.
- A reviewer comparing the page with the customer's "stylish" request agrees that it has a deliberate, consistent visual design (layout, colours, typography), not an unstyled page.
- The page is clearly presented as a personal landing page about the customer, with sections a visitor expects such as a name or heading and a short introduction.
- Every piece of text and every image on the page is placeholder content, and a check finds no connection to the customer's own data, accounts or content.
- The page displays correctly in current versions of a desktop browser and a mobile browser, as checked by a person.
- A visitor can only read the page: it has no sign-in, forms or other interaction.
- The updated site is installed through the existing WebLogic Console deployment steps in the README and serves the new page at the same address as before.
- The existing deployment settings in the WEB-INF folder remain in place and the site still deploys and starts after the change.
- Production grade: a written rollout and rollback procedure exists, and a rehearsal shows the previous "Hello world" version can be restored.
- Production grade: the site's availability target, the backup of the site files with a stated recovery point, and monitoring that alerts when the page stops responding are written down, and a person can verify each one.
- Production grade: the page is served over an encrypted connection, as a person can verify by opening the site's address.
- List the repository tags and see baseline-hello-world pointing at the commit whose index.html contains only 'Hello world'

## Solution

- **Language:** HTML and CSS (static files, no framework, no build step)
- **Storage:** None: static files in the repository, served from the existing WebLogic web application. No backend service from the list is needed.
- **Runtime target:** The customer's existing Oracle WebLogic Server, one region, deployed manually through the WebLogic Console. The WebLogic version is not known; the plan assumes any release that already runs the existing site, and no version-specific feature is used. The document root is the existing web application with context root '/' (repo-4).

## Open concern

risk-1 (Medium): When the new page is deployed through the manual WebLogic Console steps and something goes wrong (for example a changed WEB-INF file, a wrong document-root layout, or an untested restore), the site can fail to start or serve an error instead of the page, so every visitor sees a broken site until someone redeploys. The README after step 6 and the WebLogic version are unknown, so the rollback path is unproven. [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)[(3)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)

**Resolution:** The coding agent leaves WEB-INF/web.xml and WEB-INF/weblogic.xml unchanged and tags the current 'Hello world' commit before any change. The customer rehearses the rollout and rollback in the Console (or a non-live target) and records the steps and elapsed time in the runbook, shown by redeploying the tagged version and opening the address to see 'Hello world' again.

## Decision

Delivery grade: production. A single static personal landing page about the customer, replacing the 'Hello world' index.html (repo-2) inside the existing WebLogic web application. Visitors are anonymous and read-only (R4): no sign-in, forms, cookies or analytics, no personal data, so no regulation applies (assumption; WCAG 2.2 is applied as good practice, not a legal duty). All text and images are placeholders (R3); there is no connection to the customer's data or accounts. Existing code is kept (R5): index.html is updated; style and image files are added as new files; WEB-INF/web.xml and WEB-INF/weblogic.xml (context root '/', repo-4) are not touched, so the page is served at the same address. Deployment stays manual through the WebLogic Console per the README steps. Identity: visitors need none. Single sign-on and roles apply only to administrators who deploy, through the customer's existing WebLogic server access and its identity provider (assumption; their configuration was not visible). Audit trail (chosen): repository history records who changed the site files; WebLogic server logs record deployments. e_audit_event is not a new store: its fields map to those two existing records (see the entity notes). Audit retention (assumption): the repository history is kept for the life of the repository, and WebLogic server log retention is whatever the customer's existing server log rotation and archive policy provides; no separate period is set by this plan, and the customer should confirm that the server's retention is long enough for their needs. Encryption in transit (chosen): HTTPS is terminated by the customer's WebLogic server or existing network setup; a person verifies it by opening the address. Encryption at rest follows the customer's server storage; the site files are public, and no secrets live in them. Secrets: none in the site files; server credentials stay in the customer's own secrets store. Backup (chosen): the repository is the backup; RPO is the last committed version. RTO: redeploying the previous version through the Console, assumed 1 hour. Availability target: whatever the customer's existing WebLogic server provides; no higher figure is set, with a single region and no extra redundancy because no driver asks for it. Monitoring: an external HTTP check of the site address alerts the customer's operations contact when the page stops responding; WebLogic server logs and metrics go to the customer's existing monitoring (OpenTelemetry where available). Rollout and rollback: deploy through the Console, check the page by hand, and keep the previous 'Hello world' version as a tagged commit so it can be redeployed; a rehearsal proves the restore. A short runbook covers deploy, rollback, restore and the alert response. Security headers are set by the server or a front proxy if present (to be confirmed; find-4). WebLogic version (assumption): the page is plain HTML and CSS and uses no version-specific WebLogic feature; the deployment descriptors use the Servlet 2.5 schema (repo-3) and the standard weblogic-web-app descriptor (repo-4), which current WebLogic releases accept, so any release that already runs the existing site is assumed to work. Checks are manual because the repository has no tests or build. The request asks for a read-only, placeholder-content page replacing 'Hello world' in a repository that is a single static index.html plus WEB-INF (repo-2, repo-3, repo-4), deployed by hand through the Console (repo-1). So plain HTML and CSS keep the existing stack and WEB-INF unchanged (R5) and need no database, auth service or build. This gives up automated tests, CI and a CDN; a person checks the page against the success criteria, and a later grade could add automated checks. Stylish design is plain HTML and CSS; contrast and text size are checked against WCAG 2.2 (find-3), which states these criteria. That plain HTML and CSS suffice for a responsive page without a framework is an assumption from general practice, not a claim the cited documentation home pages state. Keeping images small for fast loading is likewise an assumption (general practice), not sourced. Security headers are a baseline step if the server or a proxy can set them (find-4). WebLogic serving static content from a web application and the WebLogic version are assumptions: the existing repository already does so (repo-1, repo-4) and no version-specific feature is used. Production controls reuse the customer's server: HTTPS, logs, SSO for administrators, repository history as backup and audit, and an external uptime check. [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)[(2)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)[(3)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)[(7)](https://www.w3.org/TR/WCAG22/)[(8)](https://owasp.org/www-project-secure-headers/)
