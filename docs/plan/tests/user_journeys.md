# End-to-End User Journey Specifications

Persona-driven journeys that string multiple endpoints, screens, and business rules into a single executable scenario. Each journey is implemented as one end-to-end test.

## `uj1` — Anonymous visitor on a phone or desktop

- **Workflow ref**: `wf_visit`
- **Success signal**: The new placeholder landing page shows with no interaction offered and no warning.

**Steps**

1. Open the site address over https://
2. See the hero heading and short introduction
3. Choose the About, Highlights and Contact links in the top bar and see each section with a visible focus ring
4. Look for a sign-in or form and find none

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The new placeholder landing page shows with no interaction offered and no warning.

## `uj2` — Administrator with WebLogic server access, and a reviewer

- **Workflow ref**: `wf_deploy`
- **Success signal**: The new page shows at the same address over HTTPS and the reviewer confirms it against the success criteria.

**Steps**

1. Confirm the baseline tag exists and WEB-INF is unchanged
2. Install the site in the WebLogic Console following the README steps
3. See the deployment active and logged
4. The reviewer checks the page on a desktop and a mobile browser

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The new page shows at the same address over HTTPS and the reviewer confirms it against the success criteria.

## `uj3` — Administrator and a reviewer

- **Workflow ref**: `wf_rollback`
- **Success signal**: 'Hello world' shows at the same address within the target time and the rehearsal is recorded in docs/runbook.md.

**Steps**

1. Take the baseline-hello-world tagged files
2. Redeploy them through the Console following the README steps
3. Open the site address

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: 'Hello world' shows at the same address within the target time and the rehearsal is recorded in docs/runbook.md.

## `uj4` — Operations contact

- **Workflow ref**: `wf_outage`
- **Success signal**: The external check passes again, the alert clears and the page opens at the site address.

**Steps**

1. Receive the alert with the site address and failure time
2. Follow docs/runbook.md to check the server and the deployment status
3. Restart the deployment, or run the rollback if the new files are the cause

**Required automated check**

- [ ] End-to-end test runs the steps above and asserts: The external check passes again, the alert clears and the page opens at the site address.

## Sources

1. **[1]** README.md — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
6. **[6]** MDN Web Docs: HTML and CSS — [https://developer.mozilla.org/en-US/docs/Learn_web_development](https://developer.mozilla.org/en-US/docs/Learn_web_development) *(page opened 2026-12-16)*
7. **[7]** W3C Web Content Accessibility Guidelines (WCAG) 2.2 — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
8. **[8]** OWASP Secure Headers Project — [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/) *(page opened 2026-12-16)*
9. **[9]** web.dev Learn Performance — [https://web.dev/learn/performance](https://web.dev/learn/performance) *(page opened 2026-12-16)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

