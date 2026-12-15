# Execution Plan (PRD)

Plan 1, saved from TeksPlan on 2026-12-15.

## Request

explore the repo just modernize this site

Decisions the customer confirmed before planning (settled; don't ask about them again):
- Q: What should modernizing this site mainly cover?
  A: Refresh the visual design

## Proposal

When the owner and visitors of the customer's existing website find its look dated, the business wants the site modernized, mainly by refreshing its visual design, starting from an exploration of the repository to understand what exists, so the site looks current without losing what it already does. The domain is a public or business website refresh. No regulations or external systems are named; the repository is the source of what exists.

## Requirements

- Produce a written summary of the existing site from the repository, so the customer's reviewer can confirm it matches the site they know (R1 asks for exploration first).
- Create the automated regression suite that proves every surveyed page, link, function and piece of content still works, so the refresh is checked before release (success criterion: everything still works).
- Apply the design to the sign-in screens and role-specific pages, only where the survey found sign-in, so the look is new while single sign-on and roles are unchanged (split from t6 as the Estimator flagged).
- Make the release repeatable with a pipeline that blocks on failing checks, a found secret or missing TLS, as the production grade requires.
- Record who changed what and when for every release, rollback and setting change, because the production grade and Teksplan's baseline require an audit trail and the existing audit trail must be preserved (split from t8 as the Estimator flagged).
- Set up uptime monitoring with an alert to a named person, because the production grade sets a 99.9% monthly availability target.
- Put daily backups in place with a stated 24 hour recovery point and show one restore working, because the production grade requires restore-checked backups.
- Verify and record encryption, secrets handling and GDPR handling before go-live, because Teksplan's baseline requires them and the survey may find personal data.
- Demonstrate rollback to the previous version once before go-live, as the success criteria require.
- Write the deployment and rollback runbooks so someone other than the author can release and reverse the site (split from t11 as the Estimator flagged; delivered with the release).

## Acceptance checks

- A written summary of the existing site, based on the repository, lists its pages, content and main behaviours, and the customer's reviewer can confirm it matches the site they know
- The refreshed site shows a visibly updated visual design (colours, typography, layout and imagery) across every page identified in the exploration, and the customer's reviewer approves the new look
- Every page and function listed in the exploration still works after the refresh, checked by a person or an automated test before release
- Content and links that existed before the refresh are still present afterwards, except where the customer chose to change them
- The refreshed site displays correctly on current desktop and mobile browsers, checked on a stated list of browsers and screen sizes
- The release can be repeated from a documented procedure and rolled back to the previous version, and the rollback is demonstrated once before go-live
- Monitoring and alerting show whether the live site is up, and a named person receives an alert when it is not
- A recovery point for the site and its content is stated, and a restore from backup is shown to work once
- Any sign-in, roles and audit trail that already exist on the site keep working unchanged after the refresh
- Open docs/site-inventory.md and check that every page route or file found in the repository has one row with its links
- Open docs/site-survey.md and see sections for stack, behaviours, sign-in and roles, personal data (yes or no, GDPR noted), visitor volumes and hosting region
- Open the brand guide section of docs/site-survey.md and see either the customer's answer to the brand guide or mockup question, or the recorded decision that no guide was supplied and a design direction will be proposed for approval

## Solution

- **Language:** The existing site's language and framework, taken from the repository during exploration; CSS-based styling with named style values
- **Storage:** The site's existing storage, unchanged; daily backups with a 24 h recovery point; no new backend service added. Audit and check records (e_audit_event, e_operations_check) are kept in it, append-only
- **Runtime target:** The customer's current hosting and region, unchanged; one region with daily backups. Monitoring: an external uptime check plus OpenTelemetry-compatible logs and metrics, alerting a named person. Backup: the existing hosting's scheduled backup facility. Deployment: the existing hosting's deployment mechanism driven by a scripted, repeatable release with versioned rollback. Task t1 confirms each facility exists and can meet 99.9% availability and RTO 4 h; if not, the customer is told and the figures or tooling are corrected

## Open concern

risk_1 (Medium): When the visual refresh changes colours, type sizes, spacing or focus styles, text contrast, keyboard focus visibility or tap-target size can fall below the accessibility bar, so visitors who use assistive technology or have low vision can no longer read or use pages they could use before. The plan states WCAG 2.1 AA, but the listed source is WCAG 2.2, so the edition is not settled. [(1)](https://www.w3.org/TR/WCAG22/)

**Resolution:** The customer confirms in writing the edition and level (2.1 AA or 2.2 AA) before task t4 starts; if no answer is given by that date, the coding agent proceeds with WCAG 2.2 AA, which also meets 2.1 AA, and the customer may relax it later. The coding agent adds contrast, focus-visibility and target-size checks for every page, and an automated accessibility scan plus a keyboard-only walkthrough must pass before release, shown by a tester tabbing through each page and the scan reporting no failures at the chosen level.

## Decision

Delivery grade: production. Shape: the existing site is kept as is; only its presentation layer (styles, typography, layout, imagery) is refreshed. No repository was provided in the input, so the stack is not yet known; it is taken from the repository during exploration (R1) and the existing stack, pages, content, users, sign-in and data stay unchanged. Components: c_site_survey (R1: written summary of pages, content, behaviours, visitor volumes, personal data, existing sign-in, and the hosting's backup, monitoring and deployment facilities), c_design_system (R3: named style values for colour, type, spacing, within the existing brand identity; WCAG 2.1 level AA is the target, edition fixed to match the problem statement), c_site_presentation (R2/R3: the refreshed pages), c_regression_check (proves every page, function and link still works, on a stated list of browsers and screen sizes, plus Core Web Vitals before and after), c_release_pipeline (repeatable deployment, rollback demonstrated once before go-live, runbooks; it is the component that writes e_audit_event) and c_ops_monitoring (uptime monitoring and alert to a named person, daily backup, restore shown once, availability measurement, and verification of encryption, secrets and GDPR handling). Identity: where the site has sign-in, it keeps the customer's current single sign-on and roles unchanged; if it is a public site with none, none is added (assumption chosen by Teksplan). Existing audit trail and sign-in data stay where they are, unchanged and not copied. Audit: c_release_pipeline writes one e_audit_event record for every release, rollback and setting change, taking the actor from the source-control and deployment identity; records are append-only, kept in the site's existing storage, included in the daily backup and retained for 7 years (assumed, customer can correct). Tenancy: single tenant, the customer's site; no tenant_id is needed. Security verification: c_release_pipeline blocks a release if a secret is found in code or if the site is served without TLS, and takes secrets from the customer's secrets manager; c_ops_monitoring checks TLS validity and that stored data and backups are encrypted at rest, and records each check in e_operations_check. Data protection: c_site_survey records in e_operations_check whether personal data exists; if so, it is handled under GDPR (assumption, no GDPR source is listed) and c_ops_monitoring confirms the retention and access rules before go-live. Recovery: daily backups, RPO 24 h, RTO 4 h (assumed; customer can correct). The restore demonstration result is recorded in e_operations_check. Availability target 99.9% per month (assumed): c_ops_monitoring runs external uptime checks every minute, reports monthly availability against 99.9%, and alerts a named person on failure. Hosting assumption: the existing hosting can meet 99.9%, a daily backup and an RTO of 4 h; c_site_survey confirms this in task t1 from the hosting's documented service level and backup settings, and if it cannot, the customer is told and the figures or hosting are corrected. Monitoring: OpenTelemetry-compatible logs, metrics and uptime checks with alerts. One region, chosen by the customer's current hosting; capacity sized to current visitor volumes found in the survey. Open question: whether a brand guide or mockup exists; until answered the design direction is shown for approval by the customer's reviewer, keeping the existing logo, name and brand colours. The request says to refresh visual design only, so the existing stack stays and no backend service is added; a new framework would risk the existing pages, content and sign-in. Accessibility target is WCAG 2.1 level AA, as in the problem statement. Source find-1 covers WCAG 2.2, which keeps the 2.1 AA criteria for contrast and focus and adds target size; the plan uses it as the checkable bar and the customer can confirm 2.1 or 2.2. find-2 and find-3 guide responsive layout and browser-supported CSS, find-4 gives a before-and-after performance check, and find-5 is optional for named style values. The existing hosting's facilities are used for monitoring, backup and deployment rather than new tooling; the assumption that they meet 99.9% and a 24 h recovery point is checked in t1 and by the monthly availability and restore demonstration. This gives up a full rebuild in return for low risk; a later grade or phase could add new features if the exploration shows a need and the customer agrees. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://web.dev/learn/design)[(3)](https://developer.mozilla.org/en-US/docs/Web/CSS)[(4)](https://web.dev/articles/vitals)[(5)](https://www.w3.org/community/design-tokens/)
