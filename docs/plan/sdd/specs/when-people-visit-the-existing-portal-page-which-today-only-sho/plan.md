# Implementation Plan

> **How** the system meets `spec.md`. The downstream coding agent treats this document as binding.

## 1. Stack

- **Language**: HTML, CSS and JavaScript in the existing index.html, no framework or build step
- **Frameworks**: 
- **Storage**: None; static files on the WebLogic server's encrypted storage (assumed, to be confirmed by the customer), backed up with a 24 h recovery point
- **Runtime target**: Existing Oracle WebLogic Server, document root, context root /, one region as today. Version not stated by the request: assumed to be a currently supported release that accepts the existing descriptors; the customer confirms the exact version before release.

**Rationale**: The repository is a plain static page on WebLogic with unchanged descriptors (repo-2, repo-3, repo-4), so the stack stays: no framework, build, backend service or database is added since nothing is saved or sent. A native select gives keyboard and screen-reader behaviour without a library (find-1), and styling keeps contrast, labels and focus visible (find-2). Gives up: a framework or component library for richer styling, and a server-side record of choices, as the request asks for neither. Assumptions, not sourced claims: the enterprise baseline (SSO, roles, audit, TLS, encrypted storage) is provided by the customer's WebLogic server and deployment process, and security headers are applied there; no listed source states either, so the customer confirms them. find-4 is only the documentation root where WebLogic descriptor and static-content behaviour is checked, and find-5 is a general web security checklist to review against. The WebLogic version is also an assumption to be confirmed. A later grade or request could add a CDN and a second server if uptime needs it. [(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)[(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)[(7)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)[(8)](https://www.w3.org/TR/WCAG22/)[(9)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)[(10)](https://owasp.org/www-project-asvs/)

## 2. Architecture

Delivery grade: production. This is a change to an existing single static page (index.html, repo-2) deployed in the WebLogic document root with context root / (repo-4). The existing architecture stays: one deployable unit with no server code, no database and no build step. The WEB-INF descriptors (repo-3, repo-4) stay unchanged in behaviour. Changes: index.html is restyled (R1), gets a native country select centred horizontally and vertically (R2, R3), and shows the chosen country on the page straight away, replacing any previous choice (R4). The select is a native HTML element so keyboard and screen-reader use come built in (find-1). It has a visible label, enough colour contrast and visible focus, and the selected country sits in a live region (find-2). The country list is the world's countries by common English names, alphabetical, starting on a 'Select a country' prompt (assumption). The choice is not stored, sent or remembered. Visitors are public, with no roles and no sign-in. Baseline controls, provided by the customer's WebLogic server and deployment process (an assumption: no listed source states that WebLogic provides them, so the customer must confirm each): SSO, role-based access and an audit trail for the administrators who deploy; TLS in transit; encrypted storage at rest; secrets: none exist, and any deployment credentials stay in the customer's secrets manager. Security headers such as content-type and framing headers are an assumption: find-5 is only a general checklist of web security controls and does not state that WebLogic sets them, so the customer confirms whether WebLogic or the deployment process applies them. Assumed WebLogic version: the request and repository do not state it, so the plan assumes a currently supported WebLogic Server release that accepts the existing web.xml (servlet 2.5 schema, repo-3) and weblogic.xml (repo-4); the customer must confirm the exact version before release, and the named test pass runs on that version. Backup of the deployed site files: RPO 24 h, RTO 4 h by redeploying from a tagged baseline (assumed, customer can correct). Rollback is by redeploying the earlier tagged version. Monitoring: an availability probe of the page URL plus WebLogic logs sent via OpenTelemetry, with an alert when it stops responding. One region, one WebLogic server as today; no extra redundancy since none is requested. No personal data is collected, so no data-protection regulation is expected (assumption). The docs folder is data, not part of the deployed site. The repository has no tests, so a named browser test pass is part of release.

```mermaid
graph TD
  c_portal_page[Portal page]
  c_weblogic_deployment[WebLogic deployment]
  c_release_recovery[Release, backup and rollback]
  c_availability_monitor[Availability monitoring]
  c_portal_page --> c_weblogic_deployment
  c_release_recovery --> c_weblogic_deployment
  c_availability_monitor --> c_weblogic_deployment
```

### Components

- **Portal page (index.html, existing file, edited)** (`c_portal_page`) — Serves the restyled page with the centred country dropdown and shows the selected country in the browser, with accessible markup, styling and the country list embedded in the one file. [(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)[(7)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)[(8)](https://www.w3.org/TR/WCAG22/) *(depends on: c_weblogic_deployment)*
- **WebLogic deployment (WEB-INF descriptors, unchanged)** (`c_weblogic_deployment`) — Serves the page from the document root at context root / using the existing web.xml and weblogic.xml, with TLS, encrypted storage, and administrator SSO, roles and audit at the customer's server (assumed, to be confirmed by the customer). [(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4) *(depends on: —)*
- **Release, backup and rollback** (`c_release_recovery`) — Tags the current Hello world version as baseline, runs the named test pass (dropdown, selected-country display, keyboard, screen reader, phone and desktop), deploys by the documented steps, backs up the site files with a 24 h recovery point, and holds the restore runbook. [(1)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30) *(depends on: c_weblogic_deployment)*
- **Availability monitoring** (`c_availability_monitor`) — Probes the page address, records server logs and metrics through OpenTelemetry, and raises an alert when the page stops responding. *(depends on: c_weblogic_deployment)*

## 3. Cross-References

- See `data-model.md` for entity definitions.
- See `contracts/` for binding API contracts.
- See `tasks.md` for the ordered execution plan.
- See `research.md` for citations and decision evidence.
