# Edge Case Test Specifications

Boundary, concurrency, malformed-input, and negative-path scenarios that the happy-path acceptance tests do not cover. Each item is its own test case.

| ID | Area | Severity | Scenario | Expected behavior |
|---|---|---|---|---|
| `ec1` | `Review access` | High | A user who is neither reviewer nor release owner opens the preview and report screens. | Access-denied is shown with no page data, per r_review_access. |
| `ec2` | `Audit records` | High | A user tries to edit or delete an existing e_audit_event record. | The change is refused and the original record stays unchanged. |
| `ec3` | `Approval` | High | The release owner tries to record the reviewer's approval or override a content block. | The action is refused and logged; only the reviewer can lift it. |
| `ec4` | `Pages` | Medium | A page missing from the inventory, such as an orphan 404 template, is refreshed. | The regression suite flags a page without an inventory row and the release is blocked until it is added. |
| `ec5` | `Layout` | Medium | The page is viewed at 320 px width with browser text zoom at 200%. | No content is cut off, no horizontal scrolling for text, and all links stay usable. |
| `ec6` | `Performance` | Medium | A new hero image makes the home page LCP worse than baseline (baseline 2.1 s, new 3.0 s). | A warning shows and the release owner must confirm; the release is not blocked. |
| `ec7` | `Images` | Medium | A replaced image has no alt text, or an old image URL is referenced externally and now returns 404. | The accessibility scan and links test fail and the release is blocked. |
| `ec8` | `Release` | Medium | The same release is deployed twice to staging from the procedure. | Both results are identical and only one release record per release id exists. |

## Required automated checks

- [ ] `ec1` — assert that Access-denied is shown with no page data, per r_review_access. when A user who is neither reviewer nor release owner opens the preview and report screens..
- [ ] `ec2` — assert that The change is refused and the original record stays unchanged. when A user tries to edit or delete an existing e_audit_event record..
- [ ] `ec3` — assert that The action is refused and logged; only the reviewer can lift it. when The release owner tries to record the reviewer's approval or override a content block..
- [ ] `ec4` — assert that The regression suite flags a page without an inventory row and the release is blocked until it is added. when A page missing from the inventory, such as an orphan 404 template, is refreshed..
- [ ] `ec5` — assert that No content is cut off, no horizontal scrolling for text, and all links stay usable. when The page is viewed at 320 px width with browser text zoom at 200%..
- [ ] `ec6` — assert that A warning shows and the release owner must confirm; the release is not blocked. when A new hero image makes the home page LCP worse than baseline (baseline 2.1 s, new 3.0 s)..
- [ ] `ec7` — assert that The accessibility scan and links test fail and the release is blocked. when A replaced image has no alt text, or an old image URL is referenced externally and now returns 404..
- [ ] `ec8` — assert that Both results are identical and only one release record per release id exists. when The same release is deployed twice to staging from the procedure..
## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

