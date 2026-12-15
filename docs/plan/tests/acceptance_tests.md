# Acceptance Test Specifications

One test (or test group) per task. The coding agent implements these in the project's test framework before the task is closed.

## T01 — Produce a written summary of the existing site from the repository, so the customer's reviewer can confirm it matches the site they know (R1 asks for exploration first). (`t1`)

- **Files under test**: docs/site-survey.md (new), docs/site-inventory.md (new)
- **Components**: c_site_survey

### Acceptance criteria (must all hold)

- [ ] Open docs/site-inventory.md and check that every page route or file found in the repository has one row with its links
- [ ] Open docs/site-survey.md and see sections for stack, behaviours, sign-in and roles, personal data (yes or no, GDPR noted), visitor volumes and hosting region
- [ ] Open the brand guide section of docs/site-survey.md and see either the customer's answer to the brand guide or mockup question, or the recorded decision that no guide was supplied and a design direction will be proposed for approval
- [ ] The customer's reviewer confirms in writing that the summary matches the site they know

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T02 — Capture a before-refresh baseline of the existing site so later checks can prove nothing regressed (the request requires every page, function and link to keep working). (`t2`)

- **Files under test**: docs/baseline.md (new), docs/test-matrix.md (new), tests/baseline/ (new)
- **Components**: c_regression_check

### Acceptance criteria (must all hold)

- [ ] Open docs/baseline.md and see a screenshot, LCP, INP and CLS values for every page in the inventory
- [ ] Open docs/test-matrix.md and see named current desktop and mobile browsers and at least three screen widths
- [ ] Accessibility scan results are recorded per page

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T03 — Create the automated regression suite that proves every surveyed page, link, function and piece of content still works, so the refresh is checked before release (success criterion: everything still works). (`t3`)

- **Files under test**: tests/regression/pages.spec (new), tests/regression/links.spec (new), tests/regression/content-snapshot (new)
- **Components**: c_regression_check

### Acceptance criteria (must all hold)

- [ ] Run the regression suite against the unchanged site: all tests pass
- [ ] The suite has one test per inventory row; deleting a link from a page makes the links test fail
- [ ] Sign-in and role checks run where the survey found sign-in, and pass on the unchanged site

### Authored scenarios

#### `as1` — Removed link fails regression suite

**Given**
- The regression suite passes on the unchanged site
- The /contact page has a footer link to /privacy

**When**
- The footer link to /privacy is deleted from the refreshed /contact template
- The release owner runs the regression suite

**Then**
- [ ] The links test for /contact fails and names /privacy as missing
- [ ] The release is marked blocked by r_content_preserved

> Negative twin: restoring the link makes the test pass.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T04 — Define the refreshed visual language as named style values within the existing brand, with a design direction shown for approval (the open question on a brand guide is unanswered, so direction is proposed). (`t4`)

- **Files under test**: styles/design-tokens (new, in the site's existing stylesheet format), docs/design-direction.md (new)
- **Components**: c_design_system

### Acceptance criteria (must all hold)

- [ ] Open docs/design-direction.md and see the sample look with the existing logo, name and brand colours kept
- [ ] Contrast table shows every text and background pair at or above 4.5:1 for body text and 3:1 for large text
- [ ] The customer's reviewer approves the direction in writing before t5 starts

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T05 — Apply the design to the main page and the shared layout so one page shows the new look end to end on desktop and mobile (thin slice). (`t5`)

- **Files under test**: Shared layout template (existing, named in survey), Home page template (existing, named in survey), styles/layout (existing or new)
- **Components**: c_site_presentation, c_design_system

### Acceptance criteria (must all hold)

- [ ] Open the home page on a desktop width and a 390 px mobile width and see the new colours, typography and layout with the original logo
- [ ] Run the regression suite: all tests pass for the home page and links in the header and footer
- [ ] Keyboard focus is visible on every interactive element of the home page

### Authored scenarios

#### `as5` — Keyboard focus and access on the home page

**Given**
- The refreshed home page is open at 1280 px width

**When**
- A tester presses Tab through every interactive element

**Then**
- [ ] Each element shows a visible focus indicator
- [ ] Every control is reachable and operable by keyboard

> Negative twin: an element with outline removed fails r_contrast_wcag.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T06 — Apply the design to all remaining content pages so every surveyed content page shows the new look with content and links unchanged. (`t6`)

- **Files under test**: Page templates for each remaining content page (existing, named in survey), styles/pages (existing or new), Image assets (existing, replaced or new)
- **Components**: c_site_presentation

### Acceptance criteria (must all hold)

- [ ] Open each content page in docs/site-inventory.md and see the new design; none keeps the old look
- [ ] Run the regression suite: all tests pass for these pages, including content snapshot and links
- [ ] The customer's reviewer approves the new look of these pages

### Authored scenarios

#### `as2` — Content snapshot catches changed text

**Given**
- A content snapshot was taken from the unchanged site
- The reviewer has not approved any content change

**When**
- One paragraph on /about is reworded during the refresh
- The content snapshot test runs

**Then**
- [ ] The test fails and shows the old and new paragraph
- [ ] The release stays blocked until the reviewer chooses that change

> Only the reviewer may lift this block.

#### `as3` — Single sign-on roles keep the same access

**Given**
- The survey found sign-in with roles member and admin
- On the unchanged site, member is denied /admin and admin is allowed

**When**
- A tester signs in through the customer's single sign-on as member, then as admin, and opens /admin on the refreshed site

**Then**
- [ ] Member sees the existing access-denied behaviour in the new look
- [ ] Admin sees /admin in the new look
- [ ] Both results match the baseline

> Applies only if the survey finds sign-in.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T07 — Apply the design to the sign-in screens and role-specific pages, only where the survey found sign-in, so the look is new while single sign-on and roles are unchanged (split from t6 as the Estimator flagged). (`t13`)

- **Files under test**: Sign-in and role page templates (existing, named in survey), styles/pages (existing)
- **Components**: c_site_presentation

### Acceptance criteria (must all hold)

- [ ] Where the survey found sign-in, sign in through the customer's single sign-on as each role and see the new design with the same access as before
- [ ] A user without a role is still refused the pages they were refused before
- [ ] Run the regression suite sign-in and role tests: all pass; if the survey found no sign-in, docs/site-survey.md says so and no sign-in is added

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T08 — Prove the refreshed site displays correctly and keeps all content and links on the stated browsers and screen sizes (stated success criteria). (`t7`)

- **Files under test**: docs/verification-report.md (new), tests/compat/ (new)
- **Components**: c_regression_check

### Acceptance criteria (must all hold)

- [ ] Run the suite on every browser and screen size in docs/test-matrix.md: all pass
- [ ] Content snapshot diff shows no removed content or links except those the customer chose to change
- [ ] Screenshots on a 390 px width show no horizontal scrolling on any page

### Authored scenarios

#### `as4` — Contrast below 4.5:1 blocks release

**Given**
- Body text on /pricing is set to a grey with contrast 4.2:1 against its background

**When**
- The accessibility scan runs on /pricing

**Then**
- [ ] The scan reports an AA failure on /pricing
- [ ] The release is blocked by r_contrast_wcag with no override available

> Boundary twin: 4.5:1 passes, large text at 3:1 passes.

#### `as11` — Missing browser result gives a warning, not a block

**Given**
- docs/test-matrix.md lists Safari on iPhone at 390 px
- No check result exists for it

**When**
- The release owner views the report

**Then**
- [ ] A warning names the missing combination
- [ ] Release needs the owner's confirmation and is not blocked

> Boundary twin: all combinations present shows no warning.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T09 — Prove the refreshed pages meet the accessibility target WCAG 2.1 level AA that Teksplan chose (split from t7 as the Estimator flagged). (`t14`)

- **Files under test**: docs/verification-report.md (existing from t7)
- **Components**: c_regression_check

### Acceptance criteria (must all hold)

- [ ] Accessibility scan shows no AA failures on any page in the inventory
- [ ] Tab through the home page and one sign-in or key page: focus is visible and the order is logical
- [ ] Report lists each page with its scan result next to the baseline

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T10 — Prove the refresh does not slow the site, by comparing Core Web Vitals with the baseline (split from t7 as the Estimator flagged). (`t15`)

- **Files under test**: docs/verification-report.md (existing from t7)
- **Components**: c_regression_check

### Acceptance criteria (must all hold)

- [ ] Core Web Vitals per page are no worse than the baseline, or each difference is listed and accepted by the reviewer
- [ ] Report shows before and after LCP, INP and CLS for every page in the inventory

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T11 — Make the release repeatable with a pipeline that blocks on failing checks, a found secret or missing TLS, as the production grade requires. (`t8`)

- **Files under test**: Pipeline definition file for the customer's CI (new), docs/release-procedure.md (new)
- **Components**: c_release_pipeline

### Acceptance criteria (must all hold)

- [ ] Push a change that breaks a link test: the pipeline stops and nothing is deployed
- [ ] Push a change containing a test secret: the pipeline stops; search the repository and pipeline logs for secrets: none found
- [ ] Deploy to a version served without TLS in staging: the pipeline blocks the release
- [ ] Deploy to a staging copy twice from the procedure with identical results

### Authored scenarios

#### `as9` — Failing check stops the pipeline

**Given**
- The pipeline is configured with blocking checks

**When**
- A change that breaks a link test is pushed

**Then**
- [ ] The pipeline stops before deploy
- [ ] Nothing is deployed and the release record shows author, change and time


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T12 — Record who changed what and when for every release, rollback and setting change, because the production grade and Teksplan's baseline require an audit trail and the existing audit trail must be preserved (split from t8 as the Estimator flagged). (`t16`)

- **Files under test**: Pipeline definition file (existing from t8), docs/release-procedure.md (existing)
- **Components**: c_release_pipeline

### Acceptance criteria (must all hold)

- [ ] Run a release to staging: a record lists the actor, the change and the time, and can be found by release id
- [ ] Try to edit or delete a record: the attempt is refused
- [ ] Where the survey found an existing audit trail, its entries are the same before and after the release

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T13 — Set up uptime monitoring with an alert to a named person, because the production grade sets a 99.9% monthly availability target. (`t9`)

- **Files under test**: ops/monitoring definition (new), docs/runbook-incident.md (new)
- **Components**: c_ops_monitoring

### Acceptance criteria (must all hold)

- [ ] Take the staging copy offline on purpose: the named person receives an alert within 5 minutes
- [ ] Bring it back: a recovery notice is sent and the check turns green
- [ ] docs/runbook-incident.md names the recipient and the first three steps
- [ ] The monthly report shows availability as a percentage next to the 99.9% target

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T14 — Put daily backups in place with a stated 24 hour recovery point and show one restore working, because the production grade requires restore-checked backups. (`t10`)

- **Files under test**: ops/backup definition (new), docs/runbook-restore.md (new)
- **Components**: c_ops_monitoring

### Acceptance criteria (must all hold)

- [ ] List backups: one exists for each of the last 2 days
- [ ] Restore the latest backup to a separate environment and run the regression suite: all tests pass
- [ ] The restore test record shows the time taken against the 4 h target
- [ ] Backup storage shows encryption at rest enabled

### Authored scenarios

#### `as12` — Restore passes regression suite

**Given**
- A backup from the last 24 hours exists

**When**
- The latest backup is restored to a separate environment

**Then**
- [ ] The regression suite passes
- [ ] The restore record shows time taken within the 4 h target

> Target of 4 h comes from task t10.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T15 — Verify and record encryption, secrets handling and GDPR handling before go-live, because Teksplan's baseline requires them and the survey may find personal data. (`t18`)

- **Files under test**: docs/security-checks.md (new), ops/monitoring definition (existing from t9)
- **Components**: c_ops_monitoring

### Acceptance criteria (must all hold)

- [ ] Open docs/security-checks.md and see a dated pass or fail for TLS validity, encryption at rest of stored data and backups, and no secrets in code or logs
- [ ] The TLS certificate check raises an alert to the named person when pointed at an expired test certificate
- [ ] Where the survey found personal data, the record lists retention and access rules and the customer confirms them; where none, the record says so

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T16 — Demonstrate rollback to the previous version once before go-live, as the success criteria require. (`t11`)

- **Files under test**: Pipeline definition file (existing from t8), docs/rollback-demo.md (new)
- **Components**: c_release_pipeline

### Acceptance criteria (must all hold)

- [ ] On staging, deploy the refreshed site, run the rollback, and see the old design and a passing regression suite
- [ ] docs/rollback-demo.md records who ran it, when, and the time taken
- [ ] The rollback appears as an audit record with actor and time

### Authored scenarios

#### `as7` — Go-live refused without a demonstrated rollback

**Given**
- The look is approved and checks pass
- No rollback has been demonstrated for release 2.0

**When**
- The release owner requests go-live

**Then**
- [ ] Go-live is refused with the reason r_rollback_proven
- [ ] Only the named approver can override, with a recorded reason

> Override case: an override without a reason is rejected.

#### `as8` — Rollback restores the previous design

**Given**
- Release 2.0 is deployed on staging and release 1.0 is the previous release

**When**
- Someone other than the author runs the rollback runbook

**Then**
- [ ] Staging shows the old design with the regression suite passing
- [ ] e_release records the rollback and e_audit_event records who and when

> Covers the main audit-entry assertion.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T17 — Write the deployment and rollback runbooks so someone other than the author can release and reverse the site (split from t11 as the Estimator flagged; delivered with the release). (`t17`)

- **Files under test**: docs/runbook-deploy.md (new), docs/runbook-rollback.md (new)
- **Components**: c_release_pipeline

### Acceptance criteria (must all hold)

- [ ] Someone other than the author follows docs/runbook-deploy.md on staging and completes a release
- [ ] The same person follows docs/runbook-rollback.md and returns staging to the previous version
- [ ] Each runbook names who decides, the steps in order and how to confirm success

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T18 — Release the refreshed site to the live site with a go or no-go check and confirm that sign-in, roles, audit trail and data work unchanged afterwards. (`t12`)

- **Files under test**: docs/go-live-record.md (new)
- **Components**: c_release_pipeline, c_site_presentation, c_ops_monitoring

### Acceptance criteria (must all hold)

- [ ] docs/go-live-record.md names who decided go and the time
- [ ] After release, run the regression suite against the live site: all tests pass
- [ ] Where the survey found sign-in, roles and an audit trail, sign in as each role and see the same access, and a new audit entry is recorded
- [ ] The uptime check stays green for 24 hours after release

### Authored scenarios

#### `as6` — Go-live refused without reviewer approval

**Given**
- Release 2.0 has passed all blocking checks
- The reviewer has not approved the look

**When**
- The release owner requests go-live

**Then**
- [ ] Go-live is refused with the reason r_approval_before_release
- [ ] The release shows Blocked and nothing is deployed

> Positive twin: after the reviewer approves, the release shows Approved with who and when.

#### `as10` — Live check after release keeps audit trail working

**Given**
- The site is live in the refreshed look
- The survey found an audit trail

**When**
- A tester signs in as each role and performs the main audited action

**Then**
- [ ] A new audit entry is recorded with actor, action, target and time
- [ ] The regression suite passes against the live site

> Applies only if the survey found an audit trail.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

