# Implementation Plan

> **How** the system meets `spec.md`. The downstream coding agent treats this document as binding.

## 1. Stack

- **Language**: HTML and CSS (static site, no new language or framework)
- **Frameworks**: Existing Java web application packaging for Oracle WebLogic (WEB-INF/web.xml, WEB-INF/weblogic.xml), unchanged
- **Storage**: None: static files only; no database or backend service from the list is needed
- **Runtime target**: The customer's existing Oracle WebLogic server, same region, installed through the WebLogic Console

**Rationale**: The request fixes a visual refresh only and keeps the current framework, so the change is CSS and light markup edits on the existing static site (repo-1, repo-2), with descriptors unchanged (repo-3, repo-4). CSS custom properties, grid and media queries give a current look and responsive layout without scripts (find-2, find-3). Self-hosting fonts avoids new header or CDN changes (find-5). It gives up richer interactive styling that would need scripts or a new framework, which R2 and R3 rule out. A later grade needs nothing added. Rollback is by redeploying the tagged earlier version. [(1)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)[(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)[(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)[(7)](https://www.w3.org/TR/WCAG22/)[(8)](https://developer.mozilla.org/en-US/docs/Web/CSS)[(9)](https://web.dev/learn/design)[(10)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)[(11)](https://owasp.org/www-project-secure-headers/)

## 2. Architecture

Delivery grade: production. This is a visual refresh of an existing static site (repo-1, repo-2): index.html at the root and descriptors in WEB-INF (repo-3, repo-4), installed through the WebLogic Console with context root '/'. No backend, database, sign-in or roles exist, and none are added (R2). The current framework is kept: plain static HTML served by WebLogic, with CSS added as static files (R3). No new architecture is introduced. Components: a Stylesheet (new static CSS file, linked from index.html), the Page markup (existing index.html, same address and content, only class names and a stylesheet link added), the unchanged WebLogic Deployment, and a Release and Rollback procedure. Region and runtime: the customer's existing WebLogic server, no new region (assumed). Identity: no sign-in on the public pages, as today. The customer's single sign-on, role and audit controls belong to the hosting environment and are unchanged (assumed). Encryption: HTTPS in transit as in the current WebLogic setup; encryption at rest is a hosting-environment control (assumed). Secrets: none are introduced; any in the hosting environment stay in the customer's secrets manager. Fonts and assets are self-hosted so no third-party CDN or header change is needed (find-5). Backups and recovery: a tagged baseline of the current site and the previous deployable archive are kept before release; RPO is the last tagged version, and RTO is 1 hour, the time to redeploy the earlier version through the WebLogic Console (assumed). Monitoring: an OpenTelemetry-compatible or existing uptime probe on the home page, with an alert if it stops serving pages. Release is staged with a tested rollback and a short operator runbook. Quality checks are manual because the repository has no automated tests: a before/after screenshot comparison, a behaviour comparison, a contrast and keyboard check (find-1), and desktop, tablet and phone widths (find-3). The style follows common current practice with CSS (find-2) and is shown to the customer for approval before release. Data: the site stores none, so the data model holds only the audit event for release and approval actions.

```mermaid
graph TD
 c_page_markup[Page markup] --> c_stylesheet[Stylesheet and assets]
 c_weblogic_deployment[WebLogic deployment] --> c_page_markup
 c_weblogic_deployment --> c_stylesheet
 c_release_rollback[Release and rollback] --> c_weblogic_deployment
 c_monitoring[Uptime monitoring and alert] --> c_weblogic_deployment
```

### Components

- **Page markup (index.html)** (`c_page_markup`) — Existing pages keep the same address, content and functions; only a stylesheet link, a viewport setting and class names are added so the new look applies. [(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6) *(depends on: c_stylesheet)*
- **Stylesheet and assets (new)** (`c_stylesheet`) — Holds the modern visual style: colours, self-hosted fonts, spacing, responsive layout for phone, tablet and desktop, readable contrast and visible keyboard focus. Contains no behaviour. [(7)](https://www.w3.org/TR/WCAG22/)[(8)](https://developer.mozilla.org/en-US/docs/Web/CSS)[(9)](https://web.dev/learn/design) *(depends on: —)*
- **WebLogic deployment** (`c_weblogic_deployment`) — Serves the static files from the document root through the unchanged WEB-INF/web.xml and WEB-INF/weblogic.xml, context root '/', installed through the WebLogic Console as today over HTTPS. Static resource caching is checked so visitors get the new look. [(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)[(10)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(depends on: c_page_markup, c_stylesheet)*
- **Release and rollback** (`c_release_rollback`) — Keeps a tagged baseline of the current site, runs the before/after comparison and the customer's approval, performs the staged rollout, proves the rollback by redeploying the earlier version, and holds the operator runbook. [(6)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25) *(depends on: c_weblogic_deployment)*
- **Uptime monitoring and alert** (`c_monitoring`) — Checks the home page after release and alerts the operators if the site stops serving pages. *(depends on: c_weblogic_deployment)*

## 3. Cross-References

- See `data-model.md` for entity definitions.
- See `contracts/` for binding API contracts.
- See `tasks.md` for the ordered execution plan.
- See `research.md` for citations and decision evidence.
