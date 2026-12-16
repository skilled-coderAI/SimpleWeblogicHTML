# Edge Case Test Specifications

Boundary, concurrency, malformed-input, and negative-path scenarios that the happy-path acceptance tests do not cover. Each item is its own test case.

| ID | Area | Severity | Scenario | Expected behavior |
|---|---|---|---|---|
| `EC1` | `Fonts` | Medium | A self-hosted font file returns 404 on staging. | The text still shows in a fallback font and stays readable, and the missing file is caught in the staging check. |
| `EC2` | `Cache` | High | A visitor loaded the old page and the new stylesheet is deployed under the same file name. | After a reload the visitor sees the new stylesheet, not the old one. |
| `EC3` | `Rollback` | High | The baseline is redeployed while the new css/style.css is still cached in the browser. | The old page is shown without broken styling after a reload. |
| `EC4` | `Descriptors` | High | A change to WEB-INF/web.xml or WEB-INF/weblogic.xml slips into the release. | The diff against the baseline tag shows it and the release is a no-go. |
| `EC5` | `Layout` | Medium | The viewport is 320 px wide, or text is zoomed to 200%. | No content is cut off and there is no horizontal scrolling. |
| `EC6` | `Accessibility` | Low | A visitor uses forced-colours mode or the browser's minimum font size. | Text stays readable and focus outlines stay visible. |
| `EC7` | `Transport` | Medium | The page is opened over plain HTTP on staging. | Assumed: it behaves as the current WebLogic setup does today, with no change from the baseline. |
| `EC8` | `Monitoring` | Low | The deployment is stopped for less than one check interval, then restarted. | No false alert remains open, and the check shows up again after recovery. |

## Required automated checks

- [ ] `EC1` — assert that The text still shows in a fallback font and stays readable, and the missing file is caught in the staging check. when A self-hosted font file returns 404 on staging..
- [ ] `EC2` — assert that After a reload the visitor sees the new stylesheet, not the old one. when A visitor loaded the old page and the new stylesheet is deployed under the same file name..
- [ ] `EC3` — assert that The old page is shown without broken styling after a reload. when The baseline is redeployed while the new css/style.css is still cached in the browser..
- [ ] `EC4` — assert that The diff against the baseline tag shows it and the release is a no-go. when A change to WEB-INF/web.xml or WEB-INF/weblogic.xml slips into the release..
- [ ] `EC5` — assert that No content is cut off and there is no horizontal scrolling. when The viewport is 320 px wide, or text is zoomed to 200%..
- [ ] `EC6` — assert that Text stays readable and focus outlines stay visible. when A visitor uses forced-colours mode or the browser's minimum font size..
- [ ] `EC7` — assert that Assumed: it behaves as the current WebLogic setup does today, with no change from the baseline. when The page is opened over plain HTTP on staging..
- [ ] `EC8` — assert that No false alert remains open, and the check shows up again after recovery. when The deployment is stopped for less than one check interval, then restarted..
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

