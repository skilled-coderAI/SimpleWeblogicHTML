# Data Model

Entities, fields, and relationships. This is the authoritative schema for the implementation. Migrations or ORM models MUST be derived from this file.

## `e_index_page` — Index Page Content [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://www.w3.org/TR/css-color-4/)[(3)](https://html.spec.whatwg.org/)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Single fixed record identifying the index page. |
| `greeting_text` | `string` | true | Exactly "good morning", lowercase, as the request states (R2). This is fixed content held in the page source, not a database. |
| `text_colour` | `string` | true | A red colour value as defined by CSS Color Level 4. It must reach at least 4.5:1 contrast against the page background under WCAG 2.2 SC 1.4.3 (R3). |
| `background_colour` | `string` | true | Page background used to check the text colour's contrast. No other styling is added. |
| `language` | `string` | true | Document language declared per the HTML standard. |
| `updated_at` | `datetime` | false | When the page content was last changed. |

## `e_audit_event` — Audit Event

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique event id. |
| `actor_id` | `string` | true | The authorised staff member who changed the page. |
| `action` | `string` | true | Allowed values: page_published, page_changed. |
| `target` | `string` | true | The changed record, here e_index_page. |
| `occurred_at` | `datetime` | true | When the change happened. Not recorded at mvp; must be recorded before staging. |

