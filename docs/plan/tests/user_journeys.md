# End-to-End User Journey Specifications

Persona-driven journeys that string multiple endpoints, screens, and business rules into a single executable scenario. Each journey is implemented as one end-to-end test.

## `UJ1` — A member of the public who opens the customer's site in a phone browser

- **Workflow ref**: `wf_view_greeting`
- **Success signal**: The visitor sees 'good morning' in red on a page with a valid certificate and no other content.

**Steps**

1. The visitor types the site's index address and the browser opens it over HTTPS.
2. The host returns the index page with status 200 and no console errors.
3. The page shows exactly 'good morning' and nothing else.
4. The visitor sees the greeting in a red with at least 4.5:1 contrast on the background.

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The visitor sees 'good morning' in red on a page with a valid certificate and no other content.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

