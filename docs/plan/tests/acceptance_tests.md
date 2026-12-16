# Acceptance Test Specifications

One test (or test group) per task. The coding agent implements these in the project's test framework before the task is closed.

## T01 — A tagged baseline of the current site and a before-state archive exist, so the rollback has a known earlier version (production grade requires a tested way back). (`t1`)

- **Files under test**: docs/release/before/ (new)
- **Components**: c_release_rollback, c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] List the repository tags and see the baseline tag pointing at the current commit
- [ ] Open the archived version's index.html and see the same 'Hello world' page as the live site
- [ ] Open docs/release/before/ and find one screenshot per width: desktop, tablet and phone

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T02 — The modern visual style exists as one static stylesheet with self-hosted fonts, readable contrast, visible keyboard focus and a responsive layout, so R1 can be delivered without behaviour. (`t2`)

- **Files under test**: css/style.css (new), css/fonts/ (new)
- **Components**: c_stylesheet

### Acceptance criteria (must all hold)

- [ ] Open css/style.css and find no script, no external URL and no import from a third-party CDN
- [ ] Run a contrast checker on the text and background colour pairs and see every pair at least 4.5:1 (WCAG 2.2 AA)
- [ ] Press Tab on a test page using the stylesheet and see a visible focus outline on each focusable element
- [ ] Resize a test page to phone, tablet and desktop widths and see no horizontal scrolling

### Authored scenarios

#### `AS3` — Responsive layout at phone width

**Given**
- The refreshed home page is open

**When**
- The browser width is set to 360 px, then 768 px, then 1440 px

**Then**
- [ ] There is no horizontal scrolling at any of the three widths
- [ ] The text is readable without zooming at 360 px

> Boundary check at 320 px: still no sideways scroll.

#### `AS4` — Contrast meets WCAG 2.2 AA

**Given**
- The list of text and background colour pairs in css/style.css

**When**
- A contrast checker is run on every pair

**Then**
- [ ] Every pair is at least 4.5:1

> Negative twin: a pair at 4.4:1 fails and must be fixed.

#### `AS5` — Keyboard focus is visible

**Given**
- The refreshed page is open and no mouse is used

**When**
- The tester presses Tab through every focusable element

**Then**
- [ ] Each focused element shows a visible outline
- [ ] Focus never disappears from view

> If the page has no focusable element, record this in review.md.

#### `AS6` — Stylesheet has no external dependency

**Given**
- css/style.css and css/fonts/ are present

**When**
- The file is searched for script, import and http URLs, and the page is loaded with outside network access blocked

**Then**
- [ ] No script, no third-party CDN import and no external URL is found
- [ ] Fonts load from css/fonts/ and the page renders in the new style


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T03 — The existing home page shows the new look at the same address with the same content, by adding only a stylesheet link, a viewport setting and class names. (`t3`)

- **Files under test**: index.html
- **Components**: c_page_markup

### Acceptance criteria (must all hold)

- [ ] Open / and see the modern style applied with the text 'Hello world' unchanged
- [ ] Compare the old and new index.html and see only a stylesheet link, a viewport meta tag and class attributes added; no script and no new link or element with behaviour
- [ ] Open the page at phone width and see readable text with no sideways scrolling
- [ ] Confirm the page title is still 'Portal Title'

### Authored scenarios

#### `AS1` — Home page shows the new look with the same content

**Given**
- The refreshed site is deployed on staging
- The baseline page shows 'Hello world' with the title 'Portal Title'

**When**
- A visitor opens / on a desktop browser at 1440 px width

**Then**
- [ ] The page shows the modern style from css/style.css
- [ ] The text 'Hello world' and the title 'Portal Title' are unchanged
- [ ] The stylesheet returns HTTP 200

> Compare with the screenshot in docs/release/before/.

#### `AS2` — Only presentation markup was added to index.html

**Given**
- The baseline tag index.html and the refreshed index.html

**When**
- A reviewer diffs the two files

**Then**
- [ ] The only differences are one stylesheet link, one viewport meta tag and class attributes
- [ ] No script element, event attribute or new link with behaviour is present

> Negative twin: any added script or element with behaviour fails R2.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T04 — The refreshed site installs on the existing WebLogic server through the same Console steps, unchanged descriptors and correct static caching, so visitors get the new look. (`t4`)

- **Files under test**: docs/release/staging-check.md (new)
- **Components**: c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Run a diff of WEB-INF/web.xml and WEB-INF/weblogic.xml against the baseline tag and see no difference
- [ ] Install through the WebLogic Console using the README steps and see the deployment in the Active state
- [ ] Open the staging address over HTTPS and see the styled page, with the stylesheet and font files returning HTTP 200
- [ ] Reload after a second deployment and see the new stylesheet, not a cached old one

### Authored scenarios

#### `AS7` — Install through the WebLogic Console with unchanged descriptors

**Given**
- The README install steps and the baseline tag

**When**
- The operator diffs WEB-INF/web.xml and WEB-INF/weblogic.xml against the baseline and installs through the Console

**Then**
- [ ] The diff shows no difference
- [ ] The deployment shows the Active state
- [ ] The staging address over HTTPS serves the styled page with the stylesheet and fonts returning HTTP 200

#### `AS8` — A second deployment is not served from a stale cache

**Given**
- Version 1 of css/style.css is deployed and was loaded once in the browser

**When**
- Version 2 is deployed with a visible colour change and the page is reloaded

**Then**
- [ ] The page shows the new colour, not the old one

> Silent failure: visitors would keep the old look.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T05 — The refresh is proven visual only, readable and responsive in the visitors' browsers, by manual before/after comparison because the repository has no automated tests. (`t5`)

- **Files under test**: docs/release/after/ (new), docs/release/review.md (new)
- **Components**: c_release_rollback, c_page_markup, c_stylesheet

### Acceptance criteria (must all hold)

- [ ] Open docs/release/review.md and see a before/after pair for each of desktop, tablet and phone widths
- [ ] Check each page address before and after and see the same address, the same text and the same functions, with no difference in behaviour
- [ ] Open the staging site in current Chrome, Firefox, Edge and Safari and see no layout break in any
- [ ] Complete a keyboard-only pass and a contrast check and see both recorded as passed in review.md

### Authored scenarios

#### `AS9` — Behaviour is identical before and after

**Given**
- Each page address from the baseline list in review.md

**When**
- The reviewer opens each address on the baseline and on staging

**Then**
- [ ] The address, text and functions are the same
- [ ] review.md records no behavioural difference

> Negative twin: a new element or page found on staging fails R2.

#### `AS10` — Display in the visitors' browsers

**Given**
- Staging is serving the refreshed site

**When**
- The tester opens it in current Chrome, Firefox, Edge and Safari, on desktop and phone widths

**Then**
- [ ] No layout break occurs in any browser
- [ ] Results are recorded in review.md

> Assumed: the customer has not named a browser list, so the current major browsers are used.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T06 — The customer approves the new look and the rollback is proven, so release can go ahead (the request gives rollback by redeploying the earlier version as a success criterion). (`t6`)

- **Files under test**: docs/release/review.md, docs/release/rollback-test.md (new)
- **Components**: c_release_rollback, c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Open review.md and see the customer reviewer's named approval of the before/after comparison with a date
- [ ] On staging redeploy the baseline archive through the Console and see the old 'Hello world' page served
- [ ] Redeploy the refreshed version again and see the new look, with the rollback time recorded at or under 1 hour

### Authored scenarios

#### `AS11` — Rollback by redeploying the baseline archive

**Given**
- Staging runs the refreshed version
- The baseline archive from docs/release/before/ is available

**When**
- The operator redeploys the baseline through the Console, then redeploys the refreshed version

**Then**
- [ ] The old 'Hello world' page is served after the first redeploy
- [ ] The new look is served after the second
- [ ] The rollback time recorded in rollback-test.md is 1 hour or less


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T07 — Operators are alerted if the site stops serving pages after release (the request requires monitoring and an alert). (`t7`)

- **Files under test**: docs/release/monitoring.md (new)
- **Components**: c_monitoring

### Acceptance criteria (must all hold)

- [ ] Open the monitoring dashboard and see the home page check reporting up
- [ ] Stop the staging deployment and see an alert reach the operators within the stated check interval
- [ ] Restart the deployment and see the check recover and the alert clear

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T08 — The operators have a short runbook for the staged rollout and rollback, since the production grade calls for rollout, rollback and runbooks. (`t8`)

- **Files under test**: docs/release/runbook.md (new)
- **Components**: c_release_rollback

### Acceptance criteria (must all hold)

- [ ] Open runbook.md and find steps for staged rollout, go or no-go check, rollback with RPO as the last tagged version and RTO of 1 hour, and who to alert
- [ ] Have an operator who did not write it follow the rollback steps on staging and see the earlier look restored

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T09 — The refreshed site is released to production in stages and verified, with monitoring live. (`t9`)

- **Files under test**: docs/release/release-log.md (new)
- **Components**: c_release_rollback, c_weblogic_deployment, c_monitoring

### Acceptance criteria (must all hold)

- [ ] After the staged step, open the production address over HTTPS and see the new look with the same content and function
- [ ] Open the monitoring dashboard and see the home page check up after release
- [ ] Open release-log.md and see the go or no-go decision, its time, and the name of the decider
- [ ] Confirm the rollback archive is still available and the baseline tag exists

### Authored scenarios

#### `AS12` — Staged production release is verified and recorded

**Given**
- Approval by the named customer reviewer is dated in review.md
- Monitoring is live

**When**
- The staged production step is completed

**Then**
- [ ] The production HTTPS address shows the new look with the same content
- [ ] The monitor reports up
- [ ] release-log.md records the go or no-go decision, its time and the decider's name
- [ ] The baseline tag and rollback archive still exist

> This is the audit-entry check for the main write: the release.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## Sources

1. **[1]** README.md — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** docs/plan/plan.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/plan.json#L1-L25)
6. **[6]** docs/plan/tasks.json — [https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/docs/plan/tasks.json#L1-L25)
7. **[7]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
8. **[8]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-16)*
9. **[9]** web.dev Learn Responsive Design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-16)*
10. **[10]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
11. **[11]** OWASP Secure Headers Project — [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/) *(page opened 2026-12-16)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

