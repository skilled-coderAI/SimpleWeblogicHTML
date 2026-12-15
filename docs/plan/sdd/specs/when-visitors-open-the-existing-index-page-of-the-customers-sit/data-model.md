# Data Model

Entities, fields, and relationships. This is the authoritative schema for the implementation. Migrations or ORM models MUST be derived from this file.

## `e_audit_event` — Audit Event

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `actor_id` | `string` | true | Staff member who published or rolled back, from single sign-on |
| `action` | `string` | true | publish, rollback |
| `target` | `string` | true | Index page version changed |
| `occurred_at` | `datetime` | true | When the change happened |

## `e_page_version` — Index Page Version [(1)](https://www.w3.org/TR/WCAG22/)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `greeting_text` | `string` | true | Default 'Hi, Good Morning!'; English only |
| `greeting_colour` | `string` | true | Green shade chosen to meet 4.5:1 contrast |
| `status` | `string` | true | Allowed: draft, staged, live, rolled_back |
| `published_by` | `string` | false | actor_id of the publisher |
| `published_at` | `datetime` | false | When released |

