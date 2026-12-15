# Implementation Plan

> **How** the system meets `spec.md`. The downstream coding agent treats this document as binding.

## 1. Stack

- **Language**: The existing site's language and framework, taken from the repository during exploration; CSS-based styling with named style values
- **Frameworks**: 
- **Storage**: The site's existing storage, unchanged; daily backups with a 24 h recovery point; no new backend service added. Audit and check records (e_audit_event, e_operations_check) are kept in it, append-only
- **Runtime target**: The customer's current hosting and region, unchanged; one region with daily backups. Monitoring: an external uptime check plus OpenTelemetry-compatible logs and metrics, alerting a named person. Backup: the existing hosting's scheduled backup facility. Deployment: the existing hosting's deployment mechanism driven by a scripted, repeatable release with versioned rollback. Task t1 confirms each facility exists and can meet 99.9% availability and RTO 4 h; if not, the customer is told and the figures or tooling are corrected

**Rationale**: The request says to refresh visual design only, so the existing stack stays and no backend service is added; a new framework would risk the existing pages, content and sign-in. Accessibility target is WCAG 2.1 level AA, as in the problem statement. Source find-1 covers WCAG 2.2, which keeps the 2.1 AA criteria for contrast and focus and adds target size; the plan uses it as the checkable bar and the customer can confirm 2.1 or 2.2. find-2 and find-3 guide responsive layout and browser-supported CSS, find-4 gives a before-and-after performance check, and find-5 is optional for named style values. The existing hosting's facilities are used for monitoring, backup and deployment rather than new tooling; the assumption that they meet 99.9% and a 24 h recovery point is checked in t1 and by the monthly availability and restore demonstration. This gives up a full rebuild in return for low risk; a later grade or phase could add new features if the exploration shows a need and the customer agrees. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://web.dev/learn/design)[(3)](https://developer.mozilla.org/en-US/docs/Web/CSS)[(4)](https://web.dev/articles/vitals)[(5)](https://www.w3.org/community/design-tokens/)

## 2. Architecture

Delivery grade: production. Shape: the existing site is kept as is; only its presentation layer (styles, typography, layout, imagery) is refreshed. No repository was provided in the input, so the stack is not yet known; it is taken from the repository during exploration (R1) and the existing stack, pages, content, users, sign-in and data stay unchanged. Components: c_site_survey (R1: written summary of pages, content, behaviours, visitor volumes, personal data, existing sign-in, and the hosting's backup, monitoring and deployment facilities), c_design_system (R3: named style values for colour, type, spacing, within the existing brand identity; WCAG 2.1 level AA is the target, edition fixed to match the problem statement), c_site_presentation (R2/R3: the refreshed pages), c_regression_check (proves every page, function and link still works, on a stated list of browsers and screen sizes, plus Core Web Vitals before and after), c_release_pipeline (repeatable deployment, rollback demonstrated once before go-live, runbooks; it is the component that writes e_audit_event) and c_ops_monitoring (uptime monitoring and alert to a named person, daily backup, restore shown once, availability measurement, and verification of encryption, secrets and GDPR handling). Identity: where the site has sign-in, it keeps the customer's current single sign-on and roles unchanged; if it is a public site with none, none is added (assumption chosen by Teksplan). Existing audit trail and sign-in data stay where they are, unchanged and not copied. Audit: c_release_pipeline writes one e_audit_event record for every release, rollback and setting change, taking the actor from the source-control and deployment identity; records are append-only, kept in the site's existing storage, included in the daily backup and retained for 7 years (assumed, customer can correct). Tenancy: single tenant, the customer's site; no tenant_id is needed. Security verification: c_release_pipeline blocks a release if a secret is found in code or if the site is served without TLS, and takes secrets from the customer's secrets manager; c_ops_monitoring checks TLS validity and that stored data and backups are encrypted at rest, and records each check in e_operations_check. Data protection: c_site_survey records in e_operations_check whether personal data exists; if so, it is handled under GDPR (assumption, no GDPR source is listed) and c_ops_monitoring confirms the retention and access rules before go-live. Recovery: daily backups, RPO 24 h, RTO 4 h (assumed; customer can correct). The restore demonstration result is recorded in e_operations_check. Availability target 99.9% per month (assumed): c_ops_monitoring runs external uptime checks every minute, reports monthly availability against 99.9%, and alerts a named person on failure. Hosting assumption: the existing hosting can meet 99.9%, a daily backup and an RTO of 4 h; c_site_survey confirms this in task t1 from the hosting's documented service level and backup settings, and if it cannot, the customer is told and the figures or hosting are corrected. Monitoring: OpenTelemetry-compatible logs, metrics and uptime checks with alerts. One region, chosen by the customer's current hosting; capacity sized to current visitor volumes found in the survey. Open question: whether a brand guide or mockup exists; until answered the design direction is shown for approval by the customer's reviewer, keeping the existing logo, name and brand colours.

```mermaid
graph TD
 c_site_survey[Site Survey]
 c_design_system[Design System]
 c_site_presentation[Refreshed Site Presentation]
 c_regression_check[Regression and Compatibility Check]
 c_release_pipeline[Release Pipeline]
 c_ops_monitoring[Operations and Recovery]
 c_design_system --> c_site_survey
 c_site_presentation --> c_design_system
 c_site_presentation --> c_site_survey
 c_regression_check --> c_site_presentation
 c_regression_check --> c_site_survey
 c_release_pipeline --> c_regression_check
 c_ops_monitoring --> c_release_pipeline
```

### Components

- **Site Survey** (`c_site_survey`) — Explores the repository and writes the summary of the existing site: pages, content, links, behaviours, stack, visitor volumes, sign-in, personal data, and the hosting's backup, monitoring and deployment facilities and whether they meet 99.9% availability and a 24 h recovery point; records the personal-data (GDPR) finding in e_operations_check; the customer's reviewer confirms it. *(depends on: —)*
- **Design System** (`c_design_system`) — Holds the refreshed visual language as a small set of named style values (colours, typography, spacing, layout, imagery) within the existing brand, meeting WCAG 2.1 AA contrast, focus and target size. *(depends on: c_site_survey)*
- **Refreshed Site Presentation** (`c_site_presentation`) — Applies the design system to every page found in the survey, responsive on desktop and mobile, with existing content, links, behaviour, sign-in and roles untouched. *(depends on: c_design_system, c_site_survey)*
- **Regression and Compatibility Check** (`c_regression_check`) — Verifies every surveyed page, function and link still works, content is preserved, the site displays on the stated browsers and screen sizes, accessibility and Core Web Vitals do not regress. *(depends on: c_site_presentation, c_site_survey)*
- **Release Pipeline** (`c_release_pipeline`) — Repeatable documented release with rollback to the previous version demonstrated once before go-live; writes an append-only e_audit_event record (who, what, when) for every release, rollback and setting change into the site's existing storage; blocks a release when a secret is found in code or TLS is missing; keeps runbooks for deployment, rollback and incident response. *(depends on: c_regression_check)*
- **Operations and Recovery** (`c_ops_monitoring`) — Uptime monitoring every minute with alerts to a named person and a monthly report against the 99.9% availability target; daily backups of site, content and audit records with a 24 h recovery point and one demonstrated restore; verifies TLS, encryption at rest, secrets handling and GDPR handling where personal data exists; records each result in e_operations_check. *(depends on: c_release_pipeline)*

## 3. Cross-References

- See `data-model.md` for entity definitions.
- See `contracts/` for binding API contracts.
- See `tasks.md` for the ordered execution plan.
- See `research.md` for citations and decision evidence.
