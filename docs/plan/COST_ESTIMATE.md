# AI Credit & Cost Estimate

Rough estimate of what it will cost to **build this plan end-to-end with a coding agent**. Computed deterministically by the Cost Estimator agent from per-task complexity, an iteration multiplier, and a default model price book. Tune the price book in your runtime config if you target a different model.

## Pricing Assumptions

- **Model class**: claude-sonnet-5-5
- **Input**: $2.00 / 1M tokens
- **Output**: $10.00 / 1M tokens
- **Iteration multiplier**: 2.5× (edit / test / repair rounds)
- **Credit unit**: 1 credit = $0.01 USD (typical SaaS coding-agent rate)

## Totals

- **Tasks costed**: 5
- **Tokens**: 50000 input + 25000 output = 75000 total

| Band | USD | Credits |
|---|---|---|
| Low (clean first pass) | $0.24 | 24 |
| Mid (typical)          | $0.35 | 35 |
| High (heavy debug)     | $0.56 | 56 |

## Per-Task Breakdown

| Task | Complexity | Input tok | Output tok | USD | Credits |
|---|---|---|---|---|---|
| `t1` — A valid, minimal index document exists at the site root that declares its document language and character encoding and has an empty body ready for the greeting. | S | 10000 | 5000 | $0.07 | 7 |
| `t2` — The index page shows exactly the lowercase text "good morning" in a red that reaches at least 4.5:1 contrast on the page background, and nothing else. | S | 10000 | 5000 | $0.07 | 7 |
| `t3` — Visitors can open the site's index address over HTTPS and see the red greeting, giving the mvp baseline control of encryption in transit that the architecture requires. | S | 10000 | 5000 | $0.07 | 7 |
| `t4` — Only the customer's named authorised staff can change the published page, as the request's assumption that changes are made only by authorised staff and the architecture's change-access control require. | S | 10000 | 5000 | $0.07 | 7 |
| `t5` — A saved source copy and DEPLOY.md let the page be republished within the 1-day recovery time the architecture states, with no secrets in the page or its notes, as the request's assumption that secrets stay out of the page's content requires. | S | 10000 | 5000 | $0.07 | 7 |

## Notes

- Estimate covers downstream coding-agent token usage only. Excludes the planning calls, human review, infrastructure, and third-party API costs. Iteration multiplier 2.5x reflects typical edit/test/repair rounds; the low band assumes a clean first pass, the high band assumes heavy debugging.
