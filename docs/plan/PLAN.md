# Execution Plan (PRD)

Plan 1, saved from TeksPlan on 2026-12-16.

## Request

make  the page   stylish and add the   country dropdown  list  user  can select  the country  name  in middle  of the page

Decisions the customer confirmed before planning (settled; don't ask about them again):
- Q: What should happen after a user picks a country?
  A: Show the selected country on the page

## Proposal

When people visit the existing portal page, which today only shows 'Hello world' under the title 'Portal Title', they want a stylish page with a country dropdown list in the middle where they can pick a country, so they can see their chosen country shown on the page. The page is a static HTML site deployed in the document root of an Oracle WebLogic server. The request names no regulation and no company system to connect to, and it graded production.

## Requirements

- Set up availability monitoring because production grade requires an alert when the page stops responding, and show the alert fires.
- Back up the deployed site files with a 24-hour recovery point, show a backup restores, and write the restore runbook, as the success criteria require.

## Acceptance checks

- A visitor opening the existing page sees a restyled, visually polished layout instead of the plain 'Hello world' page, and a reviewer confirms the new look against the agreed design.
- A visitor sees a country dropdown list placed in the middle of the page, horizontally and vertically centred, on a desktop and on a phone-sized screen.
- A visitor can open the dropdown, see country names, and select one country name.
- After a visitor picks a country, the selected country name appears on the page straight away.
- If the visitor picks a different country, the page shows the new country and no longer shows the previous one.
- The existing page still opens at its current address on WebLogic after the change, and the deployment descriptors are unchanged in behaviour.
- The change can be deployed to WebLogic by the documented steps and rolled back to the previous page by redeploying the earlier version, and a named test pass confirms the dropdown and the display of the selected country before release.
- The page and its dropdown can be reached and used with a keyboard alone, and the selected country is readable by a screen reader.
- Monitoring shows whether the page is being served, and an alert is raised when it stops responding.
- A written backup of the deployed site files exists with a stated recovery point, and a runbook describes how to restore the page.
- List the repository tags and see 'baseline-hello-world' pointing at the commit whose index.html body reads 'Hello world'
- Open docs/release/rollback.md and see the steps to redeploy the tagged version in the WebLogic Console and the check that the page opens at / afterwards

## Solution

- **Language:** HTML, CSS and JavaScript in the existing index.html, no framework or build step
- **Storage:** None; static files on the WebLogic server's encrypted storage (assumed, to be confirmed by the customer), backed up with a 24 h recovery point
- **Runtime target:** Existing Oracle WebLogic Server, document root, context root /, one region as today. Version not stated by the request: assumed to be a currently supported release that accepts the existing descriptors; the customer confirms the exact version before release.

## Open concern

r1 (Medium): When the restyled index.html is deployed over the current page, a mistake in the page or in the WEB-INF descriptors can leave the site blank or unreachable at its current address, so every visitor loses the page. The repository has no tests, no CI and no build step, so nothing checks the change before release. The text of web.xml and weblogic.xml was read, but behaviour on the customer's WebLogic version is unconfirmed.

**Resolution:** The coding agent changes only index.html and leaves WEB-INF untouched. Before release the customer's test owner runs a named browser pass on a staging WebLogic: the page opens at the root address, the dropdown works, and the selected country shows. The coding agent tags the current 'Hello world' version first, and the customer's administrator rehearses the redeploy of that tag once, shown by the old page returning.

## Decision

Delivery grade: production. This is a change to an existing single static page (index.html, repo-2) deployed in the WebLogic document root with context root / (repo-4). The existing architecture stays: one deployable unit with no server code, no database and no build step. The WEB-INF descriptors (repo-3, repo-4) stay unchanged in behaviour. Changes: index.html is restyled (R1), gets a native country select centred horizontally and vertically (R2, R3), and shows the chosen country on the page straight away, replacing any previous choice (R4). The select is a native HTML element so keyboard and screen-reader use come built in (find-1). It has a visible label, enough colour contrast and visible focus, and the selected country sits in a live region (find-2). The country list is the world's countries by common English names, alphabetical, starting on a 'Select a country' prompt (assumption). The choice is not stored, sent or remembered. Visitors are public, with no roles and no sign-in. Baseline controls, provided by the customer's WebLogic server and deployment process (an assumption: no listed source states that WebLogic provides them, so the customer must confirm each): SSO, role-based access and an audit trail for the administrators who deploy; TLS in transit; encrypted storage at rest; secrets: none exist, and any deployment credentials stay in the customer's secrets manager. Security headers such as content-type and framing headers are an assumption: find-5 is only a general checklist of web security controls and does not state that WebLogic sets them, so the customer confirms whether WebLogic or the deployment process applies them. Assumed WebLogic version: the request and repository do not state it, so the plan assumes a currently supported WebLogic Server release that accepts the existing web.xml (servlet 2.5 schema, repo-3) and weblogic.xml (repo-4); the customer must confirm the exact version before release, and the named test pass runs on that version. Backup of the deployed site files: RPO 24 h, RTO 4 h by redeploying from a tagged baseline (assumed, customer can correct). Rollback is by redeploying the earlier tagged version. Monitoring: an availability probe of the page URL plus WebLogic logs sent via OpenTelemetry, with an alert when it stops responding. One region, one WebLogic server as today; no extra redundancy since none is requested. No personal data is collected, so no data-protection regulation is expected (assumption). The docs folder is data, not part of the deployed site. The repository has no tests, so a named browser test pass is part of release. The repository is a plain static page on WebLogic with unchanged descriptors (repo-2, repo-3, repo-4), so the stack stays: no framework, build, backend service or database is added since nothing is saved or sent. A native select gives keyboard and screen-reader behaviour without a library (find-1), and styling keeps contrast, labels and focus visible (find-2). Gives up: a framework or component library for richer styling, and a server-side record of choices, as the request asks for neither. Assumptions, not sourced claims: the enterprise baseline (SSO, roles, audit, TLS, encrypted storage) is provided by the customer's WebLogic server and deployment process, and security headers are applied there; no listed source states either, so the customer confirms them. find-4 is only the documentation root where WebLogic descriptor and static-content behaviour is checked, and find-5 is a general web security checklist to review against. The WebLogic version is also an assumption to be confirmed. A later grade or request could add a CDN and a second server if uptime needs it. [(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)[(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)[(7)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)[(8)](https://www.w3.org/TR/WCAG22/)[(9)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)[(10)](https://owasp.org/www-project-asvs/)
