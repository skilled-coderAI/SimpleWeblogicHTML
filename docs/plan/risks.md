# Risks

## risk_1 (Medium)

When the visual refresh changes colours, type sizes, spacing or focus styles, text contrast, keyboard focus visibility or tap-target size can fall below the accessibility bar, so visitors who use assistive technology or have low vision can no longer read or use pages they could use before. The plan states WCAG 2.1 AA, but the listed source is WCAG 2.2, so the edition is not settled. [(1)](https://www.w3.org/TR/WCAG22/)

**Mitigation**: The customer confirms in writing the edition and level (2.1 AA or 2.2 AA) before task t4 starts; if no answer is given by that date, the coding agent proceeds with WCAG 2.2 AA, which also meets 2.1 AA, and the customer may relax it later. The coding agent adds contrast, focus-visibility and target-size checks for every page, and an automated accessibility scan plus a keyboard-only walkthrough must pass before release, shown by a tester tabbing through each page and the scan reporting no failures at the chosen level.

## risk_2 (High)

When the refreshed styles or layout are released, a page, form, link or sign-in flow that worked before may break on some browsers or screen sizes (for example, hidden buttons, overlapping text, changed markup that scripts depend on), so visitors cannot complete tasks on the live site. There is no repository yet, so the number of pages and behaviours is unknown. [(2)](https://web.dev/learn/design)[(3)](https://developer.mozilla.org/en-US/docs/Web/CSS)

**Mitigation**: The coding agent builds the page and function inventory from the exploration and runs it before and after the refresh on the stated list of browsers and screen sizes, with a person checking anything not automated. The customer's reviewer signs off the inventory. Shown by every inventory item passing and every pre-refresh link still resolving.

## risk_3 (High)

When a release to the live site goes wrong, the site stays broken or degraded for real customers until someone restores the old version. Production is chosen and a 99.9% monthly availability target is assumed, which leaves little room for a failed release with no tested rollback.

**Mitigation**: The coding agent writes a repeatable deployment and rollback procedure and demonstrates one rollback in a non-live or pre-go-live environment before launch. The customer names who may approve a release and who runs a rollback. Default rollback time, unless the customer corrects it: the previous version serves again within 30 minutes of the decision to roll back. Shown by a tester deploying the refresh, rolling back, and confirming with a timer that the old version serves again within 30 minutes.

## risk_4 (Medium)

When the site is unreachable at night or at weekends and no one is alerted, visitors are locked out until someone notices. The request needs a named person to receive alerts, but no person or on-call arrangement is given.

**Mitigation**: The customer names the alert recipient and a backup. The coding agent configures uptime checks and alerts to them, shown by a deliberate test outage producing an alert that the named person acknowledges.

## risk_5 (Medium)

When the hosting or content store fails or content is overwritten, site content and any stored data since the last daily backup are lost, and a restore that has never been tried may fail. The 24-hour recovery point and 4-hour recovery time are Teksplan assumptions, not customer targets.

**Mitigation**: The customer confirms or corrects the recovery point and recovery time targets before go-live; until then the defaults of 24 hours recovery point and 4 hours recovery time stand as the figures to test against. The coding agent restores a backup into a separate environment once before go-live, shown by the restored site matching the live site's pages and content and the restore finishing within 4 hours.

## risk_6 (Medium)

When the new fonts, images and styles are heavier than the old ones, pages load slower or shift while loading, so mobile visitors on slow connections leave or struggle. Visitor volumes are unknown until the exploration, so capacity is also unsized. [(4)](https://web.dev/articles/vitals)

**Mitigation**: The coding agent records Core Web Vitals for key pages before the refresh and again after, and sets image and font size limits. The customer decides whether any regression is acceptable. Shown by after-refresh results being no worse than the recorded baseline, or by a signed exception.

## risk_7 (Medium)

When the existing site uses sign-in, roles or an audit trail and the refresh touches templates, scripts or hosting configuration, a restyled login page, redirect or role-based view could stop working or expose pages to the wrong role, and audit entries could stop being written, so staff lose access, see data they should not, or actions go unrecorded. Whether such sign-in exists is not known until the exploration.

**Mitigation**: The coding agent lists any sign-in, role and audit features found in the exploration and tests each role before and after the refresh, including that single sign-on still completes, restricted pages still refuse the wrong role and audit entries are still written with the same fields. The customer's reviewer confirms the list. Shown by a tester signing in as each role and getting the same access as before, and by a sample action producing the same audit entry as before.

## risk_8 (Medium)

When the exploration shows the site collects personal data (for example in enquiry forms, accounts, analytics or cookies), the refreshed forms, banners or third-party fonts and images could change what is collected or sent to outside providers, and a leaked secret or unencrypted traffic or backup could expose that data. GDPR is an assumption, not confirmed by a listed source, and the countries of visitors are not stated.

**Mitigation**: The coding agent records in the site summary any personal data, forms, cookies and third-party calls found, and keeps them unchanged or flags any new third-party call. The release pipeline must block a release when a secret is found in code or the site is served without TLS, and the coding agent checks that stored data and backups are encrypted at rest. The customer confirms which privacy rules apply and whether any consent wording needs review. Shown by a before-and-after list of data fields and external requests that matches, a test secret in code failing the pipeline, and a TLS and encryption check recorded as passed.

## risk_9 (Low)

When the design direction is not agreed before work starts, the team may build a look the customer's reviewer rejects, causing rework and delay, or may drift into content or behaviour changes outside the confirmed scope. The open question about a brand guide or mockup is unanswered.

**Mitigation**: The customer answers the brand-guide question or approves a design direction on a sample page before the full refresh. The coding agent builds the remaining pages only after that approval. Shown by a recorded approval of the sample page and a scope list of pages and unchanged content.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

