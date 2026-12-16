# Test Specifications

Executable ground truth for the downstream coding agent. Every acceptance criterion in `tasks.md` and every endpoint in `contracts/` MUST be backed by at least one automated test in the project's chosen test framework. The files in this folder are the **specifications** for those tests — the agent translates them into the matching framework (pytest, vitest, cargo test, etc.).

## Files

- `acceptance_tests.md` — one acceptance test per task, derived from `tasks.md`, enriched with LLM-authored Given/When/Then scenarios.
- `contract_tests.md` — one contract test per API endpoint, plus LLM-authored happy-path and error scenarios with realistic example payloads.
- `edge_cases.md` — LLM-authored edge / boundary / concurrency / malformed-input scenarios across the data model and business rules.
- `non_functional_tests.md` — performance, security, reliability, observability, accessibility budgets with numeric thresholds.
- `user_journeys.md` — end-to-end persona-driven journeys derived from declared workflows.
- `test_spec.json` — machine-readable form of the LLM-authored test specification.

## Rule

A task is **not done** until every checkbox below it is backed by a passing test.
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

