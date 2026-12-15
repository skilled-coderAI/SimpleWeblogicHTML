# Research & Decision Log

Evidence collected during planning. Each entry below is referenced by id from `plan.md`, `spec.md`, or `data-model.md`.

## Stack Decision Evidence

- Stack rationale cites [(1)](https://www.w3.org/TR/WCAG22/)
- Stack rationale cites [(2)](https://www.w3.org/TR/css-color-4/)
- Stack rationale cites [(3)](https://html.spec.whatwg.org/)
- Stack rationale cites [(4)](https://validator.w3.org/nu/)
- Stack rationale cites [(5)](https://letsencrypt.org/)

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

## Citations

### [1] WCAG 2.2 (W3C Recommendation) — web (`find-1`)

- **Source**: [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/)

> Not from a listed source: the W3C standard's Success Criterion 1.4.3 sets a minimum contrast of 4.5:1 for normal-size text and 3:1 for large text. This matters because the page's only content is red text. Our own inference, to confirm with a contrast checker, is that pure red on a white background falls below 4.5:1, so the shade of red or the text size may need to change.

### [2] CSS Color Module Level 4 (W3C) — web (`find-2`)

- **Source**: [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/)

> Not from a listed source: this W3C specification defines how text colour is set, including the named colour 'red' and numeric colour values. It is the authority for requirement 3, showing 'good morning' in red. Confirm the current edition status on the page.

### [3] HTML Living Standard (WHATWG) — web (`find-3`)

- **Source**: [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/)

> Not from a listed source: this is the current HTML standard and defines the document structure for a minimal index page, including document language and character encoding. It supports requirements 1 and 2, and no framework or library is needed for a single static page.

### [4] Nu Html Checker (W3C) — web (`find-4`)

- **Source**: [https://validator.w3.org/nu/](https://validator.w3.org/nu/)

> Not from a listed source: this is W3C's free online checker for HTML conformance. It gives a reviewer an independent way to confirm that the index page is valid before release, which suits the thinnest proof-of-idea page.

### [5] Let's Encrypt — web (`find-5`)

- **Source**: [https://letsencrypt.org/](https://letsencrypt.org/)

> Not from a listed source: Let's Encrypt is a non-profit certificate authority that issues free TLS certificates, which covers the baseline requirement for encryption in transit (HTTPS) even for a static page. It is only needed if the chosen host does not already provide HTTPS; confirm the certificate validity period and renewal method on the site.

