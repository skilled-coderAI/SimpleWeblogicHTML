# Acceptance Test Specifications

One test (or test group) per task. The coding agent implements these in the project's test framework before the task is closed.

## T01 — Capture the current 'Hello world' version as a tagged baseline so every later change has a proven way back (required by R6 production-grade rollback and R5 keep-deployment). (`t1`)

- **Components**: c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] List the repository tags and see baseline-hello-world pointing at the commit whose index.html contains only 'Hello world'
- [ ] Check out the tag and confirm WEB-INF/weblogic.xml still shows context-root '/'

### Authored scenarios

#### `as7` — Baseline tag restores the original Hello world version

**Given**
- The repository before any page change

**When**
- The tags are listed and baseline-hello-world is checked out

**Then**
- [ ] The tag points at the commit whose index.html contains only 'Hello world'
- [ ] WEB-INF/weblogic.xml in that commit still declares context-root '/'

> Enforces br_rollback_ready. Must run before the page changes are committed.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T02 — Replace the 'Hello world' page with a responsive personal landing page of placeholder content so visitors see a landing page about the customer (R2, R3, R4). (`t2`)

- **Files under test**: index.html
- **Components**: c_landing_page

### Acceptance criteria (must all hold)

- [ ] Open index.html in a browser and see a placeholder name heading and a short introduction instead of 'Hello world'
- [ ] Search index.html for form, input, script and external links to customer accounts and find none
- [ ] Read every text on the page and confirm each is clearly placeholder wording

### Authored scenarios

#### `as1` — Visitor sees the landing page, not Hello world

**Given**
- The new site is deployed at the same address as before
- The visitor is anonymous and uses a current desktop browser

**When**
- The visitor opens the site address over https://

**Then**
- [ ] The page shows a placeholder name heading and a short introduction
- [ ] The text 'Hello world' is not the page content
- [ ] The page title is no longer 'Portal Title'

> Covers R2 and the first success criterion.

#### `as2` — Page contains no interaction (negative twin)

**Given**
- The finished index.html and css/styles.css

**When**
- The files are searched for form, input, button, script, iframe, cookie and analytics references

**Then**
- [ ] No match is found
- [ ] Opening the page in a browser sets no cookies and makes no request to a third-party host

> Enforces br_read_only. A rendered check in the browser network panel complements the text search.

#### `as3` — Only placeholder text and no link to customer data

**Given**
- The finished index.html

**When**
- A reviewer reads every text and every link target

**Then**
- [ ] Every text is clearly placeholder wording such as 'Your Name Here'
- [ ] Every link is an in-page anchor to About, Highlights or Contact, or a mailto or URL on the reserved example.com domain
- [ ] No link points to the customer's accounts or real content

> Enforces br_placeholder_only. Assumed: the Contact section shows placeholder text only.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T03 — Give the page a deliberate, consistent and accessible look with layout, colour palette and typography for desktop and mobile (R1). (`t3`)

- **Files under test**: css/styles.css (new), index.html
- **Components**: c_site_styles

### Acceptance criteria (must all hold)

- [ ] Open the page on a desktop browser and see a consistent layout, colours and fonts across all sections, not unstyled text
- [ ] Narrow the window to phone width (or open on a phone) and see the text sections reflow with no horizontal scrolling
- [ ] Check body text and heading contrast with a contrast checker and see at least 4.5:1 for normal text (WCAG 2.2 AA)

### Authored scenarios

#### `as4` — Mobile layout reflows without horizontal scrolling

**Given**
- The deployed page
- A phone browser or a desktop window resized to 360 px wide

**When**
- The visitor scrolls through all sections

**Then**
- [ ] No horizontal scrollbar appears
- [ ] Text stays readable without zooming
- [ ] The top bar section links remain reachable

> Boundary twin: the same check at 1920 px wide shows a consistent layout with no stretched text lines.

#### `as5` — Contrast and keyboard focus meet WCAG 2.2 AA

**Given**
- The deployed page on desktop

**When**
- A reviewer checks body and heading colours with a contrast checker and tabs through the section links

**Then**
- [ ] Normal text contrast is at least 4.5:1
- [ ] Each focused link shows a visible focus ring
- [ ] At 200% text size no content is cut off or overlaps

> Enforces br_accessibility.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T04 — Add lightweight placeholder images so the page looks finished without using any of the customer's own content (R1, R3). (`t4`)

- **Files under test**: images/portrait-placeholder.jpg (new), images/banner-placeholder.jpg (new), index.html, css/styles.css
- **Components**: c_placeholder_images, c_landing_page

### Acceptance criteria (must all hold)

- [ ] Open the page and see both images displayed and none broken
- [ ] Check file sizes in images/ and see each under 200 KB
- [ ] Confirm every img tag has non-empty alt text and the images are generic placeholders, not photos of the customer
- [ ] Narrow the window to phone width and see both images scale down within the screen with no horizontal scrolling

### Authored scenarios

#### `as6` — Placeholder images load and have alt text

**Given**
- images/portrait-placeholder.jpg and images/banner-placeholder.jpg exist as new files

**When**
- The page is opened and the image files are listed

**Then**
- [ ] Both images display and none is broken
- [ ] Each file is under 200 KB
- [ ] Every img tag has non-empty alt text describing a generic placeholder

> Negative twin: temporarily renaming one image shows the alt text rather than a blank gap.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T05 — Write the rollout and rollback procedure and the backup statement with its recovery point, because production grade requires a documented way to deploy, return to 'Hello world' and recover the site files (R5, R6). (`t5`)

- **Files under test**: docs/rollout-rollback.md (new), README.md
- **Components**: c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Read docs/rollout-rollback.md and find numbered sections for rollout, manual page check, rollback to baseline-hello-world, and backup with the stated recovery point (last committed version)
- [ ] Read README.md and see a link to docs/rollout-rollback.md, with the existing deployment steps unchanged

### Authored scenarios

#### `as9` — Rollback rehearsal restores Hello world at the same address

**Given**
- The new site is deployed and active in the WebLogic Console

**When**
- The administrator redeploys the baseline-hello-world files through the Console following the README steps

**Then**
- [ ] The Console shows the deployment as active
- [ ] The site address shows 'Hello world'
- [ ] docs/runbook.md records the rehearsal date and result
- [ ] The restore takes about 1 hour or less (assumed target)

> Redeploying the new version afterwards must start cleanly with WEB-INF unchanged.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T06 — Write the short runbook and rehearse the way back to 'Hello world', because production grade requires proof that the previous version can be restored (R5, R6). (`t6`)

- **Files under test**: docs/runbook.md (new)
- **Components**: c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Read docs/runbook.md and find sections for deploy, rollback, restore, audit trail and administrator access
- [ ] Rehearse: deploy the new site, then redeploy the baseline-hello-world version through the Console, and see 'Hello world' served at the same address; the rehearsal date and result are noted in the document
- [ ] After redeploying the new version, confirm the site starts and WEB-INF/web.xml and WEB-INF/weblogic.xml are byte-identical to the tag

### Authored scenarios

#### `as10` — Site is served over HTTPS with no warning

**Given**
- The released site

**When**
- A person opens the site address in a current browser

**Then**
- [ ] The address uses https:// with a valid certificate and no warning
- [ ] A plain http:// request is refused or redirected to https://

> Enforces br_encrypted. Release is held until a person confirms.

#### `as11` — Outage alert reaches operations

**Given**
- The availability check is configured against the site address

**When**
- The page is made unavailable, or the check is pointed at a missing path

**Then**
- [ ] An alert reaches the operations contact within the stated interval
- [ ] The alert includes the site address and the failure time
- [ ] The alert clears when the page responds again

> Enforces br_outage_alert.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T07 — Set up an HTTP availability check with an alert to the operations contact, because production grade requires monitoring that alerts when the page stops responding (R6). (`t7`)

- **Files under test**: docs/monitoring.md (new)
- **Components**: c_availability_monitor

### Acceptance criteria (must all hold)

- [ ] Stop or block the page temporarily (or point the check at a missing path) and see an alert reach the operations contact within the stated interval
- [ ] Read docs/monitoring.md and find the alert contact, check interval and verification steps

### Authored scenarios

#### `as8` — WEB-INF stays byte-identical after the change

**Given**
- The release commit and the baseline-hello-world tag

**When**
- WEB-INF/web.xml and WEB-INF/weblogic.xml are compared between the two

**Then**
- [ ] Both files are byte-identical
- [ ] The WebLogic log shows the deployment starting with no errors

> Enforces br_keep_deployment. A deliberate edit would need the server administrator's recorded reason.

#### `as12` — Release is recorded in the audit trail

**Given**
- An administrator deploys the release through the WebLogic Console

**When**
- The repository history and the WebLogic server log are read

**Then**
- [ ] The repository history shows who changed index.html, css/styles.css and images/ and when
- [ ] The server log records the deployment event with its time
- [ ] The deployment record names the administrator account

> The audit trail is repository history plus the WebLogic log, as assumed in the plan.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T08 — Confirm encryption in transit, the security headers and the availability target, and record them with the alert response in the runbook, because production grade requires HTTPS and a stated availability target (R6). (`t8`)

- **Files under test**: docs/monitoring.md, docs/runbook.md
- **Components**: c_availability_monitor, c_weblogic_deployment

### Acceptance criteria (must all hold)

- [ ] Open the site address in a browser and see https:// with a valid certificate and no warning
- [ ] Inspect the response headers and see recorded which of the OWASP secure headers are present and who sets them
- [ ] Read docs/monitoring.md and find the availability target, and see it linked from docs/runbook.md alert-response section

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T09 — Release the finished site through the existing WebLogic Console steps and run the final manual check against every success criterion (R1-R6). (`t9`)

- **Files under test**: docs/runbook.md
- **Components**: c_landing_page, c_site_styles, c_placeholder_images, c_weblogic_deployment, c_availability_monitor

### Acceptance criteria (must all hold)

- [ ] Deploy following README steps in the WebLogic Console and see the new landing page at the same address, not 'Hello world'
- [ ] A person opens the page in a current desktop browser and a current mobile browser and sees correct layout in both
- [ ] Confirm the page has no sign-in, forms or other interaction and all text and images are placeholders
- [ ] Confirm WEB-INF folder is unchanged in the repository and the deployment starts without errors in the WebLogic log
- [ ] Confirm the monitoring check reports the site up after release

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## Sources

1. **[1]** README.md — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)
2. **[2]** index.html — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)
3. **[3]** WEB-INF/web.xml — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/web.xml#L1-L7)
4. **[4]** WEB-INF/weblogic.xml — [https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)
5. **[5]** Oracle WebLogic Server documentation — [https://docs.oracle.com/en/middleware/standalone/weblogic-server/](https://docs.oracle.com/en/middleware/standalone/weblogic-server/) *(page opened 2026-12-16)*
6. **[6]** MDN Web Docs: HTML and CSS — [https://developer.mozilla.org/en-US/docs/Learn_web_development](https://developer.mozilla.org/en-US/docs/Learn_web_development) *(page opened 2026-12-16)*
7. **[7]** W3C Web Content Accessibility Guidelines (WCAG) 2.2 — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-16)*
8. **[8]** OWASP Secure Headers Project — [https://owasp.org/www-project-secure-headers/](https://owasp.org/www-project-secure-headers/) *(page opened 2026-12-16)*
9. **[9]** web.dev Learn Performance — [https://web.dev/learn/performance](https://web.dev/learn/performance) *(page opened 2026-12-16)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

