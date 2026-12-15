# Non-Functional Test Specifications

Performance, security, reliability, observability, and accessibility budgets. Each row is a measurable assertion the build pipeline must enforce.

| ID | Category | Requirement | Measurement | Threshold |
|---|---|---|---|---|
| `NF1` | performance | The greeting appears quickly on a fresh visit. | Run 20 fresh loads of the https index address in a browser with mobile network throttling and record largest contentful paint. | Assumed: largest contentful paint is at most 2.5 s at the 75th percentile, and index.html is at most 2 KB. |
| `NF2` | security | The page is served only over HTTPS, and only authorised staff can change it. | Request the http:// address, check the certificate, and review the host access list against the customer's named staff. | 0 plain-HTTP responses that serve the page without a redirect to https, 0 certificate warnings, and 0 accounts with write access outside the authorised list. |
| `NF3` | reliability | The page can be restored from its saved source after loss. | Delete the live file in a drill and time how long republishing via DEPLOY.md takes until the greeting is visible. | The page shows the identical red greeting again within 24 hours, the plan's 1-day recovery time, with nothing lost from the saved source. |
| `NF4` | observability | Each publish is checked by hand until monitoring is added before staging. | After each publish, open the index address 5 times and record the status code and the browser console. | Assumed: 5 of 5 loads return status 200 with 0 console errors. |
| `NF5` | accessibility | The page meets WCAG 2.2 AA. | Run an automated accessibility checker on the published page and check text contrast, resizing to 200% and the language declaration by hand. | 0 automated WCAG 2.2 AA violations, text contrast of at least 4.5:1, and the greeting fully readable at 200% zoom. |

## Required automated checks

- [ ] `NF1` (performance) — verify `The greeting appears quickly on a fresh visit.` stays within `Assumed: largest contentful paint is at most 2.5 s at the 75th percentile, and index.html is at most 2 KB.` (measured as: Run 20 fresh loads of the https index address in a browser with mobile network throttling and record largest contentful paint.).
- [ ] `NF2` (security) — verify `The page is served only over HTTPS, and only authorised staff can change it.` stays within `0 plain-HTTP responses that serve the page without a redirect to https, 0 certificate warnings, and 0 accounts with write access outside the authorised list.` (measured as: Request the http:// address, check the certificate, and review the host access list against the customer's named staff.).
- [ ] `NF3` (reliability) — verify `The page can be restored from its saved source after loss.` stays within `The page shows the identical red greeting again within 24 hours, the plan's 1-day recovery time, with nothing lost from the saved source.` (measured as: Delete the live file in a drill and time how long republishing via DEPLOY.md takes until the greeting is visible.).
- [ ] `NF4` (observability) — verify `Each publish is checked by hand until monitoring is added before staging.` stays within `Assumed: 5 of 5 loads return status 200 with 0 console errors.` (measured as: After each publish, open the index address 5 times and record the status code and the browser console.).
- [ ] `NF5` (accessibility) — verify `The page meets WCAG 2.2 AA.` stays within `0 automated WCAG 2.2 AA violations, text contrast of at least 4.5:1, and the greeting fully readable at 200% zoom.` (measured as: Run an automated accessibility checker on the published page and check text contrast, resizing to 200% and the language declaration by hand.).
## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

