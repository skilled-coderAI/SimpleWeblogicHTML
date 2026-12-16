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
- **Tokens**: 110000 input + 55000 output = 165000 total

| Band | USD | Credits |
|---|---|---|
| Low (clean first pass) | $0.54 | 54 |
| Mid (typical)          | $0.77 | 77 |
| High (heavy debug)     | $1.23 | 123 |

## Per-Task Breakdown

| Task | Complexity | Input tok | Output tok | USD | Credits |
|---|---|---|---|---|---|
| `t1` — Capture the current 'Hello world' version as a tagged baseline so every later change has a proven way back (required by R6 production-grade rollback and R5 keep-deployment). | S | 10000 | 5000 | $0.07 | 7 |
| `t2` — Replace the 'Hello world' page with a responsive personal landing page of placeholder content so visitors see a landing page about the customer (R2, R3, R4). | S | 10000 | 5000 | $0.07 | 7 |
| `t3` — Give the page a deliberate, consistent and accessible look with layout, colour palette and typography for desktop and mobile (R1). | S | 10000 | 5000 | $0.07 | 7 |
| `t4` — Add lightweight placeholder images so the page looks finished without using any of the customer's own content (R1, R3). | S | 10000 | 5000 | $0.07 | 7 |
| `t5` — Write the rollout and rollback procedure and the backup statement with its recovery point, because production grade requires a documented way to deploy, return to 'Hello world' and recover the site files (R5, R6). | S | 10000 | 5000 | $0.07 | 7 |
| `t6` — Write the short runbook and rehearse the way back to 'Hello world', because production grade requires proof that the previous version can be restored (R5, R6). | M | 30000 | 15000 | $0.21 | 21 |
| `t7` — Set up an HTTP availability check with an alert to the operations contact, because production grade requires monitoring that alerts when the page stops responding (R6). | S | 10000 | 5000 | $0.07 | 7 |
| `t8` — Confirm encryption in transit, the security headers and the availability target, and record them with the alert response in the runbook, because production grade requires HTTPS and a stated availability target (R6). | S | 10000 | 5000 | $0.07 | 7 |
| `t9` — Release the finished site through the existing WebLogic Console steps and run the final manual check against every success criterion (R1-R6). | S | 10000 | 5000 | $0.07 | 7 |

## Notes

- Estimate covers downstream coding-agent token usage only. Excludes the planning calls, human review, infrastructure, and third-party API costs. Iteration multiplier 2.5x reflects typical edit/test/repair rounds; the low band assumes a clean first pass, the high band assumes heavy debugging.
