# Risks

## risk-1 (Medium)

When the new page is deployed through the manual WebLogic Console steps and something goes wrong (for example a changed WEB-INF file, a wrong document-root layout, or an untested restore), the site can fail to start or serve an error instead of the page, so every visitor sees a broken site until someone redeploys. The README after step 6 and the WebLogic version are unknown, so the rollback path is unproven. [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)[(3)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)

**Mitigation**: The coding agent leaves WEB-INF/web.xml and WEB-INF/weblogic.xml unchanged and tags the current 'Hello world' commit before any change. The customer rehearses the rollout and rollback in the Console (or a non-live target) and records the steps and elapsed time in the runbook, shown by redeploying the tagged version and opening the address to see 'Hello world' again.

## risk-2 (Medium)

The plan assumes encryption in transit, availability and monitoring come from the customer's existing WebLogic server or network, but none is confirmed. If HTTPS is not terminated there, visitors load the page over plain HTTP, and if no external check exists, an outage goes unnoticed until someone complains. [(5)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

**Mitigation**: The customer confirms in writing who terminates HTTPS, the availability target, and the recovery point and recovery time targets (the 1-hour RTO is only an assumption). The customer sets up an external HTTP check of the site address that alerts a named contact, shown by opening the address over https and by taking the page down briefly to see the alert fire.

## risk-3 (Low)

Security headers (for example Content-Security-Policy and X-Content-Type-Options) may not be set by WebLogic or any front proxy. A public page loading style, fonts or images from outside sources could then be altered or blocked, and the page is open to clickjacking, so visitors could see a changed or broken page. [(8)](https://owasp.org/www-project-secure-headers/)

**Mitigation**: The customer confirms which layer sets security headers. The coding agent serves all fonts, styles and images from the site's own new files with no third-party scripts, and a person checks the response headers and that the page loads with no external requests.

## risk-4 (Low)

The site files are backed up only by the repository. If the repository is lost, or the WebLogic server's deployed copy is the only copy of what is live, the customer cannot restore the page within the stated recovery point. Repository access is also the only audit trail of who changed the site. [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)

**Mitigation**: The customer confirms the repository host has its own backup or a second copy, and that only named administrators can push or deploy. The customer records the recovery point (last committed version) in the runbook, and a person verifies it by cloning the repository fresh and deploying from that clone.

## risk-5 (Low)

The 'stylish' requirement is subjective and the repository has no tests. A page with poor contrast, oversized images or a broken mobile layout could be accepted, so visitors on phones or with accessibility needs see a slow or unreadable page and the customer is unhappy with the result. [(7)](https://www.w3.org/TR/WCAG22/)[(9)](https://web.dev/learn/performance)

**Mitigation**: The coding agent builds a responsive page with sized images and checks text contrast and keyboard use against WCAG 2.2 as good practice. The customer's reviewer signs off after viewing it in a current desktop browser and a mobile browser and comparing it against the success criteria.

## risk-6 (Low)

If the customer later replaces the placeholder text and images with real personal content, the page would carry personal data and may need a privacy review and a changed scope. The request currently rules this out, so no regime is assumed here.

**Mitigation**: The customer decides before adding real personal details or contact information whether a privacy review is needed, and the runbook notes that this request covers placeholder content only.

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

