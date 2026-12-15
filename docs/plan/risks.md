# Risks

## risk-1 (Medium)

When the restyled index page is published to all visitors, a layout or markup change can hide or break existing links, forms or content, so visitors on the public entry page can no longer reach what the page offered before. [(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

**Mitigation**: The coding agent lists everything the current index page offers before editing and checks each item is still visible and working after the change, on desktop and phone. The customer signs off the before and after comparison before the full release.

## risk-2 (Medium)

When the rollback to the previous index page has not been rehearsed, a faulty release (blank page, broken styling) stays live longer, so all visitors see a broken entry page until someone works out the return steps.

**Mitigation**: The coding agent writes the runbook with the exact return steps and who may carry them out. The operations team rehearses it in a non-production environment and confirms the previous page version comes back, before the staged release begins.

## risk-3 (Medium)

When the green shade is chosen by look alone, it may fall below the 4.5:1 contrast minimum against the page background, so visitors with low vision or a phone in sunlight cannot read the greeting. The criterion number is unconfirmed. [(1)](https://www.w3.org/TR/WCAG22/)

**Mitigation**: The coding agent picks a green and checks its contrast ratio against the actual background with a contrast checker, recording the result. The customer confirms the WCAG criterion and target level, which the source asks to be verified.

## risk-4 (Medium)

When the index page goes down or fails to load after release, the 99.9% monthly availability target, which is an assumption, is missed and nobody is told, so visitors face an unavailable entry page until someone notices.

**Mitigation**: The coding agent sets up an availability check on the index page URL with an alert to the responsible team. The customer names that team and confirms the 99.9% target, 24 h recovery point and 4 h recovery time. A tester takes the page offline in staging and confirms the alert arrives.

## risk-5 (Low)

When the change is published, an unauthorised or unrecorded edit could alter the public page, since the plan assumes existing single sign-on, roles and audit are unchanged and has not confirmed them. Visitors could then see altered content.

**Mitigation**: The customer confirms that only authorised roles can publish and that each publish is logged with who, what and when. The coding agent checks that a test publish appears in the audit trail and that an unauthorised account is refused.

## risk-6 (Low)

When the new styling or greeting is added, a font, script or image pulled from an outside host, or a secret or personal detail left in the page source, could leak data or break the page if that host is unavailable. Visitors would be affected. [(2)](https://developer.mozilla.org/en-US/docs/Web/CSS/color)[(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

**Mitigation**: The coding agent uses plain CSS and local assets only, with no new outside dependency, and checks the published source for secrets and personal data. A tester confirms the page loads fully over TLS with no mixed-content warnings.

## risk-7 (Low)

When the customer expects a greeting that changes with the time of day, the fixed text 'Hi, Good Morning!' will read wrongly in the afternoon or evening, so visitors see a mismatched greeting. The plan fixes the text as the customer's accepted wording. [(4)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours)

**Mitigation**: The customer confirms in writing that the fixed wording is accepted for all hours, or asks for a time-based greeting as a separate decision that the coding agent then plans.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

