# Edge Case Test Specifications

Boundary, concurrency, malformed-input, and negative-path scenarios that the happy-path acceptance tests do not cover. Each item is its own test case.

| ID | Area | Severity | Scenario | Expected behavior |
|---|---|---|---|---|
| `ec1` | `Greeting contrast` | High | The site has a dark colour scheme and the green is checked only on the light one. | The greeting is checked in each scheme and the release is blocked if any ratio is below 4.5:1. |
| `ec2` | `Publish access` | High | A user whose single sign-on session expired mid-publish submits the change. | The publish is refused, no version changes and no audit event claims success. |
| `ec3` | `Rollback` | High | Rollback is run when only one version exists and no previous version is kept. | The rollback reports that no previous version exists and the live page is unchanged. |
| `ec4` | `Layout` | Medium | A browser width of 320 px with 200% text size shows the greeting and long link labels. | No text overlaps or is cut off; text wraps onto further lines. |
| `ec5` | `Audit trail` | High | Someone tries to edit or delete an existing audit event for a publish. | The change is refused and the original event is unchanged. |
| `ec6` | `Greeting wording` | Low | The page is opened at 23:30 and at 06:00 local time by visitors in different time zones. | Both see the identical text 'Hi, Good Morning!' with no name or time logic. |
| `ec7` | `Staged release` | Medium | The team wants to go to all visitors without confirming availability. | The release goes ahead only with a recorded reason, which appears in the release record. |
| `ec8` | `Secrets` | High | A search of the page source and built files looks for keys, tokens and visitor details. | No secret and no personal data is found; any hit blocks the release. |

## Required automated checks

- [ ] `ec1` — assert that The greeting is checked in each scheme and the release is blocked if any ratio is below 4.5:1. when The site has a dark colour scheme and the green is checked only on the light one..
- [ ] `ec2` — assert that The publish is refused, no version changes and no audit event claims success. when A user whose single sign-on session expired mid-publish submits the change..
- [ ] `ec3` — assert that The rollback reports that no previous version exists and the live page is unchanged. when Rollback is run when only one version exists and no previous version is kept..
- [ ] `ec4` — assert that No text overlaps or is cut off; text wraps onto further lines. when A browser width of 320 px with 200% text size shows the greeting and long link labels..
- [ ] `ec5` — assert that The change is refused and the original event is unchanged. when Someone tries to edit or delete an existing audit event for a publish..
- [ ] `ec6` — assert that Both see the identical text 'Hi, Good Morning!' with no name or time logic. when The page is opened at 23:30 and at 06:00 local time by visitors in different time zones..
- [ ] `ec7` — assert that The release goes ahead only with a recorded reason, which appears in the release record. when The team wants to go to all visitors without confirming availability..
- [ ] `ec8` — assert that No secret and no personal data is found; any hit blocks the release. when A search of the page source and built files looks for keys, tokens and visitor details..
## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

