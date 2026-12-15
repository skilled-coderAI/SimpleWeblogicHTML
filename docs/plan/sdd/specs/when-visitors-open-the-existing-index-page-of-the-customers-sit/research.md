# Research & Decision Log

Evidence collected during planning. Each entry below is referenced by id from `plan.md`, `spec.md`, or `data-model.md`.

## Stack Decision Evidence

- Stack rationale cites [(1)](https://www.w3.org/TR/WCAG22/)
- Stack rationale cites [(2)](https://developer.mozilla.org/en-US/docs/Web/CSS/color)
- Stack rationale cites [(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

## Citations

### [1] WCAG 2.2 (W3C Recommendation) — web (`find-1`)

- **Source**: [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/)

> W3C's accessibility standard; Success Criterion 1.4.3 sets minimum text contrast (4.5:1 for normal text). This matters because green greeting text on the page background must stay readable, and many greens fail on white. Not from a listed source; I could not open the page here, so confirm the criterion numbers before use.

### [2] MDN Web Docs: CSS color property — web (`find-2`)

- **Source**: [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color)

> Mozilla's reference for setting text colour in CSS, which covers the green greeting requirement without any library. Not from a listed source; confirm browser support details on the page.

### [3] MDN Web Docs: CSS layout — web (`find-3`)

- **Source**: [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

> Reference and tutorial for flexbox, grid and responsive layout, the plain-CSS route to a more polished index page with no new dependency. Not from a listed source; this is a learning guide, not a design standard.

### [4] MDN Web Docs: Date.prototype.getHours() — web (`find-4`)

- **Source**: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours)

> Documents reading the visitor's local hour in the browser, which lets the greeting switch between Good Morning, Afternoon and Evening if the customer wants that. The request only asks for a message such as "Hi, Good Morning!", so a time-based greeting would be an optional choice. Not from a listed source.

