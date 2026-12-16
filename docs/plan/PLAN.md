# Execution Plan (PRD)

Plan 1, saved from TeksPlan on 2026-12-16.

## Request

the UI here in this very old, make it modernize to current date UI

Decisions the customer confirmed before planning (settled; don't ask about them again):
- Q: How far should the modernization go?
  A: Visual refresh only
- Q: Must the modernized UI keep the current framework and brand?
  A: Keep current framework

## Proposal

When the owner and visitors of the customer's existing website, a static site served from an Oracle WebLogic server, find its look very old, they want the user interface refreshed to a modern, current-day visual style, so the site feels up to date. Only the visual appearance changes: the current framework is kept, and existing screens, features and behaviour stay as they are. Domain: visual refresh of an existing static web site on Oracle WebLogic, delivered to production grade.

## Requirements

- Operators are alerted if the site stops serving pages after release (the request requires monitoring and an alert).

## Acceptance checks

- A visitor opening the site sees a modern, current-day visual style on every existing screen, and the customer's reviewer confirms the new look against a before and after comparison
- Every existing screen is still reachable at the same address and shows the same content and functions as before the refresh
- No new feature, screen or behaviour appears, and a comparison of behaviour before and after finds no difference
- The site is still built on the current framework, and no replacement framework is introduced
- The refreshed site installs on the existing WebLogic server through the same steps as today and serves its pages correctly
- The refreshed site displays correctly in the browsers the customer's visitors use, on desktop and mobile screen sizes
- The change can be rolled back to the previous look by redeploying the earlier version, and a test of this succeeds
- Text stays readable, with sufficient colour contrast, on the refreshed pages
- Monitoring shows the site is up after release, and an alert fires if it stops serving pages
- List the repository tags and see the baseline tag pointing at the current commit
- Open the archived version's index.html and see the same 'Hello world' page as the live site
- Open docs/release/before/ and find one screenshot per width: desktop, tablet and phone

## Solution

- **Language:** HTML and CSS (static site, no new language or framework)
- **Frameworks:** Existing Java web application packaging for Oracle WebLogic (WEB-INF/web.xml, WEB-INF/weblogic.xml), unchanged
- **Storage:** None: static files only; no database or backend service from the list is needed
- **Runtime target:** The customer's existing Oracle WebLogic server, same region, installed through the WebLogic Console

## Open concern

Sources: 1. [1] README.md — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30) 2. [2] index.html — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6) 3. [3] WEB-INF/web.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7) 4. [4] WEB-INF/weblogic.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4) 5. [5] docs/plan/plan.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25) 6. [6] docs/plan/tasks.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25) 7. [7] WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)* 8. [8] MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-16)* 9. [9] web.dev Learn Responsive Design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-16)* 10. [10] Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)* 11. [11] OWASP Secure Headers Project — [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/) *(page opened 2026-12-16)*

**Resolution:** 

## Decision

Delivery grade: production. This is a visual refresh of an existing static site (repo-1, repo-2): index.html at the root and descriptors in WEB-INF (repo-3, repo-4), installed through the WebLogic Console with context root '/'. No backend, database, sign-in or roles exist, and none are added (R2). The current framework is kept: plain static HTML served by WebLogic, with CSS added as static files (R3). No new architecture is introduced. Components: a Stylesheet (new static CSS file, linked from index.html), the Page markup (existing index.html, same address and content, only class names and a stylesheet link added), the unchanged WebLogic Deployment, and a Release and Rollback procedure. Region and runtime: the customer's existing WebLogic server, no new region (assumed). Identity: no sign-in on the public pages, as today. The customer's single sign-on, role and audit controls belong to the hosting environment and are unchanged (assumed). Encryption: HTTPS in transit as in the current WebLogic setup; encryption at rest is a hosting-environment control (assumed). Secrets: none are introduced; any in the hosting environment stay in the customer's secrets manager. Fonts and assets are self-hosted so no third-party CDN or header change is needed (find-5). Backups and recovery: a tagged baseline of the current site and the previous deployable archive are kept before release; RPO is the last tagged version, and RTO is 1 hour, the time to redeploy the earlier version through the WebLogic Console (assumed). Monitoring: an OpenTelemetry-compatible or existing uptime probe on the home page, with an alert if it stops serving pages. Release is staged with a tested rollback and a short operator runbook. Quality checks are manual because the repository has no automated tests: a before/after screenshot comparison, a behaviour comparison, a contrast and keyboard check (find-1), and desktop, tablet and phone widths (find-3). The style follows common current practice with CSS (find-2) and is shown to the customer for approval before release. Data: the site stores none, so the data model holds only the audit event for release and approval actions. The request fixes a visual refresh only and keeps the current framework, so the change is CSS and light markup edits on the existing static site (repo-1, repo-2), with descriptors unchanged (repo-3, repo-4). CSS custom properties, grid and media queries give a current look and responsive layout without scripts (find-2, find-3). Self-hosting fonts avoids new header or CDN changes (find-5). It gives up richer interactive styling that would need scripts or a new framework, which R2 and R3 rule out. A later grade needs nothing added. Rollback is by redeploying the tagged earlier version. [(1)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)[(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)[(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)[(7)](https://www.w3.org/TR/WCAG22/)[(8)](https://developer.mozilla.org/en-US/docs/Web/CSS)[(9)](https://web.dev/learn/design)[(10)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)[(11)](https://owasp.org/www-project-secure-headers/)
