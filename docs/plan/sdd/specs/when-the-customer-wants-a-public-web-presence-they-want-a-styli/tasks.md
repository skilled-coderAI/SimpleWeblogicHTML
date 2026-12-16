# Tasks

Ordered, atomic tasks. A downstream coding agent executes these top-to-bottom. Do not reorder without first re-validating dependencies.

## T01 — Capture the current 'Hello world' version as a tagged baseline so every later change has a proven way back (required by R6 production-grade rollback and R5 keep-deployment). (`t1`) [(2)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)[(4)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/WEB-INF/weblogic.xml#L1-L4)

- **Complexity**: S
- **Components**: c_weblogic_deployment

**Acceptance criteria:**

- [ ] List the repository tags and see baseline-hello-world pointing at the commit whose index.html contains only 'Hello world'
- [ ] Check out the tag and confirm WEB-INF/weblogic.xml still shows context-root '/'

## T02 — Replace the 'Hello world' page with a responsive personal landing page of placeholder content so visitors see a landing page about the customer (R2, R3, R4). (`t2`) [(2)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/index.html#L1-L6)[(6)](https://developer.mozilla.org/en-US/docs/Learn_web_development)

- **Complexity**: S
- **Files touched**: index.html
- **Depends on**: t1
- **Components**: c_landing_page

**Acceptance criteria:**

- [ ] Open index.html in a browser and see a placeholder name heading and a short introduction instead of 'Hello world'
- [ ] Search index.html for form, input, script and external links to customer accounts and find none
- [ ] Read every text on the page and confirm each is clearly placeholder wording

## T03 — Give the page a deliberate, consistent and accessible look with layout, colour palette and typography for desktop and mobile (R1). (`t3`) [(6)](https://developer.mozilla.org/en-US/docs/Learn_web_development)[(7)](https://www.w3.org/TR/WCAG22/)

- **Complexity**: S
- **Files touched**: css/styles.css (new), index.html
- **Depends on**: t2
- **Components**: c_site_styles

**Acceptance criteria:**

- [ ] Open the page on a desktop browser and see a consistent layout, colours and fonts across all sections, not unstyled text
- [ ] Narrow the window to phone width (or open on a phone) and see the text sections reflow with no horizontal scrolling
- [ ] Check body text and heading contrast with a contrast checker and see at least 4.5:1 for normal text (WCAG 2.2 AA)

## T04 — Add lightweight placeholder images so the page looks finished without using any of the customer's own content (R1, R3). (`t4`) [(9)](https://web.dev/learn/performance)

- **Complexity**: S
- **Files touched**: images/portrait-placeholder.jpg (new), images/banner-placeholder.jpg (new), index.html, css/styles.css
- **Depends on**: t3
- **Components**: c_placeholder_images, c_landing_page

**Acceptance criteria:**

- [ ] Open the page and see both images displayed and none broken
- [ ] Check file sizes in images/ and see each under 200 KB
- [ ] Confirm every img tag has non-empty alt text and the images are generic placeholders, not photos of the customer
- [ ] Narrow the window to phone width and see both images scale down within the screen with no horizontal scrolling

## T05 — Write the rollout and rollback procedure and the backup statement with its recovery point, because production grade requires a documented way to deploy, return to 'Hello world' and recover the site files (R5, R6). (`t5`) [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)[(5)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: S
- **Files touched**: docs/rollout-rollback.md (new), README.md
- **Depends on**: t4
- **Components**: c_weblogic_deployment

**Acceptance criteria:**

- [ ] Read docs/rollout-rollback.md and find numbered sections for rollout, manual page check, rollback to baseline-hello-world, and backup with the stated recovery point (last committed version)
- [ ] Read README.md and see a link to docs/rollout-rollback.md, with the existing deployment steps unchanged

## T06 — Write the short runbook and rehearse the way back to 'Hello world', because production grade requires proof that the previous version can be restored (R5, R6). (`t6`) [(5)](https://docs.oracle.com/en/middleware/standalone/weblogic-server/)

- **Complexity**: M
- **Files touched**: docs/runbook.md (new)
- **Depends on**: t5
- **Components**: c_weblogic_deployment

**Acceptance criteria:**

- [ ] Read docs/runbook.md and find sections for deploy, rollback, restore, audit trail and administrator access
- [ ] Rehearse: deploy the new site, then redeploy the baseline-hello-world version through the Console, and see 'Hello world' served at the same address; the rehearsal date and result are noted in the document
- [ ] After redeploying the new version, confirm the site starts and WEB-INF/web.xml and WEB-INF/weblogic.xml are byte-identical to the tag

## T07 — Set up an HTTP availability check with an alert to the operations contact, because production grade requires monitoring that alerts when the page stops responding (R6). (`t7`)

- **Complexity**: S
- **Files touched**: docs/monitoring.md (new)
- **Depends on**: t6
- **Components**: c_availability_monitor

**Acceptance criteria:**

- [ ] Stop or block the page temporarily (or point the check at a missing path) and see an alert reach the operations contact within the stated interval
- [ ] Read docs/monitoring.md and find the alert contact, check interval and verification steps

## T08 — Confirm encryption in transit, the security headers and the availability target, and record them with the alert response in the runbook, because production grade requires HTTPS and a stated availability target (R6). (`t8`) [(8)](https://owasp.org/www-project-secure-headers/)

- **Complexity**: S
- **Files touched**: docs/monitoring.md, docs/runbook.md
- **Depends on**: t7
- **Components**: c_availability_monitor, c_weblogic_deployment

**Acceptance criteria:**

- [ ] Open the site address in a browser and see https:// with a valid certificate and no warning
- [ ] Inspect the response headers and see recorded which of the OWASP secure headers are present and who sets them
- [ ] Read docs/monitoring.md and find the availability target, and see it linked from docs/runbook.md alert-response section

## T09 — Release the finished site through the existing WebLogic Console steps and run the final manual check against every success criterion (R1-R6). (`t9`) [(1)](https://github.com/cmoanz/SimpleWeblogicHTML/blob/08a3f6287947b4daa2b73d75d74de60364031576/README.md#L1-L30)

- **Complexity**: S
- **Files touched**: docs/runbook.md
- **Depends on**: t8
- **Components**: c_landing_page, c_site_styles, c_placeholder_images, c_weblogic_deployment, c_availability_monitor

**Acceptance criteria:**

- [ ] Deploy following README steps in the WebLogic Console and see the new landing page at the same address, not 'Hello world'
- [ ] A person opens the page in a current desktop browser and a current mobile browser and sees correct layout in both
- [ ] Confirm the page has no sign-in, forms or other interaction and all text and images are placeholders
- [ ] Confirm WEB-INF folder is unchanged in the repository and the deployment starts without errors in the WebLogic log
- [ ] Confirm the monitoring check reports the site up after release

