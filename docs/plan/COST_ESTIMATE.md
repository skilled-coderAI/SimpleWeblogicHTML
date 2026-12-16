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
| `t1` — A tagged baseline of the current site and a before-state archive exist, so the rollback has a known earlier version (production grade requires a tested way back). | S | 10000 | 5000 | $0.07 | 7 |
| `t2` — The modern visual style exists as one static stylesheet with self-hosted fonts, readable contrast, visible keyboard focus and a responsive layout, so R1 can be delivered without behaviour. | M | 30000 | 15000 | $0.21 | 21 |
| `t3` — The existing home page shows the new look at the same address with the same content, by adding only a stylesheet link, a viewport setting and class names. | S | 10000 | 5000 | $0.07 | 7 |
| `t4` — The refreshed site installs on the existing WebLogic server through the same Console steps, unchanged descriptors and correct static caching, so visitors get the new look. | M | 30000 | 15000 | $0.21 | 21 |
| `t5` — The refresh is proven visual only, readable and responsive in the visitors' browsers, by manual before/after comparison because the repository has no automated tests. | M | 30000 | 15000 | $0.21 | 21 |
| `t6` — The customer approves the new look and the rollback is proven, so release can go ahead (the request gives rollback by redeploying the earlier version as a success criterion). | S | 10000 | 5000 | $0.07 | 7 |
| `t7` — Operators are alerted if the site stops serving pages after release (the request requires monitoring and an alert). | S | 10000 | 5000 | $0.07 | 7 |
| `t8` — The operators have a short runbook for the staged rollout and rollback, since the production grade calls for rollout, rollback and runbooks. | S | 10000 | 5000 | $0.07 | 7 |
| `t9` — The refreshed site is released to production in stages and verified, with monitoring live. | M | 30000 | 15000 | $0.21 | 21 |

## Notes

- Estimate covers downstream coding-agent token usage only. Excludes the planning calls, human review, infrastructure, and third-party API costs. Iteration multiplier 2.5x reflects typical edit/test/repair rounds; the low band assumes a clean first pass, the high band assumes heavy debugging.
