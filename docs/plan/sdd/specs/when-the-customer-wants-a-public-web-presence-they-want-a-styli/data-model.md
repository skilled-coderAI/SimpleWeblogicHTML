# Data Model

Entities, fields, and relationships. This is the authoritative schema for the implementation. Migrations or ORM models MUST be derived from this file.

## `e_audit_event` — Audit Event

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | `string` | true | Unique id of the event: the commit hash for a commit, or the deployment log entry identifier for a deploy or rollback |
| `actor_id` | `string` | true | Source: for commit, the repository commit author; for deploy and rollback, the administrator user name in the WebLogic server's deployment log entry |
| `action` | `string` | true | Allowed values: commit, deploy, rollback. commit comes from repository history; deploy and rollback come from the WebLogic Console deployment log entries |
| `target` | `string` | true | Source: for commit, the changed file paths in the commit; for deploy and rollback, the deployment name in the WebLogic log entry |
| `occurred_at` | `datetime` | true | Source: the commit date in repository history, or the timestamp of the WebLogic Console deployment log entry. Held in those existing records, not in a new database. Retention: repository history and server log retention apply (assumption, see overview) |

