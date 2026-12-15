# Acceptance Test Specifications

One test (or test group) per task. The coding agent implements these in the project's test framework before the task is closed.

## T01 — Record the current index page (content, links, look) as a before baseline so the restyle can be compared and nothing it offered is lost. (`t1`)

- **Files under test**: docs/index-baseline/checklist.md (new), docs/index-baseline/desktop.png (new), docs/index-baseline/phone.png (new)
- **Components**: c_index_page

### Acceptance criteria (must all hold)

- [ ] Open docs/index-baseline/checklist.md and see every visible link and content block of the current page listed, each with its target
- [ ] Open the two screenshots and see the current page at desktop and phone widths

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T02 — Add the fixed English greeting 'Hi, Good Morning!' in green text to the index page, delivering R2 and R3 as the thin slice with a contrast-safe shade. (`t2`)

- **Files under test**: index page markup file (existing, name taken from the repository), index page stylesheet (existing, or new if none exists)
- **Components**: c_index_page

### Acceptance criteria (must all hold)

- [ ] Open the index page and see the text 'Hi, Good Morning!' displayed, in green
- [ ] Run a contrast checker on the greeting colour against its background and see a ratio of 4.5:1 or higher
- [ ] Walk the t1 checklist and see every item still present and working

### Authored scenarios

#### `as1` — Greeting shows in green

**Given**
- The restyled index page is deployed to staging
- A visitor uses a desktop browser at 1280 px width

**When**
- The visitor opens the index page address

**Then**
- [ ] The text 'Hi, Good Morning!' is visible at the top of the page
- [ ] The greeting text colour is green, not the default text colour
- [ ] The greeting text appears once

> Covers R2 and R3.

#### `as2` — Greeting contrast meets 4.5:1

**Given**
- The greeting colour and its page background are known
- The site has one colour scheme, or each scheme is listed

**When**
- A contrast checker compares the greeting colour with its background in each colour scheme

**Then**
- [ ] Every ratio is 4.5:1 or higher
- [ ] A ratio of 4.4:1 fails the check and blocks the release under r_contrast

> Boundary twin at 4.5 versus 4.4.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T03 — Restyle the index page in place with plain CSS (colours, fonts, spacing, responsive layout) consistent with the site's brand, delivering R1. (`t3`)

- **Files under test**: index page stylesheet (existing), index page markup file (existing, only for layout hooks), docs/index-baseline/desktop-after.png (new), docs/index-baseline/phone-after.png (new)
- **Components**: c_index_page

### Acceptance criteria (must all hold)

- [ ] Compare before and after screenshots with the customer reviewer and obtain their agreement that the page looks more stylish
- [ ] Open the page at 1280 px and 375 px widths and see no overlapping or cut-off text
- [ ] Walk the t1 checklist and see every item still visible and working
- [ ] Re-run the contrast check on the greeting and see 4.5:1 or higher

### Authored scenarios

#### `as3` — Nothing the page offered is lost

**Given**
- The t1 checklist lists each link and content block with its target
- The restyled page is in staging

**When**
- The reviewer selects every listed link and button on the restyled page

**Then**
- [ ] Each item is visible
- [ ] Each item opens the same destination as in the checklist
- [ ] One missing item fails the check and blocks the release

> Rule r_nothing_lost.

#### `as4` — No overlap on phone, desktop or large text

**Given**
- The restyled page is in staging

**When**
- The page is opened at 375 px and 1280 px widths
- The text size is raised to 200% at each width

**Then**
- [ ] No text overlaps other text or images
- [ ] No text is cut off and no line is hidden
- [ ] The greeting stays fully visible at each size

> Rule r_responsive.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T04 — Confirm the publish path uses the existing sign-in and roles and writes an audit event per publish, because the production grade and staff publishing require it. (`t4`)

- **Files under test**: release pipeline definition (existing, name taken from the repository), docs/release/publish-access.md (new)
- **Components**: c_page_release, c_sign_in

### Acceptance criteria (must all hold)

- [ ] Attempt a publish as an unauthorised user and see it refused
- [ ] Publish as an authorised user and find an audit event with who, what and when for that publish
- [ ] Search the repository and logs and find no secret in the page source

### Authored scenarios

#### `as5` — Unauthorised user cannot publish

**Given**
- A staff member signed in through single sign-on without a publish role

**When**
- The staff member starts a publish of the restyled page

**Then**
- [ ] The publish is refused with a reason shown
- [ ] The live page version is unchanged
- [ ] No new page version has status current

> Negative twin of as6.

#### `as6` — Authorised publish writes an audit event

**Given**
- A staff member with the publish role is signed in through single sign-on

**When**
- The staff member publishes to the small share of visitors

**Then**
- [ ] The new version is served to that share
- [ ] One audit event exists with actor, action, target and occurred_at
- [ ] The audit event cannot be edited afterwards

> Main write audit case.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T05 — Keep the previous index page version and prove a rollback works, since the request demands a tested way back. (`t5`)

- **Files under test**: release pipeline definition (existing), docs/release/rollback-rehearsal.md (new)
- **Components**: c_page_release

### Acceptance criteria (must all hold)

- [ ] In staging publish the new page, run the rollback, and open the page to see the previous version served
- [ ] The rehearsal record states the time taken and is under the 4 h recovery target

### Authored scenarios

#### `as7` — Rollback restores previous page

**Given**
- The new page is published in staging
- The previous version is kept

**When**
- Operations run the rollback

**Then**
- [ ] Opening the page shows the previous version without the new greeting
- [ ] An audit event records who returned it and when
- [ ] The rehearsal record shows a time under 4 h

> Rule r_rollback_ready.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T06 — Add an availability check on the index page over TLS with an alert to the responsible team, to meet the 99.9% availability target. (`t6`)

- **Files under test**: monitoring configuration (existing, name taken from the repository)
- **Components**: c_monitoring

### Acceptance criteria (must all hold)

- [ ] Force the staging page to fail to load and see an alert reach the responsible team
- [ ] Open the dashboard and see availability reported against 99.9%
- [ ] Request the page over plain HTTP and see it redirected to or refused in favour of HTTPS

### Authored scenarios

#### `as9` — Outage raises an alert

**Given**
- The availability check is active on the staging page

**When**
- The staging page is made to fail to load for 5 minutes

**Then**
- [ ] An alert reaches the responsible team
- [ ] The dashboard shows availability against 99.9%

> Assumed: 5 minutes is the test duration, not a customer promise.

#### `as10` — Plain HTTP is not served

**Given**
- The index page is live in staging

**When**
- A visitor requests the page over plain HTTP

**Then**
- [ ] The request is redirected to HTTPS or refused
- [ ] No page content is returned over HTTP

> Encryption in transit.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T07 — Confirm backups of the page content and configuration meet the 24 h recovery point and restore successfully, as the production grade requires. (`t7`)

- **Files under test**: docs/release/restore-test.md (new)
- **Components**: c_page_release

### Acceptance criteria (must all hold)

- [ ] Restore the latest backup into staging and open the restored page to see the index page served
- [ ] The record shows the backup age is under 24 h and the backup is encrypted at rest

### Authored scenarios

#### `as11` — Backup restores the page

**Given**
- The latest backup of page content and configuration exists

**When**
- The backup is restored into staging

**Then**
- [ ] The restored index page loads
- [ ] The backup age is under 24 h
- [ ] The backup is encrypted at rest

> Recovery point from the request assumption.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T08 — Write the runbook for staged release and rollback so the operations team can return to the previous page unaided. (`t8`)

- **Files under test**: docs/runbooks/index-page-release.md (new)
- **Components**: c_page_release, c_monitoring

### Acceptance criteria (must all hold)

- [ ] A person who did not write it follows the runbook in staging and returns the page to the previous version
- [ ] The runbook lists who is alerted and how to confirm recovery

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T09 — Release the restyled page in stages to real customers and verify the success criteria in production. (`t9`)

- **Files under test**: docs/release/release-record.md (new)
- **Components**: c_page_release, c_index_page, c_monitoring

### Acceptance criteria (must all hold)

- [ ] Open the live page over HTTPS and see the green greeting and the restyled layout
- [ ] After the small share stage the availability check shows no failure before going to all visitors
- [ ] On a desktop and a phone open the live page and see no overlap and every t1 checklist item working
- [ ] Inspect the page source and see no secret and no personal data

### Authored scenarios

#### `as8` — Release blocked without rollback and runbook

**Given**
- The rollback test record or the runbook is missing

**When**
- A staff member tries to start the staged release

**Then**
- [ ] The release does not start
- [ ] The reason names the missing rollback test or runbook

> Release gate; nobody may override.

#### `as12` — Staged release then all visitors

**Given**
- The new page is served to a small share of visitors

**When**
- The team checks availability and then releases to all visitors

**Then**
- [ ] The availability check shows no failure before the full release
- [ ] All visitors see the green greeting and restyled layout
- [ ] Going ahead without confirmation requires a recorded reason
- [ ] The page source holds no secret and no personal data

> Rules r_staged_release and r_no_personal_data.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

