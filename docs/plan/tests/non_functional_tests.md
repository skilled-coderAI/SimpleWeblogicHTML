# Non-Functional Test Specifications

Performance, security, reliability, observability, and accessibility budgets. Each row is a measurable assertion the build pipeline must enforce.

| ID | Category | Requirement | Measurement | Threshold |
|---|---|---|---|---|
| `NF1` | performance | The refreshed home page loads as fast as users expect on the web. | Measure largest paint on staging with a lab page-speed tool on a throttled mobile profile. | Assumed: largest paint at most 2.5 s, layout shift at most 0.1, and the stylesheet plus fonts under 300 KB in total. |
| `NF2` | security | The refresh adds no script, no external request and no weakened access; public pages stay public and the descriptors are unchanged. | Diff the descriptors against the baseline tag, inspect the network requests of the page, and confirm HTTPS. | 0 descriptor differences, 0 third-party requests, 0 script elements added, and all pages served over HTTPS. |
| `NF3` | reliability | The release can be reversed by redeploying the earlier version. | Time the baseline redeploy on staging from the start of the Console steps to the old page being served. | Rollback in 1 hour or less (RTO from t8), with the recovery point being the last tagged version. |
| `NF4` | observability | Monitoring shows the site is up and alerts when it stops serving pages. | Stop the staging deployment and time the arrival of the alert to the operators. | Alert arrives within one check interval; Assumed: interval of 1 minute, so within 2 minutes, and it clears within 2 minutes of restart. |
| `NF5` | accessibility | The refreshed pages meet WCAG 2.2 AA on contrast, keyboard use and target size. | Run a contrast checker, a keyboard-only pass and an automated accessibility scan on the page. | Contrast at least 4.5:1 for normal text, a visible focus on 100% of focusable elements, and any interactive target at least 24 by 24 CSS pixels. |

## Required automated checks

- [ ] `NF1` (performance) — verify `The refreshed home page loads as fast as users expect on the web.` stays within `Assumed: largest paint at most 2.5 s, layout shift at most 0.1, and the stylesheet plus fonts under 300 KB in total.` (measured as: Measure largest paint on staging with a lab page-speed tool on a throttled mobile profile.).
- [ ] `NF2` (security) — verify `The refresh adds no script, no external request and no weakened access; public pages stay public and the descriptors are unchanged.` stays within `0 descriptor differences, 0 third-party requests, 0 script elements added, and all pages served over HTTPS.` (measured as: Diff the descriptors against the baseline tag, inspect the network requests of the page, and confirm HTTPS.).
- [ ] `NF3` (reliability) — verify `The release can be reversed by redeploying the earlier version.` stays within `Rollback in 1 hour or less (RTO from t8), with the recovery point being the last tagged version.` (measured as: Time the baseline redeploy on staging from the start of the Console steps to the old page being served.).
- [ ] `NF4` (observability) — verify `Monitoring shows the site is up and alerts when it stops serving pages.` stays within `Alert arrives within one check interval; Assumed: interval of 1 minute, so within 2 minutes, and it clears within 2 minutes of restart.` (measured as: Stop the staging deployment and time the arrival of the alert to the operators.).
- [ ] `NF5` (accessibility) — verify `The refreshed pages meet WCAG 2.2 AA on contrast, keyboard use and target size.` stays within `Contrast at least 4.5:1 for normal text, a visible focus on 100% of focusable elements, and any interactive target at least 24 by 24 CSS pixels.` (measured as: Run a contrast checker, a keyboard-only pass and an automated accessibility scan on the page.).
## Sources

1. **[1]** README.md — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** docs/plan/plan.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25)
6. **[6]** docs/plan/tasks.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25)
7. **[7]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
8. **[8]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-16)*
9. **[9]** web.dev Learn Responsive Design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-16)*
10. **[10]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
11. **[11]** OWASP Secure Headers Project — [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/) *(page opened 2026-12-16)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

