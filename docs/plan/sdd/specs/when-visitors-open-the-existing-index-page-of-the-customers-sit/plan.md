# Implementation Plan

> **How** the system meets `spec.md`. The downstream coding agent treats this document as binding.

## 1. Stack

- **Language**: HTML, CSS and the existing site's language
- **Frameworks**: Plain CSS (flexbox/grid), no new library
- **Storage**: None added; page content and configuration stay in the existing repository and hosting, encrypted at rest and backed up
- **Runtime target**: The site's existing hosting and region, unchanged, served over TLS

**Rationale**: The request is a visual and content change to an existing page, so the existing stack stays and plain CSS covers the restyle and green text with no dependency (find-2, find-3). No backend service from the list is needed. The green shade must meet WCAG 2.2 contrast (find-1). A time-based greeting (find-4) is not used because the request asks for one fixed message; it can be added later. This gives up a richer design system for lower risk and an easy rollback. Production grade adds staged release, rollback runbook, monitoring and alerting on top of the small change. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://developer.mozilla.org/en-US/docs/Web/CSS/color)[(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

## 2. Architecture

Delivery grade: production. This is an in-place change to the existing public index page (R1 restyle, R2 greeting, R3 green text). No new pages, modules or features. The page's audience, hosting and staff sign-in stay as they are, so the design adds no new services and no data store. The request names no regulations or enterprise systems. Shape: the index page stays a static, publicly served page behind the existing hosting, with the restyle and greeting delivered as markup and plain CSS (find-2, find-3). Greeting: fixed English text 'Hi, Good Morning!' for all visitors, no personal data collected, so no data-protection regime is triggered (assumption from the request). Green: the team picks a shade that meets the 4.5:1 normal-text contrast minimum of WCAG 2.2 SC 1.4.3 against its background (find-1; the source asks that the criterion numbers be confirmed). Layout is responsive so it reads on desktop and phone without overlap or cut-off. Existing page content and links stay visible and working. Identity: staff publish through the company's existing single sign-on (OIDC or SAML, as already set up), with role-based access so only authorised people publish; this is assumed unchanged. Audit: every publish is recorded in e_audit_event (who, what, when). Encryption: TLS in transit, any stored content and backups encrypted at rest. Secrets: kept in the customer's existing secrets manager, never in the page source. Backups: page content and configuration, RPO 24 h (assumed, customer can change), RTO 4 h (assumed). Availability target 99.9% per month (assumed). Single region as already hosted, no extra region because no driver asks for one. Monitoring: OpenTelemetry-based availability check on the index page, with an alert to the responsible team when it stops loading. Rollout: staged release (small share of visitors first, then all), with a tested rollback to the previous index page version and a written runbook for operations. Verification: before/after comparison agreed with the customer, contrast check, phone and desktop checks, and a check that everything the page offered before still works.

```mermaid
graph TD
 c_index_page[Index Page] --> c_page_release[Page Release]
 c_page_release --> c_sign_in[Staff Sign-in]
 c_monitoring[Page Monitoring] --> c_index_page
```

### Components

- **Index Page** (`c_index_page`) — The existing public index page, restyled in place (responsive layout, fonts, colours, spacing consistent with the site's brand) and showing the green greeting 'Hi, Good Morning!' with accessible contrast, while keeping everything it offered before. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://developer.mozilla.org/en-US/docs/Web/CSS/color)[(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(depends on: c_page_release)*
- **Page Release** (`c_page_release`) — Publishes index page versions through the existing sign-in and roles, releases in stages, keeps the previous version for tested rollback, runs the runbook, and writes an audit event for each publish. *(depends on: c_sign_in)*
- **Staff Sign-in** (`c_sign_in`) — Existing company single sign-on (OIDC or SAML) and role check so only authorised people publish; unchanged by this work. *(depends on: —)*
- **Page Monitoring** (`c_monitoring`) — Checks that the index page loads over an encrypted connection, reports availability against 99.9%, and alerts the responsible team when it stops loading. *(depends on: c_index_page)*

## 3. Cross-References

- See `data-model.md` for entity definitions.
- See `contracts/` for binding API contracts.
- See `tasks.md` for the ordered execution plan.
- See `research.md` for citations and decision evidence.
