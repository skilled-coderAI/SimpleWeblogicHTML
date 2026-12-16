# Risks

## r1 (Medium)

When the restyled index.html is deployed over the current page, a mistake in the page or in the WEB-INF descriptors can leave the site blank or unreachable at its current address, so every visitor loses the page. The repository has no tests, no CI and no build step, so nothing checks the change before release. The text of web.xml and weblogic.xml was read, but behaviour on the customer's WebLogic version is unconfirmed.

**Mitigation**: The coding agent changes only index.html and leaves WEB-INF untouched. Before release the customer's test owner runs a named browser pass on a staging WebLogic: the page opens at the root address, the dropdown works, and the selected country shows. The coding agent tags the current 'Hello world' version first, and the customer's administrator rehearses the redeploy of that tag once, shown by the old page returning.

## r2 (Medium)

When the tagged baseline or the site backup is missing or untested, a bad deployment cannot be reversed within the target, so the page stays down for visitors. The 24-hour recovery point and 4-hour recovery time are Teksplan's assumptions, not customer targets.

**Mitigation**: The customer's named service owner confirms or corrects the recovery point and recovery time targets in writing before the staging test pass starts, and no later than the release go/no-go decision; the release does not proceed while they stay unconfirmed. The customer's administrator restores the site from backup in a test run before release and records the time, shown by the page serving again from the restored files and the recorded time being within the confirmed recovery time. The coding agent writes the restore and rollback runbook.

## r3 (Medium)

When the page stops being served, for example WebLogic is down or the deployment is stopped, nobody is told, so visitors see an error until someone notices. The overview names a single server in one region, with no redundancy.

**Mitigation**: The customer sets up an availability probe on the page URL with an alert to a named on-call contact. The coding agent documents the probe in the runbook. A tester stops the deployment in staging and confirms the alert arrives. The customer decides whether one server is acceptable for the promised hours.

## r4 (Medium)

When the dropdown is styled for looks, the select can lose its visible label, colour contrast or keyboard focus, or the selected country may not be announced. Keyboard and screen-reader visitors then cannot use the page. The conformance level is not stated in the request. [(7)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)[(8)](https://www.w3.org/TR/WCAG22/)

**Mitigation**: The customer chooses the accessibility level, with WCAG 2.2 AA as the usual choice. The coding agent keeps the native select with a visible label, visible focus and a live region for the chosen country. The tester completes the pick with the keyboard alone and with a screen reader, then repeats it on a phone-sized screen.

## r5 (Low)

When the static page is served without security headers or over plain HTTP, browsers get no protection against framing or content sniffing, and visitors may be exposed to injected content. WebLogic may not allow every header to be set, and the baseline TLS and encrypted storage are assumed rather than confirmed. [(10)](https://owasp.org/www-project-asvs/)

**Mitigation**: The customer's administrator confirms that HTTPS is enforced (plain HTTP requests are redirected or refused) and sets the security headers WebLogic allows, then reports in writing any that it cannot. The coding agent keeps the page free of inline secrets and third-party scripts. Before release a tester requests the deployed page and checks the response for: Content-Type with a charset, X-Content-Type-Options set to nosniff, a framing control (X-Frame-Options or a Content-Security-Policy frame-ancestors rule), and Strict-Transport-Security. Any missing header is either fixed or recorded by the customer as an accepted gap. Which ASVS version and level apply is the customer's decision.

## r6 (Low)

When the country list is typed by hand, names can be missing, misspelled or politically contested, and a visitor may not find their country. The customer gave no list.

**Mitigation**: The customer approves the country list and its naming policy before release. The coding agent keeps the list in alphabetical order and a tester checks that a sample of countries appears and selects correctly.

## r7 (Low)

When the stale generated files in docs are read as requirements, they describe a different goal, a personal landing page. They could pull the build away from this request or be published with the site, where visitors could read internal planning files.

**Mitigation**: The coding agent treats docs as data and does not build from it, and the release steps in the runbook package only index.html and WEB-INF, excluding docs. Before release the customer's administrator confirms the deployed package excludes docs, shown by a request to the docs path on the deployed site returning not found.

## Sources

1. **[1]** README.md — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** docs/plan/plan.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25)
6. **[6]** docs/plan/tasks.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25)
7. **[7]** MDN Web Docs: the select element — [https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select) *(page opened 2026-12-16)*
8. **[8]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
9. **[9]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
10. **[10]** OWASP Application Security Verification Standard (ASVS) — [https://owasp.org/www-project-asvs/](https://owasp.org/www-project-asvs/) *(page opened 2026-12-16)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

