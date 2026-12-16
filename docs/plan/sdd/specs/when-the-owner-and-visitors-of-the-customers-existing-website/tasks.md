# Tasks

Ordered, atomic tasks. A downstream coding agent executes these top-to-bottom. Do not reorder without first re-validating dependencies.

## T01 — A tagged baseline of the current site and a before-state archive exist, so the rollback has a known earlier version (production grade requires a tested way back). (`t1`) [(1)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)[(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)

- **Complexity**: S
- **Files touched**: docs/release/before/ (new)
- **Components**: c_release_rollback, c_weblogic_deployment

**Acceptance criteria:**

- [ ] List the repository tags and see the baseline tag pointing at the current commit
- [ ] Open the archived version's index.html and see the same 'Hello world' page as the live site
- [ ] Open docs/release/before/ and find one screenshot per width: desktop, tablet and phone

## T02 — The modern visual style exists as one static stylesheet with self-hosted fonts, readable contrast, visible keyboard focus and a responsive layout, so R1 can be delivered without behaviour. (`t2`) [(7)](https://www.w3.org/TR/WCAG22/)[(8)](https://developer.mozilla.org/en-US/docs/Web/CSS)[(9)](https://web.dev/learn/design)[(11)](https://owasp.org/www-project-secure-headers/)

- **Complexity**: M
- **Files touched**: css/style.css (new), css/fonts/ (new)
- **Depends on**: t1
- **Components**: c_stylesheet

**Acceptance criteria:**

- [ ] Open css/style.css and find no script, no external URL and no import from a third-party CDN
- [ ] Run a contrast checker on the text and background colour pairs and see every pair at least 4.5:1 (WCAG 2.2 AA)
- [ ] Press Tab on a test page using the stylesheet and see a visible focus outline on each focusable element
- [ ] Resize a test page to phone, tablet and desktop widths and see no horizontal scrolling

## T03 — The existing home page shows the new look at the same address with the same content, by adding only a stylesheet link, a viewport setting and class names. (`t3`) [(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)[(8)](https://developer.mozilla.org/en-US/docs/Web/CSS)

- **Complexity**: S
- **Files touched**: index.html
- **Depends on**: t2
- **Components**: c_page_markup

**Acceptance criteria:**

- [ ] Open / and see the modern style applied with the text 'Hello world' unchanged
- [ ] Compare the old and new index.html and see only a stylesheet link, a viewport meta tag and class attributes added; no script and no new link or element with behaviour
- [ ] Open the page at phone width and see readable text with no sideways scrolling
- [ ] Confirm the page title is still 'Portal Title'

## T04 — The refreshed site installs on the existing WebLogic server through the same Console steps, unchanged descriptors and correct static caching, so visitors get the new look. (`t4`) [(10)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)[(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)

- **Complexity**: M
- **Files touched**: docs/release/staging-check.md (new)
- **Depends on**: t3
- **Components**: c_weblogic_deployment

**Acceptance criteria:**

- [ ] Run a diff of WEB-INF/web.xml and WEB-INF/weblogic.xml against the baseline tag and see no difference
- [ ] Install through the WebLogic Console using the README steps and see the deployment in the Active state
- [ ] Open the staging address over HTTPS and see the styled page, with the stylesheet and font files returning HTTP 200
- [ ] Reload after a second deployment and see the new stylesheet, not a cached old one

## T05 — The refresh is proven visual only, readable and responsive in the visitors' browsers, by manual before/after comparison because the repository has no automated tests. (`t5`) [(7)](https://www.w3.org/TR/WCAG22/)[(9)](https://web.dev/learn/design)

- **Complexity**: M
- **Files touched**: docs/release/after/ (new), docs/release/review.md (new)
- **Depends on**: t4
- **Components**: c_release_rollback, c_page_markup, c_stylesheet

**Acceptance criteria:**

- [ ] Open docs/release/review.md and see a before/after pair for each of desktop, tablet and phone widths
- [ ] Check each page address before and after and see the same address, the same text and the same functions, with no difference in behaviour
- [ ] Open the staging site in current Chrome, Firefox, Edge and Safari and see no layout break in any
- [ ] Complete a keyboard-only pass and a contrast check and see both recorded as passed in review.md

## T06 — The customer approves the new look and the rollback is proven, so release can go ahead (the request gives rollback by redeploying the earlier version as a success criterion). (`t6`) [(10)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: S
- **Files touched**: docs/release/review.md, docs/release/rollback-test.md (new)
- **Depends on**: t5
- **Components**: c_release_rollback, c_weblogic_deployment

**Acceptance criteria:**

- [ ] Open review.md and see the customer reviewer's named approval of the before/after comparison with a date
- [ ] On staging redeploy the baseline archive through the Console and see the old 'Hello world' page served
- [ ] Redeploy the refreshed version again and see the new look, with the rollback time recorded at or under 1 hour

## T07 — Operators are alerted if the site stops serving pages after release (the request requires monitoring and an alert). (`t7`)

- **Complexity**: S
- **Files touched**: docs/release/monitoring.md (new)
- **Depends on**: t4
- **Components**: c_monitoring

**Acceptance criteria:**

- [ ] Open the monitoring dashboard and see the home page check reporting up
- [ ] Stop the staging deployment and see an alert reach the operators within the stated check interval
- [ ] Restart the deployment and see the check recover and the alert clear

## T08 — The operators have a short runbook for the staged rollout and rollback, since the production grade calls for rollout, rollback and runbooks. (`t8`) [(1)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)

- **Complexity**: S
- **Files touched**: docs/release/runbook.md (new)
- **Depends on**: t6, t7
- **Components**: c_release_rollback

**Acceptance criteria:**

- [ ] Open runbook.md and find steps for staged rollout, go or no-go check, rollback with RPO as the last tagged version and RTO of 1 hour, and who to alert
- [ ] Have an operator who did not write it follow the rollback steps on staging and see the earlier look restored

## T09 — The refreshed site is released to production in stages and verified, with monitoring live. (`t9`) [(10)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: M
- **Files touched**: docs/release/release-log.md (new)
- **Depends on**: t8
- **Components**: c_release_rollback, c_weblogic_deployment, c_monitoring

**Acceptance criteria:**

- [ ] After the staged step, open the production address over HTTPS and see the new look with the same content and function
- [ ] Open the monitoring dashboard and see the home page check up after release
- [ ] Open release-log.md and see the go or no-go decision, its time, and the name of the decider
- [ ] Confirm the rollback archive is still available and the baseline tag exists

