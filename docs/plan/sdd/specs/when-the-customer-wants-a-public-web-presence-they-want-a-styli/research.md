# Research & Decision Log

Evidence collected during planning. Each entry below is referenced by id from `plan.md`, `spec.md`, or `data-model.md`.

## Stack Decision Evidence

- Stack rationale cites [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)
- Stack rationale cites [(2)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)
- Stack rationale cites [(3)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)
- Stack rationale cites [(4)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)
- Stack rationale cites [(7)](https://www.w3.org/TR/WCAG22/)
- Stack rationale cites [(8)](https://owasp.org/www-project-secure-headers/)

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

## Citations

### [1] README.md — repo (`repo-1`)

- **Source**: [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)

> 1: # SimpleWeblogicHTML 2: Simple demo website example for deployment into Weblogic document Root 3:  4: >Oracle Weblogic is a common web application server for deploying Java based web applications. In many architectures a standard HTTP server (Apache, IIS) is used to serve static content “in front” of a Weblogic server. There are times when  5:  6: Checkout the Blog for more details: 7: http://b…

### [2] index.html — repo (`repo-2`)

- **Source**: [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)

> 1: <html> 2: <header><title>Portal Title</title></header> 3: <body> 4: Hello world 5: </body> 6: </html>

### [3] WEB-INF/web.xml — repo (`repo-3`)

- **Source**: [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)

> 1: <?xml version="1.0" encoding="UTF-8"?> 2: <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com 3:  <display-name>Portal</display-name> 4:  <welcome-file-list> 5:   <welcome-file>index.html</welcome-file> 6:  <…

### [4] WEB-INF/weblogic.xml — repo (`repo-4`)

- **Source**: [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)

> 1: <?xml version="1.0" encoding="UTF-8"?> 2: <weblogic-web-app xmlns="http://www.bea.com/ns/weblogic/weblogic-web-app"> 3:  <context-root>/</context-root> 4: </weblogic-web-app>

### [5] Oracle WebLogic Server documentation — web (`find-1`)

- **Source**: [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

> Oracle's official documentation root for WebLogic Server; it covers deploying web applications and serving static content, which is how the page replaces the existing 'Hello world' page. Not from a listed source, so the exact WebLogic version in use and the document-root layout should be confirmed against the customer's installation.

### [6] MDN Web Docs: HTML and CSS — web (`find-2`)

- **Source**: [https://developer.mozilla.org/en-US/docs/Learn_web_development](https://developer.mozilla.org/en-US/docs/Learn_web_development)

> Mozilla's reference and learning material for HTML, CSS and responsive layout, enough to build a stylish static page with no framework or build step. Not from a listed source; MDN is community-maintained, so check the page for its current edition.

### [7] W3C Web Content Accessibility Guidelines (WCAG) 2.2 — web (`find-3`)

- **Source**: [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/)

> The W3C Recommendation for accessible web content, covering colour contrast, text size and keyboard use. It gives a checkable standard for 'stylish' that still reads well for all visitors. No regulation is named in the request, so it is applied as good practice rather than a legal duty.

### [8] OWASP Secure Headers Project — web (`find-4`)

- **Source**: [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/)

> OWASP guidance on HTTP response headers such as Content-Security-Policy and X-Content-Type-Options, relevant to a public static page. Whether WebLogic or a front proxy sets them must be confirmed; headers are a baseline hardening step even for a read-only page.

### [9] web.dev Learn Performance — web (`find-5`)

- **Source**: [https://web.dev/learn/performance](https://web.dev/learn/performance)

> Google's guidance on page speed, image sizing and font loading, which helps keep a visually rich landing page fast. It is vendor guidance, so treat it as practice rather than a standard.

