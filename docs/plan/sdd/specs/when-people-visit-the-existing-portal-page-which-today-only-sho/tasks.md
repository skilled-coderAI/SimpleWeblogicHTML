# Tasks

Ordered, atomic tasks. A downstream coding agent executes these top-to-bottom. Do not reorder without first re-validating dependencies.

## T01 — Capture the current 'Hello world' version as a tagged baseline so every later change has a proven way back (production grade requires rollback, and the request says the existing deployment must keep working). (`t1`) [(1)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/README.md#L1-L30)[(3)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/web.xml#L1-L7)[(4)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/WEB-INF/weblogic.xml#L1-L4)

- **Complexity**: S
- **Files touched**: docs/release/rollback.md (new), WEB-INF/web.xml (read only), WEB-INF/weblogic.xml (read only)
- **Components**: c_release_recovery, c_weblogic_deployment

**Acceptance criteria:**

- [ ] List the repository tags and see 'baseline-hello-world' pointing at the commit whose index.html body reads 'Hello world'
- [ ] Open docs/release/rollback.md and see the steps to redeploy the tagged version in the WebLogic Console and the check that the page opens at / afterwards
- [ ] Compare WEB-INF/web.xml and WEB-INF/weblogic.xml with the tag: they are identical (context root stays /)

## T02 — Deliver a working thin slice: the existing page shows a native country dropdown that displays the chosen country straight away (R2, R3, R4). (`t2`) [(7)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)[(2)](https://github.com/skilled-coderAI/SimpleWeblogicHTML/blob/67fd1b2537cc3fe9b8df1a6614040f861d418a74/index.html#L1-L6)

- **Complexity**: M
- **Files touched**: index.html
- **Depends on**: t1
- **Components**: c_portal_page

**Acceptance criteria:**

- [ ] Open the page: a dropdown labelled 'Country' shows 'Select a country' and no selected country is displayed
- [ ] Open the dropdown: country names are listed in alphabetical order and one can be selected
- [ ] Select 'France': the page shows 'France' at once; then select 'Japan': the page shows 'Japan' and no longer shows 'France'
- [ ] Reload the page: the dropdown is back on the prompt and no country is shown (nothing is stored)

## T03 — Make the page stylish with the dropdown centred horizontally and vertically on desktop and phone-sized screens (R1, R2), against a design that a named person has agreed in writing before styling starts. (`t3`) [(8)](https://www.w3.org/TR/WCAG22/)

- **Complexity**: M
- **Files touched**: index.html, docs/release/design-approval.md (new)
- **Depends on**: t2
- **Components**: c_portal_page

**Acceptance criteria:**

- [ ] Open docs/release/design-approval.md: it names the approver, the approval date (earlier than the styling work) and the agreed look
- [ ] Open the page at desktop width: it no longer looks like the plain 'Hello world' page and the named approver confirms the look matches docs/release/design-approval.md
- [ ] At 1280x800 and at 390x844 the dropdown sits in the middle of the window both horizontally and vertically
- [ ] Press Tab: a visible focus outline appears on the dropdown
- [ ] Run a colour contrast check on the label, dropdown and selected-country text: all meet WCAG 2.2 AA ratios (4.5:1 for normal text)

## T04 — Prove the page can be used by keyboard and screen reader, as the success criteria require. (`t4`) [(7)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/select)[(8)](https://www.w3.org/TR/WCAG22/)

- **Complexity**: S
- **Files touched**: index.html, docs/release/test-pass.md (new)
- **Depends on**: t3
- **Components**: c_portal_page

**Acceptance criteria:**

- [ ] With the mouse unplugged, Tab reaches the dropdown, arrow keys change the country and the selected country appears on the page
- [ ] With a screen reader on, the dropdown is announced with the name 'Country' and a newly chosen country is read out
- [ ] An automated WCAG 2.2 AA scan of the page reports no errors

## T05 — Add security response headers where WebLogic allows, as the production baseline asks, without changing how the page is served. (`t5`) [(10)](https://owasp.org/www-project-asvs/)[(9)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: S
- **Files touched**: docs/release/hardening.md (new), WEB-INF/web.xml (read only), WEB-INF/weblogic.xml (read only)
- **Depends on**: t1
- **Components**: c_weblogic_deployment

**Acceptance criteria:**

- [ ] Request the page address over https and see the headers listed in hardening.md in the response
- [ ] Request the page over http and see it refused or redirected to https
- [ ] Confirm with the administrators in hardening.md that the file storage is encrypted at rest
- [ ] Compare WEB-INF/web.xml and WEB-INF/weblogic.xml with the baseline tag: behaviour is unchanged

## T06 — Set up availability monitoring because production grade requires an alert when the page stops responding, and show the alert fires. (`t6`)

- **Complexity**: M
- **Files touched**: docs/release/monitoring.md (new)
- **Depends on**: t1
- **Components**: c_availability_monitor

**Acceptance criteria:**

- [ ] The monitoring dashboard shows the page URL as up with a recent check time
- [ ] Stop the deployment on a test server: an alert reaches the named recipient within the stated interval, and monitoring.md records the time of the stop and of the alert
- [ ] Restart the deployment: the dashboard shows the page URL as up again and the alert clears
- [ ] Server log entries for the page appear in the logging tool

## T07 — Back up the deployed site files with a 24-hour recovery point, show a backup restores, and write the restore runbook, as the success criteria require. (`t7`)

- **Complexity**: S
- **Files touched**: docs/release/runbook.md (new)
- **Depends on**: t1
- **Components**: c_release_recovery

**Acceptance criteria:**

- [ ] The backup log shows a successful backup within the last 24 hours
- [ ] Restore the latest backup onto a test server: index.html and WEB-INF files match the deployed ones and the page opens at /
- [ ] Following only runbook.md, someone other than the author restores the page on a test server and the page opens at / within 4 hours
- [ ] runbook.md states the recovery point of 24 hours and who to call

## T08 — Release the change to WebLogic by the documented steps after a named test pass (the request requires deployment by documented steps and a test pass before release). (`t8`) [(9)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: M
- **Files touched**: docs/release/test-pass.md, docs/release/deploy.md (new), index.html (read only)
- **Depends on**: t4, t5, t6, t7
- **Components**: c_release_recovery, c_weblogic_deployment, c_portal_page

**Acceptance criteria:**

- [ ] test-pass.md lists each check, the browser, the tester's name and a pass result, all passing
- [ ] After deploying by deploy.md, the page opens at its current address and shows the dropdown
- [ ] Pick a country on the deployed page: it is shown at once; the tag 'release-country-dropdown' exists on the deployed commit
- [ ] The monitoring probe stays up throughout the release

## T09 — Prove rollback works by rehearsing a redeploy of the tagged baseline, as the production grade and the success criteria require a way back to the previous page. (`t9`) [(9)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: S
- **Files touched**: docs/release/rollback.md, WEB-INF/web.xml (read only), WEB-INF/weblogic.xml (read only)
- **Depends on**: t8
- **Components**: c_release_recovery, c_weblogic_deployment

**Acceptance criteria:**

- [ ] Redeploy 'baseline-hello-world' by rollback.md: the page opens at the same address showing 'Hello world'
- [ ] Redeploy 'release-country-dropdown': the page opens at the same address and the dropdown returns
- [ ] WEB-INF/web.xml and WEB-INF/weblogic.xml are identical in both deployments and the context root stays /
- [ ] rollback.md records the rehearsal date, the person and the time taken, and the monitoring probe shows the page up after each redeploy

