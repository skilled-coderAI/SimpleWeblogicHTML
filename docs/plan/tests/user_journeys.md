# End-to-End User Journey Specifications

Persona-driven journeys that string multiple endpoints, screens, and business rules into a single executable scenario. Each journey is implemented as one end-to-end test.

## `uj1` — Reviewer

- **Workflow ref**: `w_confirm_summary`
- **Success signal**: The report shows the summary as confirmed or lists the noted differences, and e_audit_event holds who and when.

**Steps**

1. Open the page and check report
2. Compare the list of pages, behaviours and links with the known site
3. Mark it as matching or note a difference
4. Reopen the report

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The report shows the summary as confirmed or lists the noted differences, and e_audit_event holds who and when.

## `uj2` — Reviewer and release owner

- **Workflow ref**: `w_approve_look`
- **Success signal**: The release shows Approved with who and when, and the decision is in e_audit_event.

**Steps**

1. Reviewer opens the design preview and picks a page
2. Reviewer sees before and after at compact and expanded widths
3. Reviewer chooses Approve and confirms in the dialog
4. Release owner opens the release

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The release shows Approved with who and when, and the decision is in e_audit_event.

## `uj3` — Release owner

- **Workflow ref**: `w_release_checks`
- **Success signal**: The release shows Ready for go-live after all blocking checks pass.

**Steps**

1. Start regression and accessibility checks on the stated browsers and sizes
2. Read results per page in the report
3. Fix a failing contrast check and rerun
4. Confirm the remaining warnings

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The release shows Ready for go-live after all blocking checks pass.

## `uj4` — Release owner

- **Workflow ref**: `w_go_live`
- **Success signal**: The live page shows the refreshed look with the same content and links, and the rollback is in e_release and e_audit_event.

**Steps**

1. Demonstrate a rollback on staging
2. Request go-live
3. Open an existing page on the live site as a visitor

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The live page shows the refreshed look with the same content and links, and the rollback is in e_release and e_audit_event.

## `uj5` — Visitor

- **Workflow ref**: `w_visitor_use`
- **Success signal**: Destinations and function results match the baseline in the new look, and the existing sign-in or access-denied behaviour applies.

**Steps**

1. Open a page and use the navigation
2. Use an existing function
3. Open a sign-in page without being signed in

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: Destinations and function results match the baseline in the new look, and the existing sign-in or access-denied behaviour applies.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

