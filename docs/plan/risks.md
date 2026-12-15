# Risks

## risk-1 (Medium)

When the page goes live with no reachability monitoring (left out at mvp), an outage at the single host or region, or an expired HTTPS certificate, can show visitors an error or a browser security warning instead of the greeting. Nobody is alerted, so the customer may only learn of it from a visitor. This is rated medium, not high, because the customer stated no uptime need for this greeting page. [(5)](https://letsencrypt.org/)

**Mitigation**: The coding agent uses the host's own managed HTTPS with automatic certificate renewal. If it falls back to Let's Encrypt, it records how renewal happens and when the certificate expires. The customer names a person who opens the page over HTTPS weekly until staging adds monitoring and alerts. Shown by the page loading with a valid certificate and the expiry date on record.

## risk-2 (Medium)

When someone obtains a staff login to the host account, they can replace or deface the public page on the customer's address. At mvp there is no role-based access and no audit trail, so the customer cannot tell who changed the page or when. Visitors would see content the customer never approved.

**Mitigation**: The customer limits host account access to named staff, turns on the host's multi-factor sign-in for each of them, and removes access when someone leaves. The coding agent lists the restricted access and the audit trail as staging prerequisites. Shown by the customer's list of host users, with multi-factor sign-in enabled for each.

## risk-3 (Medium)

When the darker red chosen to meet contrast is not the red the customer pictured, or pure red is kept and fails contrast, R3 is disputed at review. Alternatively, visitors with low vision struggle to read the only content on the page. [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://www.w3.org/TR/css-color-4/)

**Mitigation**: The customer approves the exact shade of red before release. The coding agent checks that the approved shade reaches at least 4.5:1 against the page background. Shown by the contrast ratio and the customer's sign-off recorded with the release.

## risk-4 (Low)

When a later edit changes the text, its case or its colour, nothing automated catches it at mvp. Visitors could then see something other than "good morning" in red, and R2 or R3 would silently stop being met. [(4)](https://validator.w3.org/nu/)

**Mitigation**: Before each release, the coding agent writes down a manual check: open the index address, confirm the exact lowercase text "good morning" in the approved red, and pass the W3C Nu Html Checker. The coding agent lists the automated check as a staging prerequisite. Shown by the release record noting both results.

## risk-5 (Low)

When the host account is lost or the page is overwritten, recovery depends on a saved copy of the page source. If that copy exists only on the host, the page cannot be recreated. The architecture also sets the RPO and RTO itself, although these targets belong to the customer.

**Mitigation**: The customer confirms or replaces the stated recovery point and recovery time targets. The customer keeps the page source in a store outside the host account. Shown by the coding agent republishing the page from that copy to a fresh location once before release.

## risk-6 (Low)

When the host and its region stay unconfirmed, publishing is delayed. A host chosen later may also not offer managed HTTPS, which would add certificate work. This affects the customer's launch date only; moving plain static files to another host is cheap.

**Mitigation**: The customer confirms the host and region before the page is published. The coding agent checks that the chosen host serves HTTPS on the customer's address. Shown by the confirmed host and region recorded in the plan.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

