# Acceptance Test Specifications

One test (or test group) per task. The coding agent implements these in the project's test framework before the task is closed.

## T01 — Capture the current 'Hello world' version as a tagged baseline so every later change has a proven way back (production grade requires rollback, and the request says the existing deployment must keep working). (`t1`)

- **Files under test**: docs/release/rollback.md (new), WEB-INF/web.xml (read only), WEB-INF/weblogic.xml (read only)
- **Components**: c_release_recovery, c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] List the repository tags and see 'baseline-hello-world' pointing at the commit whose index.html body reads 'Hello world'
- [ ] Open docs/release/rollback.md and see the steps to redeploy the tagged version in the WebLogic Console and the check that the page opens at / afterwards
- [ ] Compare WEB-INF/web.xml and WEB-INF/weblogic.xml with the tag: they are identical (context root stays /)

### Authored scenarios

#### `a11` — Baseline tag and descriptors match

**Given**
- The baseline tag is created before any change

**When**
- WEB-INF/web.xml and WEB-INF/weblogic.xml are compared with the tag

**Then**
- [ ] The tag 'baseline-hello-world' points to the commit whose index.html body reads 'Hello world'
- [ ] Both descriptor files are byte-identical to the tag

> Rule r_descriptors_unchanged.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T02 — Deliver a working thin slice: the existing page shows a native country dropdown that displays the chosen country straight away (R2, R3, R4). (`t2`)

- **Files under test**: index.html
- **Components**: c_portal_page

### Acceptance criteria (must all hold)

- [ ] Open the page: a dropdown labelled 'Country' shows 'Select a country' and no selected country is displayed
- [ ] Open the dropdown: country names are listed in alphabetical order and one can be selected
- [ ] Select 'France': the page shows 'France' at once; then select 'Japan': the page shows 'Japan' and no longer shows 'France'
- [ ] Reload the page: the dropdown is back on the prompt and no country is shown (nothing is stored)

### Authored scenarios

#### `a1` — Page opens on the prompt with no country shown

**Given**
- The restyled index.html is deployed at /
- The visitor has never opened the page in this browser tab

**When**
- The visitor opens the page

**Then**
- [ ] The dropdown labelled 'Country' shows 'Select a country'
- [ ] The display reads 'No country selected yet'
- [ ] No country name is displayed as selected

> Rule r_start_empty.

#### `a2` — Selecting a country shows it at once

**Given**
- The page is open on the prompt

**When**
- The visitor selects 'France' in the dropdown

**Then**
- [ ] The dropdown shows 'France'
- [ ] The page shows 'Selected country: France' with no reload

> Workflow w_select_country.

#### `a3` — Changing the country replaces the previous one

**Given**
- 'France' is selected and shown

**When**
- The visitor selects 'Japan'

**Then**
- [ ] The page shows 'Selected country: Japan'
- [ ] The text 'France' appears nowhere on the page as a selection

> Rule r_one_country_shown.

#### `a4` — Reload clears the choice and nothing is stored

**Given**
- 'Japan' is selected and shown

**When**
- The visitor reloads the page

**Then**
- [ ] The dropdown is back on 'Select a country'
- [ ] The display reads 'No country selected yet'
- [ ] Browser local storage, session storage and cookies hold no country value
- [ ] No network request is sent when the country is picked

> Rule r_no_storage, a Block rule. Negative twin of a2.

#### `a5` — Returning to the prompt shows no country

**Given**
- 'Japan' is selected

**When**
- The visitor picks the 'Select a country' option again, if it is selectable

**Then**
- [ ] The page shows no selected country
- [ ] The prompt text is not displayed as a country name

> Rule r_prompt_not_a_country. If the prompt option is disabled, assert it cannot be chosen.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T03 — Make the page stylish with the dropdown centred horizontally and vertically on desktop and phone-sized screens (R1, R2), against a design that a named person has agreed in writing before styling starts. (`t3`)

- **Files under test**: index.html, docs/release/design-approval.md (new)
- **Components**: c_portal_page

### Acceptance criteria (must all hold)

- [ ] Open docs/release/design-approval.md: it names the approver, the approval date (earlier than the styling work) and the agreed look
- [ ] Open the page at desktop width: it no longer looks like the plain 'Hello world' page and the named approver confirms the look matches docs/release/design-approval.md
- [ ] At 1280x800 and at 390x844 the dropdown sits in the middle of the window both horizontally and vertically
- [ ] Press Tab: a visible focus outline appears on the dropdown
- [ ] Run a colour contrast check on the label, dropdown and selected-country text: all meet WCAG 2.2 AA ratios (4.5:1 for normal text)

### Authored scenarios

#### `a6` — Dropdown is centred on desktop and phone

**Given**
- The page is open in a browser window

**When**
- The window is 1280x800, then 390x844

**Then**
- [ ] The dropdown's centre is within 2% of the window's horizontal and vertical centre at both sizes
- [ ] No horizontal scrollbar appears at 390 px width

> Boundary twin: also check 320x568 stays usable.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T04 — Prove the page can be used by keyboard and screen reader, as the success criteria require. (`t4`)

- **Files under test**: index.html, docs/release/test-pass.md (new)
- **Components**: c_portal_page

### Acceptance criteria (must all hold)

- [ ] With the mouse unplugged, Tab reaches the dropdown, arrow keys change the country and the selected country appears on the page
- [ ] With a screen reader on, the dropdown is announced with the name 'Country' and a newly chosen country is read out
- [ ] An automated WCAG 2.2 AA scan of the page reports no errors

### Authored scenarios

#### `a7` — Keyboard-only use works

**Given**
- The mouse is unplugged and the page is open

**When**
- The visitor presses Tab, then the Down arrow twice, then Enter

**Then**
- [ ] Focus lands on the dropdown with a visible outline
- [ ] A country is selected and shown on the page

> Rule r_accessible.

#### `a8` — Screen reader announces label and choice

**Given**
- A screen reader is on

**When**
- The visitor focuses the dropdown and picks 'Brazil'

**Then**
- [ ] The dropdown is announced with the name 'Country'
- [ ] 'Selected country: Brazil' is announced from the live region

> Automated WCAG 2.2 AA scan must report 0 errors.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T05 — Add security response headers where WebLogic allows, as the production baseline asks, without changing how the page is served. (`t5`)

- **Files under test**: docs/release/hardening.md (new), WEB-INF/web.xml (read only), WEB-INF/weblogic.xml (read only)
- **Components**: c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Request the page address over https and see the headers listed in hardening.md in the response
- [ ] Request the page over http and see it refused or redirected to https
- [ ] Confirm with the administrators in hardening.md that the file storage is encrypted at rest
- [ ] Compare WEB-INF/web.xml and WEB-INF/weblogic.xml with the baseline tag: behaviour is unchanged

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T06 — Set up availability monitoring because production grade requires an alert when the page stops responding, and show the alert fires. (`t6`)

- **Files under test**: docs/release/monitoring.md (new)
- **Components**: c_availability_monitor

### Acceptance criteria (must all hold)

- [ ] The monitoring dashboard shows the page URL as up with a recent check time
- [ ] Stop the deployment on a test server: an alert reaches the named recipient within the stated interval, and monitoring.md records the time of the stop and of the alert
- [ ] Restart the deployment: the dashboard shows the page URL as up again and the alert clears
- [ ] Server log entries for the page appear in the logging tool

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T07 — Back up the deployed site files with a 24-hour recovery point, show a backup restores, and write the restore runbook, as the success criteria require. (`t7`)

- **Files under test**: docs/release/runbook.md (new)
- **Components**: c_release_recovery

### Acceptance criteria (must all hold)

- [ ] The backup log shows a successful backup within the last 24 hours
- [ ] Restore the latest backup onto a test server: index.html and WEB-INF files match the deployed ones and the page opens at /
- [ ] Following only runbook.md, someone other than the author restores the page on a test server and the page opens at / within 4 hours
- [ ] runbook.md states the recovery point of 24 hours and who to call

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T08 — Release the change to WebLogic by the documented steps after a named test pass (the request requires deployment by documented steps and a test pass before release). (`t8`)

- **Files under test**: docs/release/test-pass.md, docs/release/deploy.md (new), index.html (read only)
- **Components**: c_release_recovery, c_weblogic_deployment, c_portal_page

### Acceptance criteria (must all hold)

- [ ] test-pass.md lists each check, the browser, the tester's name and a pass result, all passing
- [ ] After deploying by deploy.md, the page opens at its current address and shows the dropdown
- [ ] Pick a country on the deployed page: it is shown at once; the tag 'release-country-dropdown' exists on the deployed commit
- [ ] The monitoring probe stays up throughout the release

### Authored scenarios

#### `a9` — Release deploys and rollback restores Hello world

**Given**
- test-pass.md records all checks passed with browser, tester name and result
- The tag 'baseline-hello-world' exists

**When**
- The administrator deploys by deploy.md, then redeploys the baseline tag by rollback.md, then redeploys the release tag

**Then**
- [ ] After deploy the page at / shows the dropdown
- [ ] After rollback the same address shows 'Hello world'
- [ ] After the second deploy the dropdown returns
- [ ] The deployment audit records the administrator and time for each of the three deployments

> Workflow w_release_and_rollback; rules r_change_audit, r_descriptors_unchanged.

#### `a10` — Release is stopped without a passed test pass

**Given**
- test-pass.md has one check marked failed, or no tester name

**When**
- The administrator prepares the release

**Then**
- [ ] The release is not deployed
- [ ] Only a written reason from the release owner allows an override, and it is recorded in test-pass.md

> Rule r_release_pass. Negative twin of a9.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T09 — Prove rollback works by rehearsing a redeploy of the tagged baseline, as the production grade and the success criteria require a way back to the previous page. (`t9`)

- **Files under test**: docs/release/rollback.md, WEB-INF/web.xml (read only), WEB-INF/weblogic.xml (read only)
- **Components**: c_release_recovery, c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Redeploy 'baseline-hello-world' by rollback.md: the page opens at the same address showing 'Hello world'
- [ ] Redeploy 'release-country-dropdown': the page opens at the same address and the dropdown returns
- [ ] WEB-INF/web.xml and WEB-INF/weblogic.xml are identical in both deployments and the context root stays /
- [ ] rollback.md records the rehearsal date, the person and the time taken, and the monitoring probe shows the page up after each redeploy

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
7. **[7]** MDN Web Docs: the select element — [https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select) *(page opened 2026-12-16)*
8. **[8]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
9. **[9]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
10. **[10]** OWASP Application Security Verification Standard (ASVS) — [https://owasp.org/www-project-asvs/](https://owasp.org/www-project-asvs/) *(page opened 2026-12-16)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

