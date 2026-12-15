# Tasks

Ordered, atomic tasks. A downstream coding agent executes these top-to-bottom. Do not reorder without first re-validating dependencies.

## T01 — Produce a written summary of the existing site from the repository, so the customer's reviewer can confirm it matches the site they know (R1 asks for exploration first). (`t1`)

- **Complexity**: M
- **Files touched**: docs/site-survey.md (new), docs/site-inventory.md (new)
- **Components**: c_site_survey

**Acceptance criteria:**

- [ ] Open docs/site-inventory.md and check that every page route or file found in the repository has one row with its links
- [ ] Open docs/site-survey.md and see sections for stack, behaviours, sign-in and roles, personal data (yes or no, GDPR noted), visitor volumes and hosting region
- [ ] Open the brand guide section of docs/site-survey.md and see either the customer's answer to the brand guide or mockup question, or the recorded decision that no guide was supplied and a design direction will be proposed for approval
- [ ] The customer's reviewer confirms in writing that the summary matches the site they know

## T02 — Capture a before-refresh baseline of the existing site so later checks can prove nothing regressed (the request requires every page, function and link to keep working). (`t2`) [(4)](https://web.dev/articles/vitals)

- **Complexity**: M
- **Files touched**: docs/baseline.md (new), docs/test-matrix.md (new), tests/baseline/ (new)
- **Depends on**: t1
- **Components**: c_regression_check

**Acceptance criteria:**

- [ ] Open docs/baseline.md and see a screenshot, LCP, INP and CLS values for every page in the inventory
- [ ] Open docs/test-matrix.md and see named current desktop and mobile browsers and at least three screen widths
- [ ] Accessibility scan results are recorded per page

## T03 — Create the automated regression suite that proves every surveyed page, link, function and piece of content still works, so the refresh is checked before release (success criterion: everything still works). (`t3`)

- **Complexity**: M
- **Files touched**: tests/regression/pages.spec (new), tests/regression/links.spec (new), tests/regression/content-snapshot (new)
- **Depends on**: t2
- **Components**: c_regression_check

**Acceptance criteria:**

- [ ] Run the regression suite against the unchanged site: all tests pass
- [ ] The suite has one test per inventory row; deleting a link from a page makes the links test fail
- [ ] Sign-in and role checks run where the survey found sign-in, and pass on the unchanged site

## T04 — Define the refreshed visual language as named style values within the existing brand, with a design direction shown for approval (the open question on a brand guide is unanswered, so direction is proposed). (`t4`) [(1)](https://www.w3.org/TR/WCAG22/)[(5)](https://www.w3.org/community/design-tokens/)

- **Complexity**: M
- **Files touched**: styles/design-tokens (new, in the site's existing stylesheet format), docs/design-direction.md (new)
- **Depends on**: t1
- **Components**: c_design_system

**Acceptance criteria:**

- [ ] Open docs/design-direction.md and see the sample look with the existing logo, name and brand colours kept
- [ ] Contrast table shows every text and background pair at or above 4.5:1 for body text and 3:1 for large text
- [ ] The customer's reviewer approves the direction in writing before t5 starts

## T05 — Apply the design to the main page and the shared layout so one page shows the new look end to end on desktop and mobile (thin slice). (`t5`) [(2)](https://web.dev/learn/design)[(3)](https://developer.mozilla.org/en-US/docs/Web/CSS)

- **Complexity**: M
- **Files touched**: Shared layout template (existing, named in survey), Home page template (existing, named in survey), styles/layout (existing or new)
- **Depends on**: t3, t4
- **Components**: c_site_presentation, c_design_system

**Acceptance criteria:**

- [ ] Open the home page on a desktop width and a 390 px mobile width and see the new colours, typography and layout with the original logo
- [ ] Run the regression suite: all tests pass for the home page and links in the header and footer
- [ ] Keyboard focus is visible on every interactive element of the home page

## T06 — Apply the design to all remaining content pages so every surveyed content page shows the new look with content and links unchanged. (`t6`) [(2)](https://web.dev/learn/design)

- **Complexity**: M
- **Files touched**: Page templates for each remaining content page (existing, named in survey), styles/pages (existing or new), Image assets (existing, replaced or new)
- **Depends on**: t5
- **Components**: c_site_presentation

**Acceptance criteria:**

- [ ] Open each content page in docs/site-inventory.md and see the new design; none keeps the old look
- [ ] Run the regression suite: all tests pass for these pages, including content snapshot and links
- [ ] The customer's reviewer approves the new look of these pages

## T07 — Apply the design to the sign-in screens and role-specific pages, only where the survey found sign-in, so the look is new while single sign-on and roles are unchanged (split from t6 as the Estimator flagged). (`t13`)

- **Complexity**: S
- **Files touched**: Sign-in and role page templates (existing, named in survey), styles/pages (existing)
- **Depends on**: t6
- **Components**: c_site_presentation

**Acceptance criteria:**

- [ ] Where the survey found sign-in, sign in through the customer's single sign-on as each role and see the new design with the same access as before
- [ ] A user without a role is still refused the pages they were refused before
- [ ] Run the regression suite sign-in and role tests: all pass; if the survey found no sign-in, docs/site-survey.md says so and no sign-in is added

## T08 — Prove the refreshed site displays correctly and keeps all content and links on the stated browsers and screen sizes (stated success criteria). (`t7`) [(3)](https://developer.mozilla.org/en-US/docs/Web/CSS)

- **Complexity**: M
- **Files touched**: docs/verification-report.md (new), tests/compat/ (new)
- **Depends on**: t13
- **Components**: c_regression_check

**Acceptance criteria:**

- [ ] Run the suite on every browser and screen size in docs/test-matrix.md: all pass
- [ ] Content snapshot diff shows no removed content or links except those the customer chose to change
- [ ] Screenshots on a 390 px width show no horizontal scrolling on any page

## T09 — Prove the refreshed pages meet the accessibility target WCAG 2.1 level AA that Teksplan chose (split from t7 as the Estimator flagged). (`t14`) [(1)](https://www.w3.org/TR/WCAG22/)

- **Complexity**: S
- **Files touched**: docs/verification-report.md (existing from t7)
- **Depends on**: t7
- **Components**: c_regression_check

**Acceptance criteria:**

- [ ] Accessibility scan shows no AA failures on any page in the inventory
- [ ] Tab through the home page and one sign-in or key page: focus is visible and the order is logical
- [ ] Report lists each page with its scan result next to the baseline

## T10 — Prove the refresh does not slow the site, by comparing Core Web Vitals with the baseline (split from t7 as the Estimator flagged). (`t15`) [(4)](https://web.dev/articles/vitals)

- **Complexity**: S
- **Files touched**: docs/verification-report.md (existing from t7)
- **Depends on**: t7
- **Components**: c_regression_check

**Acceptance criteria:**

- [ ] Core Web Vitals per page are no worse than the baseline, or each difference is listed and accepted by the reviewer
- [ ] Report shows before and after LCP, INP and CLS for every page in the inventory

## T11 — Make the release repeatable with a pipeline that blocks on failing checks, a found secret or missing TLS, as the production grade requires. (`t8`)

- **Complexity**: M
- **Files touched**: Pipeline definition file for the customer's CI (new), docs/release-procedure.md (new)
- **Depends on**: t3
- **Components**: c_release_pipeline

**Acceptance criteria:**

- [ ] Push a change that breaks a link test: the pipeline stops and nothing is deployed
- [ ] Push a change containing a test secret: the pipeline stops; search the repository and pipeline logs for secrets: none found
- [ ] Deploy to a version served without TLS in staging: the pipeline blocks the release
- [ ] Deploy to a staging copy twice from the procedure with identical results

## T12 — Record who changed what and when for every release, rollback and setting change, because the production grade and Teksplan's baseline require an audit trail and the existing audit trail must be preserved (split from t8 as the Estimator flagged). (`t16`)

- **Complexity**: S
- **Files touched**: Pipeline definition file (existing from t8), docs/release-procedure.md (existing)
- **Depends on**: t8
- **Components**: c_release_pipeline

**Acceptance criteria:**

- [ ] Run a release to staging: a record lists the actor, the change and the time, and can be found by release id
- [ ] Try to edit or delete a record: the attempt is refused
- [ ] Where the survey found an existing audit trail, its entries are the same before and after the release

## T13 — Set up uptime monitoring with an alert to a named person, because the production grade sets a 99.9% monthly availability target. (`t9`)

- **Complexity**: M
- **Files touched**: ops/monitoring definition (new), docs/runbook-incident.md (new)
- **Depends on**: t8
- **Components**: c_ops_monitoring

**Acceptance criteria:**

- [ ] Take the staging copy offline on purpose: the named person receives an alert within 5 minutes
- [ ] Bring it back: a recovery notice is sent and the check turns green
- [ ] docs/runbook-incident.md names the recipient and the first three steps
- [ ] The monthly report shows availability as a percentage next to the 99.9% target

## T14 — Put daily backups in place with a stated 24 hour recovery point and show one restore working, because the production grade requires restore-checked backups. (`t10`)

- **Complexity**: M
- **Files touched**: ops/backup definition (new), docs/runbook-restore.md (new)
- **Depends on**: t8
- **Components**: c_ops_monitoring

**Acceptance criteria:**

- [ ] List backups: one exists for each of the last 2 days
- [ ] Restore the latest backup to a separate environment and run the regression suite: all tests pass
- [ ] The restore test record shows the time taken against the 4 h target
- [ ] Backup storage shows encryption at rest enabled

## T15 — Verify and record encryption, secrets handling and GDPR handling before go-live, because Teksplan's baseline requires them and the survey may find personal data. (`t18`)

- **Complexity**: M
- **Files touched**: docs/security-checks.md (new), ops/monitoring definition (existing from t9)
- **Depends on**: t9, t10, t16
- **Components**: c_ops_monitoring

**Acceptance criteria:**

- [ ] Open docs/security-checks.md and see a dated pass or fail for TLS validity, encryption at rest of stored data and backups, and no secrets in code or logs
- [ ] The TLS certificate check raises an alert to the named person when pointed at an expired test certificate
- [ ] Where the survey found personal data, the record lists retention and access rules and the customer confirms them; where none, the record says so

## T16 — Demonstrate rollback to the previous version once before go-live, as the success criteria require. (`t11`)

- **Complexity**: M
- **Files touched**: Pipeline definition file (existing from t8), docs/rollback-demo.md (new)
- **Depends on**: t7, t14, t15, t9, t10, t16
- **Components**: c_release_pipeline

**Acceptance criteria:**

- [ ] On staging, deploy the refreshed site, run the rollback, and see the old design and a passing regression suite
- [ ] docs/rollback-demo.md records who ran it, when, and the time taken
- [ ] The rollback appears as an audit record with actor and time

## T17 — Write the deployment and rollback runbooks so someone other than the author can release and reverse the site (split from t11 as the Estimator flagged; delivered with the release). (`t17`)

- **Complexity**: S
- **Files touched**: docs/runbook-deploy.md (new), docs/runbook-rollback.md (new)
- **Depends on**: t11
- **Components**: c_release_pipeline

**Acceptance criteria:**

- [ ] Someone other than the author follows docs/runbook-deploy.md on staging and completes a release
- [ ] The same person follows docs/runbook-rollback.md and returns staging to the previous version
- [ ] Each runbook names who decides, the steps in order and how to confirm success

## T18 — Release the refreshed site to the live site with a go or no-go check and confirm that sign-in, roles, audit trail and data work unchanged afterwards. (`t12`)

- **Complexity**: S
- **Files touched**: docs/go-live-record.md (new)
- **Depends on**: t11, t17, t18, t13
- **Components**: c_release_pipeline, c_site_presentation, c_ops_monitoring

**Acceptance criteria:**

- [ ] docs/go-live-record.md names who decided go and the time
- [ ] After release, run the regression suite against the live site: all tests pass
- [ ] Where the survey found sign-in, roles and an audit trail, sign in as each role and see the same access, and a new audit entry is recorded
- [ ] The uptime check stays green for 24 hours after release

