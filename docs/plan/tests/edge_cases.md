# Edge Case Test Specifications

Boundary, concurrency, malformed-input, and negative-path scenarios that the happy-path acceptance tests do not cover. Each item is its own test case.

| ID | Area | Severity | Scenario | Expected behavior |
|---|---|---|---|---|
| `e1` | `Dropdown content` | Medium | The list is checked for duplicates, blank names and order. | Every country name is unique, non-empty and in alphabetical order, and 'Select a country' is not among the names. |
| `e2` | `Rapid input` | Medium | The visitor switches among 5 countries within 1 second by keyboard. | The page shows only the last country chosen and no earlier one. |
| `e3` | `Names with special characters` | Medium | The visitor selects 'Côte d'Ivoire' and a name containing an apostrophe or accent. | The name displays correctly with no broken markup and no double encoding. |
| `e4` | `Long names on small screens` | Medium | The visitor selects the longest country name at 320 px width and at 200% browser zoom. | The name wraps or fits, the dropdown stays centred and nothing is cut off. |
| `e5` | `Browser back and forward cache` | High | The visitor selects a country, opens another page, then presses Back. | The page does not show a stale country that the dropdown no longer holds; both show the prompt or both show the same country. |
| `e6` | `Descriptors` | High | A release is deployed where WEB-INF/web.xml was edited by accident. | The comparison with the baseline tag fails and the release is stopped. |
| `e7` | `JavaScript disabled` | Low | The page is opened with scripts off. | The page still renders styled, with the dropdown visible; no error text or broken layout appears. |
| `e8` | `Rollback during monitoring` | Medium | The baseline is redeployed while the monitoring probe runs. | The probe sees no failure longer than one check interval and no false outage alert is left open. |

## Required automated checks

- [ ] `e1` — assert that Every country name is unique, non-empty and in alphabetical order, and 'Select a country' is not among the names. when The list is checked for duplicates, blank names and order..
- [ ] `e2` — assert that The page shows only the last country chosen and no earlier one. when The visitor switches among 5 countries within 1 second by keyboard..
- [ ] `e3` — assert that The name displays correctly with no broken markup and no double encoding. when The visitor selects 'Côte d'Ivoire' and a name containing an apostrophe or accent..
- [ ] `e4` — assert that The name wraps or fits, the dropdown stays centred and nothing is cut off. when The visitor selects the longest country name at 320 px width and at 200% browser zoom..
- [ ] `e5` — assert that The page does not show a stale country that the dropdown no longer holds; both show the prompt or both show the same country. when The visitor selects a country, opens another page, then presses Back..
- [ ] `e6` — assert that The comparison with the baseline tag fails and the release is stopped. when A release is deployed where WEB-INF/web.xml was edited by accident..
- [ ] `e7` — assert that The page still renders styled, with the dropdown visible; no error text or broken layout appears. when The page is opened with scripts off..
- [ ] `e8` — assert that The probe sees no failure longer than one check interval and no false outage alert is left open. when The baseline is redeployed while the monitoring probe runs..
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

