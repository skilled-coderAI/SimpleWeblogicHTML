# Non-Functional Test Specifications

Performance, security, reliability, observability, and accessibility budgets. Each row is a measurable assertion the build pipeline must enforce.

| ID | Category | Requirement | Measurement | Threshold |
|---|---|---|---|---|
| `nf1` | performance | The restyled index page loads as fast as users expect on desktop and phone. | Web-vitals measurement of the live page, at the 75th percentile. | Assumed: largest paint 2.5 s or less, interaction 200 ms or less, layout shift 0.1 or less, at the 75th percentile. |
| `nf2` | security | Only authorised people publish; the page is served over TLS with no secrets or personal data. | Publish attempts by authorised and unauthorised users, an HTTP request, and a source search. | 0 unauthorised publishes succeed, 100% of HTTP requests are redirected or refused, 0 secrets found in the source. |
| `nf3` | reliability | The previous page returns after a bad release and backups restore. | Timed rollback rehearsal and a restore test in staging. | Rollback in under 4 h, backup age under 24 h at restore, availability 99.9% per month (assumed in the request). |
| `nf4` | observability | An outage is detected and alerted, and publishes and rollbacks are logged. | Forced failure in staging and a check of the audit events. | Assumed: alert reaches the team within 5 minutes of the page failing to load; 1 audit event per publish and per rollback. |
| `nf5` | accessibility | The restyled page meets WCAG 2.2 AA on contrast, text resize and layout. | Contrast checker, 200% text size test and an automated accessibility scan. | Contrast 4.5:1 or higher for the greeting and body text, no overlap at 200% text size, 0 serious scan violations. |

## Required automated checks

- [ ] `nf1` (performance) — verify `The restyled index page loads as fast as users expect on desktop and phone.` stays within `Assumed: largest paint 2.5 s or less, interaction 200 ms or less, layout shift 0.1 or less, at the 75th percentile.` (measured as: Web-vitals measurement of the live page, at the 75th percentile.).
- [ ] `nf2` (security) — verify `Only authorised people publish; the page is served over TLS with no secrets or personal data.` stays within `0 unauthorised publishes succeed, 100% of HTTP requests are redirected or refused, 0 secrets found in the source.` (measured as: Publish attempts by authorised and unauthorised users, an HTTP request, and a source search.).
- [ ] `nf3` (reliability) — verify `The previous page returns after a bad release and backups restore.` stays within `Rollback in under 4 h, backup age under 24 h at restore, availability 99.9% per month (assumed in the request).` (measured as: Timed rollback rehearsal and a restore test in staging.).
- [ ] `nf4` (observability) — verify `An outage is detected and alerted, and publishes and rollbacks are logged.` stays within `Assumed: alert reaches the team within 5 minutes of the page failing to load; 1 audit event per publish and per rollback.` (measured as: Forced failure in staging and a check of the audit events.).
- [ ] `nf5` (accessibility) — verify `The restyled page meets WCAG 2.2 AA on contrast, text resize and layout.` stays within `Contrast 4.5:1 or higher for the greeting and body text, no overlap at 200% text size, 0 serious scan violations.` (measured as: Contrast checker, 200% text size test and an automated accessibility scan.).
## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

