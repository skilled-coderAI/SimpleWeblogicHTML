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
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

