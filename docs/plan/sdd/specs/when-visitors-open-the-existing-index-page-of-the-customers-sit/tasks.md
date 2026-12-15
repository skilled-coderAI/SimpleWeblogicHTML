# Tasks

Ordered, atomic tasks. A downstream coding agent executes these top-to-bottom. Do not reorder without first re-validating dependencies.

## T01 — Record the current index page (content, links, look) as a before baseline so the restyle can be compared and nothing it offered is lost. (`t1`)

- **Complexity**: S
- **Files touched**: docs/index-baseline/checklist.md (new), docs/index-baseline/desktop.png (new), docs/index-baseline/phone.png (new)
- **Components**: c_index_page

**Acceptance criteria:**

- [ ] Open docs/index-baseline/checklist.md and see every visible link and content block of the current page listed, each with its target
- [ ] Open the two screenshots and see the current page at desktop and phone widths

## T02 — Add the fixed English greeting 'Hi, Good Morning!' in green text to the index page, delivering R2 and R3 as the thin slice with a contrast-safe shade. (`t2`) [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://developer.mozilla.org/en-US/docs/Web/CSS/color)

- **Complexity**: S
- **Files touched**: index page markup file (existing, name taken from the repository), index page stylesheet (existing, or new if none exists)
- **Depends on**: t1
- **Components**: c_index_page

**Acceptance criteria:**

- [ ] Open the index page and see the text 'Hi, Good Morning!' displayed, in green
- [ ] Run a contrast checker on the greeting colour against its background and see a ratio of 4.5:1 or higher
- [ ] Walk the t1 checklist and see every item still present and working

## T03 — Restyle the index page in place with plain CSS (colours, fonts, spacing, responsive layout) consistent with the site's brand, delivering R1. (`t3`) [(1)](https://www.w3.org/TR/WCAG22/)[(3)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout)

- **Complexity**: M
- **Files touched**: index page stylesheet (existing), index page markup file (existing, only for layout hooks), docs/index-baseline/desktop-after.png (new), docs/index-baseline/phone-after.png (new)
- **Depends on**: t2
- **Components**: c_index_page

**Acceptance criteria:**

- [ ] Compare before and after screenshots with the customer reviewer and obtain their agreement that the page looks more stylish
- [ ] Open the page at 1280 px and 375 px widths and see no overlapping or cut-off text
- [ ] Walk the t1 checklist and see every item still visible and working
- [ ] Re-run the contrast check on the greeting and see 4.5:1 or higher

## T04 — Confirm the publish path uses the existing sign-in and roles and writes an audit event per publish, because the production grade and staff publishing require it. (`t4`)

- **Complexity**: M
- **Files touched**: release pipeline definition (existing, name taken from the repository), docs/release/publish-access.md (new)
- **Depends on**: t3
- **Components**: c_page_release, c_sign_in

**Acceptance criteria:**

- [ ] Attempt a publish as an unauthorised user and see it refused
- [ ] Publish as an authorised user and find an audit event with who, what and when for that publish
- [ ] Search the repository and logs and find no secret in the page source

## T05 — Keep the previous index page version and prove a rollback works, since the request demands a tested way back. (`t5`)

- **Complexity**: M
- **Files touched**: release pipeline definition (existing), docs/release/rollback-rehearsal.md (new)
- **Depends on**: t4
- **Components**: c_page_release

**Acceptance criteria:**

- [ ] In staging publish the new page, run the rollback, and open the page to see the previous version served
- [ ] The rehearsal record states the time taken and is under the 4 h recovery target

## T06 — Add an availability check on the index page over TLS with an alert to the responsible team, to meet the 99.9% availability target. (`t6`)

- **Complexity**: S
- **Files touched**: monitoring configuration (existing, name taken from the repository)
- **Depends on**: t3
- **Components**: c_monitoring

**Acceptance criteria:**

- [ ] Force the staging page to fail to load and see an alert reach the responsible team
- [ ] Open the dashboard and see availability reported against 99.9%
- [ ] Request the page over plain HTTP and see it redirected to or refused in favour of HTTPS

## T07 — Confirm backups of the page content and configuration meet the 24 h recovery point and restore successfully, as the production grade requires. (`t7`)

- **Complexity**: S
- **Files touched**: docs/release/restore-test.md (new)
- **Depends on**: t4
- **Components**: c_page_release

**Acceptance criteria:**

- [ ] Restore the latest backup into staging and open the restored page to see the index page served
- [ ] The record shows the backup age is under 24 h and the backup is encrypted at rest

## T08 — Write the runbook for staged release and rollback so the operations team can return to the previous page unaided. (`t8`)

- **Complexity**: S
- **Files touched**: docs/runbooks/index-page-release.md (new)
- **Depends on**: t5, t6, t7
- **Components**: c_page_release, c_monitoring

**Acceptance criteria:**

- [ ] A person who did not write it follows the runbook in staging and returns the page to the previous version
- [ ] The runbook lists who is alerted and how to confirm recovery

## T09 — Release the restyled page in stages to real customers and verify the success criteria in production. (`t9`) [(1)](https://www.w3.org/TR/WCAG22/)

- **Complexity**: M
- **Files touched**: docs/release/release-record.md (new)
- **Depends on**: t8
- **Components**: c_page_release, c_index_page, c_monitoring

**Acceptance criteria:**

- [ ] Open the live page over HTTPS and see the green greeting and the restyled layout
- [ ] After the small share stage the availability check shows no failure before going to all visitors
- [ ] On a desktop and a phone open the live page and see no overlap and every t1 checklist item working
- [ ] Inspect the page source and see no secret and no personal data

