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

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

