# End-to-End User Journey Specifications

Persona-driven journeys that string multiple endpoints, screens, and business rules into a single executable scenario. Each journey is implemented as one end-to-end test.

## `uj1` — Visitor on a phone

- **Workflow ref**: `w_visit`
- **Success signal**: The greeting is green and readable, the link opens the same destination as before, and no text overlaps or is cut off.

**Steps**

1. Open the index page address over HTTPS
2. Read the green greeting at the top
3. Select an existing link
4. Rotate the phone and read the page again

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The greeting is green and readable, the link opens the same destination as before, and no text overlaps or is cut off.

## `uj2` — Authorised staff member

- **Workflow ref**: `w_publish`
- **Success signal**: All visitors see the new page, the version shows as current, and audit events exist for the publish.

**Steps**

1. Sign in with single sign-on and start a publish
2. Review runs the contrast, layout and nothing-lost checks
3. Operations confirm the rollback test and runbook exist
4. Release to a small share of visitors
5. Confirm availability and release to all visitors

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: All visitors see the new page, the version shows as current, and audit events exist for the publish.

## `uj3` — Operations engineer

- **Workflow ref**: `w_rollback`
- **Success signal**: The previous page loads, the availability check passes and an audit event records who returned it and when.

**Steps**

1. Receive the alert that the page is not loading
2. Follow the runbook to return to the previous version
3. Open the page and check the availability result

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The previous page loads, the availability check passes and an audit event records who returned it and when.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

