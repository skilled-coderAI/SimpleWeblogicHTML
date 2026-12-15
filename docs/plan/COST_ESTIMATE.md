# AI Credit & Cost Estimate

Rough estimate of what it will cost to **build this plan end-to-end with a coding agent**. Computed deterministically by the Cost Estimator agent from per-task complexity, an iteration multiplier, and a default model price book. Tune the price book in your runtime config if you target a different model.

## Pricing Assumptions

- **Model class**: claude-sonnet-5-5
- **Input**: $2.00 / 1M tokens
- **Output**: $10.00 / 1M tokens
- **Iteration multiplier**: 2.5× (edit / test / repair rounds)
- **Credit unit**: 1 credit = $0.01 USD (typical SaaS coding-agent rate)

## Totals

- **Tasks costed**: 18
- **Tokens**: 420000 input + 210000 output = 630000 total

| Band | USD | Credits |
|---|---|---|
| Low (clean first pass) | $2.06 | 206 |
| Mid (typical)          | $2.94 | 294 |
| High (heavy debug)     | $4.70 | 470 |

## Per-Task Breakdown

| Task | Complexity | Input tok | Output tok | USD | Credits |
|---|---|---|---|---|---|
| `t1` — Produce a written summary of the existing site from the repository, so the customer's reviewer can confirm it matches the site they know (R1 asks for exploration first). | M | 30000 | 15000 | $0.21 | 21 |
| `t2` — Capture a before-refresh baseline of the existing site so later checks can prove nothing regressed (the request requires every page, function and link to keep working). | M | 30000 | 15000 | $0.21 | 21 |
| `t3` — Create the automated regression suite that proves every surveyed page, link, function and piece of content still works, so the refresh is checked before release (success criterion: everything still works). | M | 30000 | 15000 | $0.21 | 21 |
| `t4` — Define the refreshed visual language as named style values within the existing brand, with a design direction shown for approval (the open question on a brand guide is unanswered, so direction is proposed). | M | 30000 | 15000 | $0.21 | 21 |
| `t5` — Apply the design to the main page and the shared layout so one page shows the new look end to end on desktop and mobile (thin slice). | M | 30000 | 15000 | $0.21 | 21 |
| `t6` — Apply the design to all remaining content pages so every surveyed content page shows the new look with content and links unchanged. | M | 30000 | 15000 | $0.21 | 21 |
| `t13` — Apply the design to the sign-in screens and role-specific pages, only where the survey found sign-in, so the look is new while single sign-on and roles are unchanged (split from t6 as the Estimator flagged). | S | 10000 | 5000 | $0.07 | 7 |
| `t7` — Prove the refreshed site displays correctly and keeps all content and links on the stated browsers and screen sizes (stated success criteria). | M | 30000 | 15000 | $0.21 | 21 |
| `t14` — Prove the refreshed pages meet the accessibility target WCAG 2.1 level AA that Teksplan chose (split from t7 as the Estimator flagged). | S | 10000 | 5000 | $0.07 | 7 |
| `t15` — Prove the refresh does not slow the site, by comparing Core Web Vitals with the baseline (split from t7 as the Estimator flagged). | S | 10000 | 5000 | $0.07 | 7 |
| `t8` — Make the release repeatable with a pipeline that blocks on failing checks, a found secret or missing TLS, as the production grade requires. | M | 30000 | 15000 | $0.21 | 21 |
| `t16` — Record who changed what and when for every release, rollback and setting change, because the production grade and Teksplan's baseline require an audit trail and the existing audit trail must be preserved (split from t8 as the Estimator flagged). | S | 10000 | 5000 | $0.07 | 7 |
| `t9` — Set up uptime monitoring with an alert to a named person, because the production grade sets a 99.9% monthly availability target. | M | 30000 | 15000 | $0.21 | 21 |
| `t10` — Put daily backups in place with a stated 24 hour recovery point and show one restore working, because the production grade requires restore-checked backups. | M | 30000 | 15000 | $0.21 | 21 |
| `t18` — Verify and record encryption, secrets handling and GDPR handling before go-live, because Teksplan's baseline requires them and the survey may find personal data. | M | 30000 | 15000 | $0.21 | 21 |
| `t11` — Demonstrate rollback to the previous version once before go-live, as the success criteria require. | M | 30000 | 15000 | $0.21 | 21 |
| `t17` — Write the deployment and rollback runbooks so someone other than the author can release and reverse the site (split from t11 as the Estimator flagged; delivered with the release). | S | 10000 | 5000 | $0.07 | 7 |
| `t12` — Release the refreshed site to the live site with a go or no-go check and confirm that sign-in, roles, audit trail and data work unchanged afterwards. | S | 10000 | 5000 | $0.07 | 7 |

## Notes

- Estimate covers downstream coding-agent token usage only. Excludes the planning calls, human review, infrastructure, and third-party API costs. Iteration multiplier 2.5x reflects typical edit/test/repair rounds; the low band assumes a clean first pass, the high band assumes heavy debugging.
