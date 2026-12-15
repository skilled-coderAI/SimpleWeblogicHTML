# Edge Case Test Specifications

Boundary, concurrency, malformed-input, and negative-path scenarios that the happy-path acceptance tests do not cover. Each item is its own test case.

| ID | Area | Severity | Scenario | Expected behavior |
|---|---|---|---|---|
| `EC1` | `Colour and theme` | Medium | A visitor whose operating system prefers a dark colour scheme opens the page. | The greeting stays red on the declared background, with contrast of at least 4.5:1, because both colours are set explicitly. |
| `EC2` | `Greeting text` | Medium | The markup or styling changes the case or spacing of the greeting, for example through a capitalising text transform or a doubled space. | The rendered text is still exactly 'good morning' in lowercase with a single space. |
| `EC3` | `Layout` | Medium | A visitor opens the page on a viewport 320 CSS pixels wide. | The whole greeting is visible in red with no horizontal scrolling. |
| `EC4` | `Zoom` | Medium | A visitor zooms the browser to 200%. | The greeting stays fully visible, readable and red, with no clipped letters. |
| `EC5` | `Address variants` | Low | A visitor opens the root address ending in '/' and then the same address ending in '/index.html'. | Both addresses show the same red greeting over HTTPS with status 200. |
| `EC6` | `Recovery` | Medium | The live index.html is deleted from the host by mistake. | Staff follow DEPLOY.md, and the identical red greeting is live again within 1 day. |
| `EC7` | `Forced colours` | Low | A visitor uses an operating-system high-contrast or forced-colours mode. | The greeting stays readable; the system colours replacing red is an accepted user choice, not a defect. |

## Required automated checks

- [ ] `EC1` — assert that The greeting stays red on the declared background, with contrast of at least 4.5:1, because both colours are set explicitly. when A visitor whose operating system prefers a dark colour scheme opens the page..
- [ ] `EC2` — assert that The rendered text is still exactly 'good morning' in lowercase with a single space. when The markup or styling changes the case or spacing of the greeting, for example through a capitalising text transform or a doubled space..
- [ ] `EC3` — assert that The whole greeting is visible in red with no horizontal scrolling. when A visitor opens the page on a viewport 320 CSS pixels wide..
- [ ] `EC4` — assert that The greeting stays fully visible, readable and red, with no clipped letters. when A visitor zooms the browser to 200%..
- [ ] `EC5` — assert that Both addresses show the same red greeting over HTTPS with status 200. when A visitor opens the root address ending in '/' and then the same address ending in '/index.html'..
- [ ] `EC6` — assert that Staff follow DEPLOY.md, and the identical red greeting is live again within 1 day. when The live index.html is deleted from the host by mistake..
- [ ] `EC7` — assert that The greeting stays readable; the system colours replacing red is an accepted user choice, not a defect. when A visitor uses an operating-system high-contrast or forced-colours mode..
## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

