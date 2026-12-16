# Data Model

Entities, fields, and relationships. This is the authoritative schema for the implementation. Migrations or ORM models MUST be derived from this file.

## `e_country_option` — Country option (fixed list inside index.html, not stored)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Stable value of the option, for example the country's common English name |
| `name` | `string` | true | Common English country name shown in the dropdown; list is alphabetical |

## `e_selected_country` — Selected country (in the browser only, not saved)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Equals the chosen country option id; empty until a visitor picks; reset on reload; replaced when a different country is picked |
| `country_option_id` | `string` | false | References e_country_option; shown on the page and announced by screen readers |

## `e_audit_event` — Audit event (kept by the customer's WebLogic and deployment process, not by the page)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Event identifier |
| `actor_id` | `string` | true | Administrator who deployed or changed the site, from the customer's identity provider |
| `action` | `string` | true | For example deploy, rollback, restore |
| `target` | `string` | true | Deployment or file changed |
| `occurred_at` | `datetime` | true | UTC time of the action |

