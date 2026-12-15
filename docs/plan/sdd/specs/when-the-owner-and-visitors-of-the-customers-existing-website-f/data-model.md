# Data Model

Entities, fields, and relationships. This is the authoritative schema for the implementation. Migrations or ORM models MUST be derived from this file.

## `e_page_inventory` — Page Inventory Entry

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `path` | `string` | true | Page address in the existing site |
| `title` | `string` | true | Page name as visitors know it |
| `behaviours` | `string` | false | Functions on the page (forms, search, sign-in) |
| `links` | `string` | false | Links that must remain present |
| `refresh_status` | `string` | true | Allowed: surveyed, restyled, verified, approved |
| `reviewer_approved_at` | `datetime` | false | When the customer's reviewer approved the new look |

## `e_check_result` — Check Result

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `page_inventory_id` | `string` | true | Reference to e_page_inventory |
| `browser` | `string` | true | Browser and version from the stated list |
| `screen_size` | `string` | true | Desktop or mobile size tested |
| `outcome` | `string` | true | Allowed: pass, fail |
| `checked_at` | `datetime` | true | When checked |

## `e_release` — Release

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `version` | `string` | true | Release version |
| `previous_release_id` | `string` | false | Version to roll back to |
| `status` | `string` | true | Allowed: prepared, live, rolled_back |
| `released_at` | `datetime` | false | Go-live time |

## `e_operations_check` — Operations Check

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id |
| `check_type` | `string` | true | Allowed: personal_data_finding, gdpr_handling, tls, encryption_at_rest, secrets, backup, restore_demo, availability_month, hosting_capability |
| `outcome` | `string` | true | Allowed: pass, fail, not_applicable. For personal_data_finding: pass means personal data found and GDPR handling confirmed, not_applicable means none found. For restore_demo: pass means restored content matched the backup |
| `measured_value` | `string` | false | For example monthly availability percentage, backup age in hours, restore duration |
| `checked_by` | `string` | true | Person or system that ran the check |
| `checked_at` | `datetime` | true | When checked |

## `e_audit_event` — Audit Event

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id. Append-only: records are written once by c_release_pipeline and never edited or deleted before retention ends. Retention 7 years (assumed, customer can correct), included in the daily backup. Existing site audit and sign-in data stay where they are, unchanged and not copied into this entity |
| `actor_id` | `string` | true | Who made the change |
| `action` | `string` | true | What was changed |
| `target` | `string` | true | Page, release or setting affected |
| `occurred_at` | `datetime` | true | When it happened |

