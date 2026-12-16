# Non-Functional Test Specifications

Performance, security, reliability, observability, and accessibility budgets. Each row is a measurable assertion the build pipeline must enforce.

| ID | Category | Requirement | Measurement | Threshold |
|---|---|---|---|---|
| `n1` | performance | The page loads and the selection is shown quickly. | Browser lab test on the deployed page, 75th percentile of 20 loads on a mobile profile. | Assumed: largest paint at most 2.5 s, interaction response at most 200 ms, layout shift at most 0.1. |
| `n2` | security | Traffic is encrypted and the page sends the headers listed in hardening.md; http is refused or redirected. | Request the page over https and http and compare response headers and status with hardening.md. | Assumed: 100% of listed headers present on https; http answers a redirect or refusal on 100% of 10 requests; no external script or secret in index.html. |
| `n3` | reliability | Site files are backed up and the page can be restored from the runbook. | Check the backup log, then a second person restores on a test server using only runbook.md. | Request-supported: recovery point 24 hours (assumed by Teksplan); Assumed: restore completes within 4 hours of the start. |
| `n4` | observability | Monitoring shows whether the page is served and alerts when it stops. | Stop the deployment on a test server and time the alert to the named recipient; check page log entries appear in the logging tool. | Assumed: check interval 1 minute; alert delivered within 5 minutes of the page failing 3 consecutive checks. |
| `n5` | accessibility | The page meets WCAG 2.2 AA on its main flow. | Automated scan plus a manual keyboard and screen reader pass on desktop and 390x844. | 0 scan errors; text contrast at least 4.5:1; touch target at least 24 by 24 CSS pixels. |

## Required automated checks

- [ ] `n1` (performance) — verify `The page loads and the selection is shown quickly.` stays within `Assumed: largest paint at most 2.5 s, interaction response at most 200 ms, layout shift at most 0.1.` (measured as: Browser lab test on the deployed page, 75th percentile of 20 loads on a mobile profile.).
- [ ] `n2` (security) — verify `Traffic is encrypted and the page sends the headers listed in hardening.md; http is refused or redirected.` stays within `Assumed: 100% of listed headers present on https; http answers a redirect or refusal on 100% of 10 requests; no external script or secret in index.html.` (measured as: Request the page over https and http and compare response headers and status with hardening.md.).
- [ ] `n3` (reliability) — verify `Site files are backed up and the page can be restored from the runbook.` stays within `Request-supported: recovery point 24 hours (assumed by Teksplan); Assumed: restore completes within 4 hours of the start.` (measured as: Check the backup log, then a second person restores on a test server using only runbook.md.).
- [ ] `n4` (observability) — verify `Monitoring shows whether the page is served and alerts when it stops.` stays within `Assumed: check interval 1 minute; alert delivered within 5 minutes of the page failing 3 consecutive checks.` (measured as: Stop the deployment on a test server and time the alert to the named recipient; check page log entries appear in the logging tool.).
- [ ] `n5` (accessibility) — verify `The page meets WCAG 2.2 AA on its main flow.` stays within `0 scan errors; text contrast at least 4.5:1; touch target at least 24 by 24 CSS pixels.` (measured as: Automated scan plus a manual keyboard and screen reader pass on desktop and 390x844.).
## Sources

1. **[1]** README.md — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** docs/plan/plan.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25)
6. **[6]** docs/plan/tasks.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25)
7. **[7]** MDN Web Docs: the select element — [https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select) *(page opened 2026-12-16)*
8. **[8]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
9. **[9]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
10. **[10]** OWASP Application Security Verification Standard (ASVS) — [https://owasp.org/www-project-asvs/](https://owasp.org/www-project-asvs/) *(page opened 2026-12-16)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

