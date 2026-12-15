# Implementation Plan

> **How** the system meets `spec.md`. The downstream coding agent treats this document as binding.

## 1. Stack

- **Language**: HTML and CSS
- **Frameworks**: 
- **Storage**: None. The page is one static file with no database or backend service.
- **Runtime target**: One static file host serving HTTPS from a single pinned region, chosen because the request names no host, region or uptime need. The region is to be confirmed with the customer.

**Rationale**: Plain HTML and CSS is the smallest thing that meets R1 to R3. The HTML standard is enough for a minimal page and CSS Color Level 4 defines the red text colour (find-3, find-2). No framework, database or service from the backend list is needed, because the page only shows fixed public text.

The red is darkened from pure red to meet the WCAG 2.2 contrast minimum, trading the brightest red for readability (find-1).

HTTPS comes from the host, or from Let's Encrypt if the host lacks it (find-5). Validity is checked with the W3C Nu Html Checker (find-4).

Given up at mvp: SSO, roles, a recorded audit trail, backups beyond the source, monitoring, redundancy and a repeatable deployment.

A later staging grade adds a repeatable deployment, separate environments, an automated check of the text and colour, OpenTelemetry-based reachability monitoring with alerts, the recorded audit trail and restricted, role-based change access with SSO to the customer's identity provider. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://www.w3.org/TR/css-color-4/)[(3)](https://html.spec.whatwg.org/)[(4)](https://validator.w3.org/nu/)[(5)](https://letsencrypt.org/)

## 2. Architecture

Delivery grade: mvp. The design is one static index page, served over HTTPS from a single static file host. Visitors open the site's index address and see the exact lowercase text "good morning" in red, with nothing else on the page (R1, R2, R3).

The page is built from plain HTML and CSS. It has no backend, database, API or backend service, because the page shows only fixed public content (find-3).

The red is a standard, clearly red text colour. Pure red on white falls below the 4.5:1 contrast minimum for normal text in WCAG 2.2 SC 1.4.3, so the text uses a darker red that reaches at least 4.5:1 on the page background. This is to be confirmed with a contrast checker (find-1, find-2).

Controls kept at mvp:
- Visitors: public read with no sign-in, as the request's assumptions state, so no sign-in component is needed.
- Encryption in transit: HTTPS on the host. A free Let's Encrypt certificate is used only if the host does not already provide HTTPS (find-5).
- Changes: only the customer's authorised staff change the page, through the host's own account access.
- Secrets: the page holds none. Host credentials stay in that host account and never in the page.
- Data protection: none applies, because the page holds no personal, payment, health or financial data.
- Release check: the page is checked with the W3C Nu Html Checker before release (find-4).
- Recovery: RPO is the last saved version of the page source and RTO is 1 day; the page is recreated from its source and republished.

Chosen where the request is silent: one host in one region with no redundancy, because a greeting page has no uptime requirement.

Left out at mvp:
- Single sign-on with the customer's identity provider (OpenID Connect or SAML 2.0 with SCIM), if the page or its editing must be restricted.
- Role-based access for who may change the page.
- A recorded audit trail; e_audit_event is defined now but not yet written.
- Backups beyond the source copy.
- Monitoring and alerting through OpenTelemetry.
- Branding, other languages and a time-of-day greeting.

Must be added before staging:
- A repeatable deployment.
- An automated check that the page shows "good morning" in red.
- Reachability monitoring with alerts.
- The audit trail of page changes.
- Restricted, role-based access to who can change the page.

```mermaid
graph TD
  c_static_host[Static Page Host] --> c_index_page[Index Page]
```

### Components

- **Index Page** (`c_index_page`) — The single static HTML document at the site's index address. It shows only the text "good morning", styled in a red that meets the WCAG 2.2 contrast minimum, and declares its document language and character encoding. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://www.w3.org/TR/css-color-4/)[(3)](https://html.spec.whatwg.org/) *(depends on: —)*
- **Static Page Host** (`c_static_host`) — Serves the Index Page to visitors over HTTPS from one region. Change access is limited to the customer's authorised staff. [(5)](https://letsencrypt.org/) *(depends on: c_index_page)*

## 3. Cross-References

- See `data-model.md` for entity definitions.
- See `contracts/` for binding API contracts.
- See `tasks.md` for the ordered execution plan.
- See `research.md` for citations and decision evidence.
