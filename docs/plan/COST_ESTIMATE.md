# AI Credit & Cost Estimate

Rough estimate of what it will cost to **build this plan end-to-end with a coding agent**. Computed deterministically by the Cost Estimator agent from per-task complexity, an iteration multiplier, and a default model price book. Tune the price book in your runtime config if you target a different model.

## Pricing Assumptions

- **Model class**: claude-sonnet-5-5
- **Input**: $2.00 / 1M tokens
- **Output**: $10.00 / 1M tokens
- **Iteration multiplier**: 2.5× (edit / test / repair rounds)
- **Credit unit**: 1 credit = $0.01 USD (typical SaaS coding-agent rate)

## Totals

- **Tasks costed**: 9
- **Tokens**: 170000 input + 85000 output = 255000 total

| Band | USD | Credits |
|---|---|---|
| Low (clean first pass) | $0.83 | 83 |
| Mid (typical)          | $1.19 | 119 |
| High (heavy debug)     | $1.90 | 190 |

## Per-Task Breakdown

| Task | Complexity | Input tok | Output tok | USD | Credits |
|---|---|---|---|---|---|
| `t1` — Record the current index page (content, links, look) as a before baseline so the restyle can be compared and nothing it offered is lost. | S | 10000 | 5000 | $0.07 | 7 |
| `t2` — Add the fixed English greeting 'Hi, Good Morning!' in green text to the index page, delivering R2 and R3 as the thin slice with a contrast-safe shade. | S | 10000 | 5000 | $0.07 | 7 |
| `t3` — Restyle the index page in place with plain CSS (colours, fonts, spacing, responsive layout) consistent with the site's brand, delivering R1. | M | 30000 | 15000 | $0.21 | 21 |
| `t4` — Confirm the publish path uses the existing sign-in and roles and writes an audit event per publish, because the production grade and staff publishing require it. | M | 30000 | 15000 | $0.21 | 21 |
| `t5` — Keep the previous index page version and prove a rollback works, since the request demands a tested way back. | M | 30000 | 15000 | $0.21 | 21 |
| `t6` — Add an availability check on the index page over TLS with an alert to the responsible team, to meet the 99.9% availability target. | S | 10000 | 5000 | $0.07 | 7 |
| `t7` — Confirm backups of the page content and configuration meet the 24 h recovery point and restore successfully, as the production grade requires. | S | 10000 | 5000 | $0.07 | 7 |
| `t8` — Write the runbook for staged release and rollback so the operations team can return to the previous page unaided. | S | 10000 | 5000 | $0.07 | 7 |
| `t9` — Release the restyled page in stages to real customers and verify the success criteria in production. | M | 30000 | 15000 | $0.21 | 21 |

## Notes

- Estimate covers downstream coding-agent token usage only. Excludes the planning calls, human review, infrastructure, and third-party API costs. Iteration multiplier 2.5x reflects typical edit/test/repair rounds; the low band assumes a clean first pass, the high band assumes heavy debugging.
