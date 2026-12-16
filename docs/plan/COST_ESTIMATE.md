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
| `t1` — Capture the current 'Hello world' version as a tagged baseline so every later change has a proven way back (production grade requires rollback, and the request says the existing deployment must keep working). | S | 10000 | 5000 | $0.07 | 7 |
| `t2` — Deliver a working thin slice: the existing page shows a native country dropdown that displays the chosen country straight away (R2, R3, R4). | M | 30000 | 15000 | $0.21 | 21 |
| `t3` — Make the page stylish with the dropdown centred horizontally and vertically on desktop and phone-sized screens (R1, R2), against a design that a named person has agreed in writing before styling starts. | M | 30000 | 15000 | $0.21 | 21 |
| `t4` — Prove the page can be used by keyboard and screen reader, as the success criteria require. | S | 10000 | 5000 | $0.07 | 7 |
| `t5` — Add security response headers where WebLogic allows, as the production baseline asks, without changing how the page is served. | S | 10000 | 5000 | $0.07 | 7 |
| `t6` — Set up availability monitoring because production grade requires an alert when the page stops responding, and show the alert fires. | M | 30000 | 15000 | $0.21 | 21 |
| `t7` — Back up the deployed site files with a 24-hour recovery point, show a backup restores, and write the restore runbook, as the success criteria require. | S | 10000 | 5000 | $0.07 | 7 |
| `t8` — Release the change to WebLogic by the documented steps after a named test pass (the request requires deployment by documented steps and a test pass before release). | M | 30000 | 15000 | $0.21 | 21 |
| `t9` — Prove rollback works by rehearsing a redeploy of the tagged baseline, as the production grade and the success criteria require a way back to the previous page. | S | 10000 | 5000 | $0.07 | 7 |

## Notes

- Estimate covers downstream coding-agent token usage only. Excludes the planning calls, human review, infrastructure, and third-party API costs. Iteration multiplier 2.5x reflects typical edit/test/repair rounds; the low band assumes a clean first pass, the high band assumes heavy debugging.
