# Data Model

Entities, fields, and relationships. This is the authoritative schema for the implementation. Migrations or ORM models MUST be derived from this file.

## `e_audit_event` — Audit event

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `actor_id` | `string` | true | Who released, approved or rolled back; taken from the customer's release records |
| `action` | `string` | true | Allowed: style_approved, released, rolled_back |
| `target` | `string` | true | Version tag of the site |
| `occurred_at` | `datetime` | true | UTC time of the action |

