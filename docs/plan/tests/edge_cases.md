# Edge Case Test Specifications

Boundary, concurrency, malformed-input, and negative-path scenarios that the happy-path acceptance tests do not cover. Each item is its own test case.

| ID | Area | Severity | Scenario | Expected behavior |
|---|---|---|---|---|
| `ec1` | `Deployment` | High | A change accidentally modifies WEB-INF/weblogic.xml, for example the context root. | The release is blocked unless the server administrator records a reason; the site otherwise stays at the same address. |
| `ec2` | `Rollback` | High | The baseline tag is missing or points to a commit that already has the new page. | The release is held, because Hello world cannot be restored without a valid tag. |
| `ec3` | `Static files` | Medium | A new css or images file is missing from the deployed package, so a request returns 404. | The check finds the broken style or image and blocks release; alt text keeps the images understandable. |
| `ec4` | `Transport` | High | The page is requested over http:// instead of https://. | The request is refused or redirected to https://, and no content is served unencrypted. |
| `ec5` | `Layout` | Medium | The page is viewed at 320 px wide with 200% text size and a very long placeholder name. | Text wraps without overlap or horizontal scrolling. |
| `ec6` | `Content` | High | A real photo of the customer or a real personal address is added to the page. | The placeholder check fails the release, because only generic placeholder content is allowed. |
| `ec7` | `Monitoring` | Low | The monitor fails to reach the site for one interval because of a network blip, then recovers. | The alert and its clearing are both recorded, and the contact is not alerted again after recovery. |
| `ec8` | `Browser` | Low | The page is opened with images blocked and with JavaScript disabled. | All text and the section links still work, because the page needs no script. |

## Required automated checks

- [ ] `ec1` — assert that The release is blocked unless the server administrator records a reason; the site otherwise stays at the same address. when A change accidentally modifies WEB-INF/weblogic.xml, for example the context root..
- [ ] `ec2` — assert that The release is held, because Hello world cannot be restored without a valid tag. when The baseline tag is missing or points to a commit that already has the new page..
- [ ] `ec3` — assert that The check finds the broken style or image and blocks release; alt text keeps the images understandable. when A new css or images file is missing from the deployed package, so a request returns 404..
- [ ] `ec4` — assert that The request is refused or redirected to https://, and no content is served unencrypted. when The page is requested over http:// instead of https://..
- [ ] `ec5` — assert that Text wraps without overlap or horizontal scrolling. when The page is viewed at 320 px wide with 200% text size and a very long placeholder name..
- [ ] `ec6` — assert that The placeholder check fails the release, because only generic placeholder content is allowed. when A real photo of the customer or a real personal address is added to the page..
- [ ] `ec7` — assert that The alert and its clearing are both recorded, and the contact is not alerted again after recovery. when The monitor fails to reach the site for one interval because of a network blip, then recovers..
- [ ] `ec8` — assert that All text and the section links still work, because the page needs no script. when The page is opened with images blocked and with JavaScript disabled..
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

