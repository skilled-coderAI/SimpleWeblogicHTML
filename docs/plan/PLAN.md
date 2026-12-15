# Execution Plan (PRD)

Plan 1, saved from TeksPlan on 2026-12-15.

## Request

Make the index page look more stylish and visually appealing. Also, display a greeting message such as **"Hi, Good Morning!"** in green text.

## Proposal

When visitors open the existing index page of the customer's site, they want to see a more stylish, visually appealing page that greets them with a message such as "Hi, Good Morning!" in green text, so they feel welcomed and the page reflects well on the organisation. The domain is a small visual and content change to an existing web page. The request names no regulations and no systems to connect to.

## Requirements

- Record the current index page (content, links, look) as a before baseline so the restyle can be compared and nothing it offered is lost.
- Confirm the publish path uses the existing sign-in and roles and writes an audit event per publish, because the production grade and staff publishing require it.
- Keep the previous index page version and prove a rollback works, since the request demands a tested way back.
- Add an availability check on the index page over TLS with an alert to the responsible team, to meet the 99.9% availability target.
- Confirm backups of the page content and configuration meet the 24 h recovery point and restore successfully, as the production grade requires.
- Write the runbook for staged release and rollback so the operations team can return to the previous page unaided.

## Acceptance checks

- A reviewer comparing the index page before and after the change agrees that it looks more stylish and visually appealing, using a before and after comparison agreed with the customer.
- The index page shows a greeting message such as "Hi, Good Morning!" when a visitor opens it.
- The greeting text is green, which a reviewer can see on screen.
- Everything the index page offered before the change still works and is still visible after the change.
- The restyled index page with the greeting is readable on a desktop and a phone screen, without text overlapping or being cut off.
- The greeting colour has enough contrast against its background to be read comfortably, checked against the common accessibility contrast guideline.
- The change can be released to real customers with a tested way to return to the previous index page, and a person can carry out that return by following a written runbook.
- After release, monitoring shows whether the index page is available and an alert reaches the responsible team if it stops loading.
- The index page and the greeting expose no secrets and no personal data, and the page is served over an encrypted connection.
- Open docs/index-baseline/checklist.md and see every visible link and content block of the current page listed, each with its target
- Open the two screenshots and see the current page at desktop and phone widths
- Unit / integration test covering each criterion above.

## Solution

- **Language:** HTML, CSS and the existing site's language
- **Frameworks:** Plain CSS (flexbox/grid), no new library
- **Storage:** None added; page content and configuration stay in the existing repository and hosting, encrypted at rest and backed up
- **Runtime target:** The site's existing hosting and region, unchanged, served over TLS

## Open concern

risk-1 (Medium): When the restyled index page is published to all visitors, a layout or markup change can hide or break existing links, forms or content, so visitors on the public entry page can no longer reach what the page offered before. [(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

**Resolution:** The coding agent lists everything the current index page offers before editing and checks each item is still visible and working after the change, on desktop and phone. The customer signs off the before and after comparison before the full release.

## Decision

Delivery grade: production. This is an in-place change to the existing public index page (R1 restyle, R2 greeting, R3 green text). No new pages, modules or features. The page's audience, hosting and staff sign-in stay as they are, so the design adds no new services and no data store. The request names no regulations or enterprise systems. Shape: the index page stays a static, publicly served page behind the existing hosting, with the restyle and greeting delivered as markup and plain CSS (find-2, find-3). Greeting: fixed English text 'Hi, Good Morning!' for all visitors, no personal data collected, so no data-protection regime is triggered (assumption from the request). Green: the team picks a shade that meets the 4.5:1 normal-text contrast minimum of WCAG 2.2 SC 1.4.3 against its background (find-1; the source asks that the criterion numbers be confirmed). Layout is responsive so it reads on desktop and phone without overlap or cut-off. Existing page content and links stay visible and working. Identity: staff publish through the company's existing single sign-on (OIDC or SAML, as already set up), with role-based access so only authorised people publish; this is assumed unchanged. Audit: every publish is recorded in e_audit_event (who, what, when). Encryption: TLS in transit, any stored content and backups encrypted at rest. Secrets: kept in the customer's existing secrets manager, never in the page source. Backups: page content and configuration, RPO 24 h (assumed, customer can change), RTO 4 h (assumed). Availability target 99.9% per month (assumed). Single region as already hosted, no extra region because no driver asks for one. Monitoring: OpenTelemetry-based availability check on the index page, with an alert to the responsible team when it stops loading. Rollout: staged release (small share of visitors first, then all), with a tested rollback to the previous index page version and a written runbook for operations. Verification: before/after comparison agreed with the customer, contrast check, phone and desktop checks, and a check that everything the page offered before still works. The request is a visual and content change to an existing page, so the existing stack stays and plain CSS covers the restyle and green text with no dependency (find-2, find-3). No backend service from the list is needed. The green shade must meet WCAG 2.2 contrast (find-1). A time-based greeting (find-4) is not used because the request asks for one fixed message; it can be added later. This gives up a richer design system for lower risk and an easy rollback. Production grade adds staged release, rollback runbook, monitoring and alerting on top of the small change. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://developer.mozilla.org/en-US/docs/Web/CSS/color)[(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)
