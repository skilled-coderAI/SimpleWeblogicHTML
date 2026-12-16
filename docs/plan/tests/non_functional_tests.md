# Non-Functional Test Specifications

Performance, security, reliability, observability, and accessibility budgets. Each row is a measurable assertion the build pipeline must enforce.

| ID | Category | Requirement | Measurement | Threshold |
|---|---|---|---|---|
| `nf1` | performance | The page loads quickly on desktop and mobile. | Page load check from a desktop browser and a throttled mobile profile; total transfer size summed from the response. | Assumed: largest paint at most 2.5 s at the 75th percentile, with total page weight under 600 KB, since each image is under 200 KB. |
| `nf2` | security | Public read-only static content served over HTTPS, with administrator access through the customer's existing WebLogic server access only. | Browser certificate check, response header inspection, and a scan of the files for forms, scripts and cookies. | HTTPS with a valid certificate on 100% of requests; zero forms, inputs, scripts or cookies; secure headers present or absent recorded in docs/monitoring.md with who sets each. |
| `nf3` | reliability | The previous version can be restored and the site files are backed up. | Timed rollback rehearsal from the baseline tag through the WebLogic Console; check that the last commit is the backup. | Restore in at most 1 hour (assumed); recovery point is the last committed version; availability is the existing WebLogic server's, with no higher figure set. |
| `nf4` | observability | An outage is detected and the deployment is traceable. | External check of the site address with an alert to the operations contact; review of the server log after deployment. | Assumed: check every 5 minutes, with an alert delivered within 10 minutes of the first failed check; every deployment appears in the server log. |
| `nf5` | accessibility | The main page meets WCAG 2.2 AA. | Contrast checker, keyboard-only walk-through, 200% text size check, and image alt text review by a person. | Normal text contrast at least 4.5:1; every interactive link reachable by keyboard with visible focus; every image has non-empty alt text; touch targets at least 24 by 24 CSS pixels. |

## Required automated checks

- [ ] `nf1` (performance) — verify `The page loads quickly on desktop and mobile.` stays within `Assumed: largest paint at most 2.5 s at the 75th percentile, with total page weight under 600 KB, since each image is under 200 KB.` (measured as: Page load check from a desktop browser and a throttled mobile profile; total transfer size summed from the response.).
- [ ] `nf2` (security) — verify `Public read-only static content served over HTTPS, with administrator access through the customer's existing WebLogic server access only.` stays within `HTTPS with a valid certificate on 100% of requests; zero forms, inputs, scripts or cookies; secure headers present or absent recorded in docs/monitoring.md with who sets each.` (measured as: Browser certificate check, response header inspection, and a scan of the files for forms, scripts and cookies.).
- [ ] `nf3` (reliability) — verify `The previous version can be restored and the site files are backed up.` stays within `Restore in at most 1 hour (assumed); recovery point is the last committed version; availability is the existing WebLogic server's, with no higher figure set.` (measured as: Timed rollback rehearsal from the baseline tag through the WebLogic Console; check that the last commit is the backup.).
- [ ] `nf4` (observability) — verify `An outage is detected and the deployment is traceable.` stays within `Assumed: check every 5 minutes, with an alert delivered within 10 minutes of the first failed check; every deployment appears in the server log.` (measured as: External check of the site address with an alert to the operations contact; review of the server log after deployment.).
- [ ] `nf5` (accessibility) — verify `The main page meets WCAG 2.2 AA.` stays within `Normal text contrast at least 4.5:1; every interactive link reachable by keyboard with visible focus; every image has non-empty alt text; touch targets at least 24 by 24 CSS pixels.` (measured as: Contrast checker, keyboard-only walk-through, 200% text size check, and image alt text review by a person.).
## Sources

1. **[1]** README.md — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
6. **[6]** MDN Web Docs: HTML and CSS — [https://developer.mozilla.org/en-US/docs/Learn_web_development](https://developer.mozilla.org/en-US/docs/Learn_web_development) *(page opened 2026-12-16)*
7. **[7]** W3C Web Content Accessibility Guidelines (WCAG) 2.2 — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
8. **[8]** OWASP Secure Headers Project — [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/) *(page opened 2026-12-16)*
9. **[9]** web.dev Learn Performance — [https://web.dev/learn/performance](https://web.dev/learn/performance) *(page opened 2026-12-16)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

