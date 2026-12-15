# Non-Functional Test Specifications

Performance, security, reliability, observability, and accessibility budgets. Each row is a measurable assertion the build pipeline must enforce.

| ID | Category | Requirement | Measurement | Threshold |
|---|---|---|---|---|
| `nf1` | performance | Core Web Vitals on every page are no worse than the t2 baseline. | Compare LCP, INP and CLS per page against docs/baseline.md at the 75th percentile. | Assumed: LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1, or no worse than baseline for each page. |
| `nf2` | security | Traffic encrypted, secrets out of code, and sign-in and role access unchanged. | Scan the repository and pipeline logs for secrets, check HTTPS only, and run the role-by-page access checks. | 0 secrets found, 100% of requests over TLS, and 0 differences in role access against baseline. |
| `nf3` | reliability | Backups and rollback work as stated. | Restore the latest backup to a separate environment, and time one rollback on staging. | Recovery point 24 hours, restore within 4 h, rollback demonstrated once before go-live, availability 99.9% per month. |
| `nf4` | observability | Uptime monitoring alerts a named person. | Take staging offline on purpose and measure time to alert, then time to recovery notice. | Alert received within 5 minutes of the outage; recovery notice sent after the check turns green. |
| `nf5` | accessibility | All pages meet WCAG 2.1 AA as stated in the plan. | Run the accessibility scan on every inventory page and check keyboard use and focus manually. | 0 AA failures per page; text contrast at least 4.5:1, large text and controls at least 3:1. |

## Required automated checks

- [ ] `nf1` (performance) — verify `Core Web Vitals on every page are no worse than the t2 baseline.` stays within `Assumed: LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1, or no worse than baseline for each page.` (measured as: Compare LCP, INP and CLS per page against docs/baseline.md at the 75th percentile.).
- [ ] `nf2` (security) — verify `Traffic encrypted, secrets out of code, and sign-in and role access unchanged.` stays within `0 secrets found, 100% of requests over TLS, and 0 differences in role access against baseline.` (measured as: Scan the repository and pipeline logs for secrets, check HTTPS only, and run the role-by-page access checks.).
- [ ] `nf3` (reliability) — verify `Backups and rollback work as stated.` stays within `Recovery point 24 hours, restore within 4 h, rollback demonstrated once before go-live, availability 99.9% per month.` (measured as: Restore the latest backup to a separate environment, and time one rollback on staging.).
- [ ] `nf4` (observability) — verify `Uptime monitoring alerts a named person.` stays within `Alert received within 5 minutes of the outage; recovery notice sent after the check turns green.` (measured as: Take staging offline on purpose and measure time to alert, then time to recovery notice.).
- [ ] `nf5` (accessibility) — verify `All pages meet WCAG 2.1 AA as stated in the plan.` stays within `0 AA failures per page; text contrast at least 4.5:1, large text and controls at least 3:1.` (measured as: Run the accessibility scan on every inventory page and check keyboard use and focus manually.).
## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

