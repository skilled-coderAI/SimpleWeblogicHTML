# UI Architecture & Business Logic Analysis

## 1. Frontend Stack

- **Framework**: Not yet known: the existing site's language and framework are taken from the repository during exploration (R1) and kept. Presentation is CSS-based with named style values (design tokens). Assumed: no new framework is introduced.
- **State management**: None added. The refresh changes appearance only, so each page keeps the state handling it has. The review screens show data read-only from e_page_inventory and e_check_result. Assumed: they are served from the release record, not a new application.

**Design notes**: Library: Material Design 3 tokens defined as CSS custom properties (--md-sys-color-primary and so on). Components are built with Material Web (@material/web, 2.x) where the existing stack allows it. Risk: Material Web is in maintenance mode and has no Expressive support, so this is baseline M3, not Expressive. If the repository uses React, build the M3 tokens as a custom theme on Material UI and say so. Check the library's current version before committing. Seed colour: #1F5FA8 is a placeholder. Assumed: the existing brand colours, logo and name are kept, so the seed is replaced by the brand's primary colour found in the exploration. Scheme variant TONAL_SPOT (NEUTRAL if the site is dense), contrast level 0, light and dark schemes. Open question: no brand guide or mockup is known, so the design direction is shown on the design preview screen for the reviewer's approval. Accessibility: the pack says 48dp targets and WCAG 2.2 AA is the planning default, but the request chose WCAG 2.1 AA, so 2.1 AA is the target and the larger 48dp target is used. Text contrast is at least 4.5:1 and control contrast 3:1. Focus is visible and the keyboard works on every page. Colour is never the only signal. Text scales to 200%. Language is set per page. Icon-only controls have text labels. Layouts work right to left if the site is already localised. Check by keyboard, by screen reader and by automated scan, before release. Sign-in: no login screen is designed. Assumed: where the site already has sign-in, it keeps the customer's single sign-on and roles unchanged, and the refresh only restyles those pages. The two review screens are for the customer's reviewer and release owner and use the same single sign-on. Assumed: pages, content, links, behaviours and imagery subjects stay as they are. Navigation labels and structure come from the exploration, not invented here. Motion is short, and none is used when the system asks to reduce it. Assumed: EU-consumer reach is the customer's legal question (European Accessibility Act). Assumed: personal data is confirmed during exploration and handled under GDPR.

## 2. Screens

### `s_site_page` — Refreshed site page (`Every existing route found in the exploration, unchanged`)

**Purpose**: Site visitors (and signed-in users, where the site already has sign-in) read content and use the existing functions on pages with the refreshed look. This is one template applied to every page in e_page_inventory, not a new page. The reviewer sees the same pages through the preview screen. Roles already on the site keep their current access, and this design adds none.

**User flow**:

1. Visitor opens an existing page address and sees the same content and links in the refreshed look.
2. Visitor uses the navigation to reach another existing page; the destination is the same as before.
3. Visitor uses an existing function (for example a form or search) and sees the same result as before, in the new styling.
4. Where a function fails, the page shows the existing error behaviour in the new error styling, with an icon, text and a fix, not colour alone.
5. Where the page needs sign-in and the visitor has none, the existing sign-in redirect or access-denied behaviour applies, shown in the new look.
6. Where the session times out on a page that has sign-in, a warning appears, entered work is kept and the visitor returns to the same place.
7. Where a page has no content or an image fails to load, the page shows an empty state with a text alternative, and the layout does not break.

**Components used**: sc_top_bar, sc_nav_bar, sc_nav_rail, sc_content_card, sc_status_snackbar

**Entities**: e_page_inventory

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | `navigation_bar` | A top app bar holds the title, with the existing navigation items in a bottom navigation bar (3 to 5 items). Content is one column in cards with 16dp margins. |
| medium | `navigation_bar` | Same as compact with 24dp margins. Content is one column with a readable line length of about 40 to 60 characters. |
| expanded | `navigation_rail` | A navigation rail on the left holds the existing navigation items. Content sits to its right in a centred column or a two-column grid of cards, with 24dp margins. |
| large | `navigation_rail` | An expanded navigation rail. Content is limited to a readable width and not stretched to the edge, with an optional second pane for related content. |

#### Wireframe

**Compact (`compact`)**:

![Refreshed site page (compact) wireframe](wireframes/s_site_page-compact.svg)

- `column`: Site page, compact
  - `app_bar`: Page title *(component: `sc_top_bar`)*
  - `column`: Page content, one column
    - `card`: Content card: heading and text *(component: `sc_content_card`, entity: `e_page_inventory`)*
      - `text`: Page heading and body text
      - `image`: Page imagery with text alternative
    - `card`: Content card: existing function *(component: `sc_content_card`)*
      - `text`: Existing function label
      - `button`: Existing action
  - `snackbar`: Status message *(component: `sc_status_snackbar`)*
  - `nav_bar`: Existing navigation items (3 to 5) *(component: `sc_nav_bar`)*

**Expanded (`expanded`)**:

![Refreshed site page (expanded) wireframe](wireframes/s_site_page-expanded.svg)

- `row`: Site page, expanded
  - `nav_rail`: Existing navigation items *(component: `sc_nav_rail`)*
  - `column`: Main area, 24dp margins
    - `app_bar`: Page title *(component: `sc_top_bar`)*
    - `grid`: Two-column grid of cards
      - `card`: Content card: heading and text *(component: `sc_content_card`, entity: `e_page_inventory`)*
        - `text`: Page heading and body text
        - `image`: Page imagery with text alternative
      - `card`: Content card: existing function *(component: `sc_content_card`)*
        - `text`: Existing function label
        - `button`: Existing action
    - `snackbar`: Status message *(component: `sc_status_snackbar`)*

### `s_design_preview` — Design preview for approval (`/review/design (assumed: a review-only address, not part of the public site)`)

**Purpose**: The customer's reviewer wants to see the new colours, typography, layout and imagery on every page from the exploration and approve or reject the look. Release owners have view-only access. Visitors and other roles have none.

**User flow**:

1. Reviewer opens the preview and sees the list of pages from the exploration, each with a before and after view.
2. Reviewer opens one page and compares the old and new look at compact and expanded widths.
3. Reviewer sees the colour, type and shape samples, with their contrast results.
4. Reviewer chooses Approve or Request changes; a dialog asks for confirmation and a reason for Request changes.
5. After confirming, a snackbar shows the decision, and the decision, who and when go into the audit record (e_audit_event).
6. If no pages are listed yet, the screen says the exploration is not finished and offers no approval.
7. If the preview fails to load, an error with a retry is shown, and approval stays off.
8. Forbidden: a user without the reviewer or release-owner role sees an access-denied message and no content.

**Components used**: sc_top_bar, sc_nav_bar, sc_nav_rail, sc_content_card, sc_approve_dialog, sc_status_snackbar

**Entities**: e_page_inventory, e_check_result, e_audit_event

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | `top_app_bar` | One column: a page list, then the selected page's before/after tabs, then the approval buttons at the bottom. |
| expanded | `navigation_rail` | List and detail: the page list on the left, and before/after views side by side on the right, with the approval buttons below. |

#### Wireframe

**Compact (`compact`)**:

![Design preview for approval (compact) wireframe](wireframes/s_design_preview-compact.svg)

- `column`: Design preview, compact
  - `app_bar`: Design preview *(component: `sc_top_bar`)*
  - `list`: Page list from exploration *(entity: `e_page_inventory`)*
    - `list_item`: Page name and route (selected)
    - `list_item`: Page name and route
  - `tabs`: Before / After
    - `card`: Selected page, before or after view *(component: `sc_content_card`)*
      - `image`: Page preview with text alternative
  - `row`: Approval buttons
    - `button`: Approve
    - `button`: Reject
  - `dialog`: Confirm decision, with reason for rejection *(component: `sc_approve_dialog`, entity: `e_release`)*
    - `text_field`: Reason
    - `button`: Confirm
    - `button`: Cancel
  - `snackbar`: Decision recorded *(component: `sc_status_snackbar`)*

**Expanded (`expanded`)**:

![Design preview for approval (expanded) wireframe](wireframes/s_design_preview-expanded.svg)

- `row`: Design preview, expanded
  - `nav_rail`: Review navigation *(component: `sc_nav_rail`)*
  - `column`: Preview area
    - `app_bar`: Design preview *(component: `sc_top_bar`)*
    - `row`: List and detail
      - `list`: Page list from exploration *(entity: `e_page_inventory`)*
        - `list_item`: Page name and route (selected)
        - `list_item`: Page name and route
      - `row`: Before and after side by side
        - `card`: Before *(component: `sc_content_card`)*
          - `image`: Current page with text alternative
        - `card`: After *(component: `sc_content_card`)*
          - `image`: Refreshed page with text alternative
    - `row`: Approval buttons
      - `button`: Approve
      - `button`: Reject
    - `dialog`: Confirm decision, with reason for rejection *(component: `sc_approve_dialog`, entity: `e_release`)*
      - `text_field`: Reason
      - `button`: Confirm
      - `button`: Cancel
    - `snackbar`: Decision recorded *(component: `sc_status_snackbar`)*

### `s_check_report` — Page and check report (`/review/checks (assumed: a review-only address)`)

**Purpose**: The customer's reviewer wants to confirm that the written summary of the existing site matches the site they know. The release owner wants to see that every page, function and link still works, on the stated browsers and screen sizes, before release. Visitors have no access.

**User flow**:

1. User opens the report and sees every page from e_page_inventory with its content, behaviours and links.
2. Each row shows the latest check result (pass or fail) and the browser and screen size, as text and an icon.
3. User filters by failed checks, browser or screen size, and the table sorts and pages.
4. User opens a failed row to see what failed and the details, and nothing can be edited.
5. Reviewer marks the summary as matching or notes a difference, and the note is recorded in e_audit_event.
6. If there are no check results yet, the screen says checks have not run, and release stays blocked.
7. If loading fails, an error with a retry is shown.
8. Forbidden: a visitor or other role sees an access-denied message.

**Components used**: sc_top_bar, sc_nav_bar, sc_nav_rail, sc_check_table, sc_status_snackbar

**Entities**: e_page_inventory, e_check_result, e_release, e_audit_event

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | `navigation_bar` | The report is a list of cards, one per page, with a status icon and text. Filters are in a bottom sheet. |
| expanded | `navigation_rail` | A dense table with sortable column headers and a filter chip row above it. A side sheet shows details of the selected row. |

#### Wireframe

**Compact (`compact`)**:

![Page and check report (compact) wireframe](wireframes/s_check_report-compact.svg)

- `column`: Check report, compact
  - `app_bar`: Page and check report *(component: `sc_top_bar`)*
  - `button`: Filters (opens bottom sheet)
  - `list`: One card per page *(component: `sc_check_table`, entity: `e_check_result`)*
    - `card`: Page, status icon and status text *(component: `sc_content_card`)*
      - `text`: Route and result text
    - `card`: Page, status icon and status text *(component: `sc_content_card`)*
      - `text`: Route and result text
  - `snackbar`: Report loaded or failed *(component: `sc_status_snackbar`)*
  - `nav_bar`: Review navigation *(component: `sc_nav_bar`)*

**Expanded (`expanded`)**:

![Page and check report (expanded) wireframe](wireframes/s_check_report-expanded.svg)

- `row`: Check report, expanded
  - `nav_rail`: Review navigation *(component: `sc_nav_rail`)*
  - `column`: Report area
    - `app_bar`: Page and check report *(component: `sc_top_bar`)*
    - `row`: Filter chips
      - `chip`: Status
      - `chip`: Browser
      - `chip`: Screen size
    - `row`: Table and details
      - `table`: Sortable check results: page, function, links, browser, size, status *(component: `sc_check_table`, entity: `e_check_result`)*
      - `card`: Side sheet: selected row details *(entity: `e_check_result`)*
        - `text`: Check details and result
    - `snackbar`: Report loaded or failed *(component: `sc_status_snackbar`)*

## 3. Shared Components

### `sc_top_bar` — Top bar (navigation)

Shows the page title and the screen-level actions. The sticky bar must not cover the focused element. Icon-only actions have text labels. It keeps the existing brand logo and name.

**Material Design 3 component**: `top_app_bar`

| Prop | Type | Required |
|---|---|---|
| `title` | `string` | true |
| `actions` | `list` | false |

### `sc_nav_bar` — Bottom navigation (navigation)

Shows the existing top-level destinations (3 to 5) on compact and medium windows. Marks the current page with an icon and text, and has a visible focus state.

**Material Design 3 component**: `navigation_bar`

| Prop | Type | Required |
|---|---|---|
| `items` | `list` | true |
| `current` | `string` | true |

### `sc_nav_rail` — Side navigation (navigation)

Shows the same destinations as the bottom navigation on expanded and larger windows. The destinations and their order are not changed by the refresh. If the site has more than seven, the closest fit is used and this is noted here.

**Material Design 3 component**: `navigation_rail`

| Prop | Type | Required |
|---|---|---|
| `items` | `list` | true |
| `current` | `string` | true |

### `sc_content_card` — Content card (container)

Holds one subject of existing content and its actions. It uses a surface container colour, not a shadow, for hierarchy. Heading levels stay in order.

**Material Design 3 component**: `card`

| Prop | Type | Required |
|---|---|---|
| `heading` | `string` | true |
| `variant` | `string` | false |

### `sc_check_table` — Check results list (data)

Shows pages and check results as rows with a text and icon status, not colour alone. It has header cells for assistive technology, sorting and paging. The closest catalog fit is list. For a dense table on wide windows, the library's data-grid is used with the same tokens, and this differs from the catalog.

**Material Design 3 component**: `list`

| Prop | Type | Required |
|---|---|---|
| `rows` | `list` | true |
| `filter` | `string` | false |

### `sc_approve_dialog` — Decision dialog (overlay)

Confirms Approve or Request changes before it is recorded (rules r_approval_before_release and r_changes_recorded). It holds focus and returns it, and announces the result.

**Material Design 3 component**: `dialog`

| Prop | Type | Required |
|---|---|---|
| `decision` | `string` | true |
| `reason` | `string` | false |

### `sc_status_snackbar` — Status message (feedback)

Gives a short result message that is announced to screen readers and does not block. Errors also have an icon and a fix.

**Material Design 3 component**: `snackbar`

| Prop | Type | Required |
|---|---|---|
| `message` | `string` | true |
| `kind` | `string` | false |

## 4. Business Logic Analysis

Only the look of the existing site changes. The rules protect what must not change (pages, content, links, behaviours, sign-in and roles, audit trail), what the customer must approve (the new look), and what must be proven before release (checks, rollback, monitoring, restore). Severity follows reversibility, harm and the request's words. No rule adds a feature to the site.

### Business Rules

- **`r_content_preserved` — Existing content and links preserved** *(Block)*: When a page or link that exists in e_page_inventory is missing or different after the refresh, then the release is blocked unless the customer's reviewer chose that change; nobody else may override.
  - Entities: e_page_inventory, e_check_result
  - Triggered by: regression check run, release request
- **`r_functions_work` — Every page and function works** *(Block)*: When any page or function from the exploration fails its check, then the release is blocked until it passes; the release owner may not override.
  - Entities: e_check_result, e_release
  - Triggered by: regression check run, release request
- **`r_contrast_wcag` — Accessible contrast and focus** *(Block)*: When a page has text under 4.5:1 contrast, controls under 3:1, no visible focus or no keyboard access, then it fails the WCAG 2.1 AA check and the release is blocked; nobody may override.
  - Entities: e_check_result
  - Triggered by: accessibility check, release request
- **`r_approval_before_release` — Reviewer approves the look** *(Block)*: When the customer's reviewer has not approved the new look, then the release to the live site is blocked; only the reviewer's approval lifts it.
  - Entities: e_release, e_audit_event
  - Triggered by: release request
- **`r_signin_unchanged` — Sign-in and roles unchanged** *(Block)*: When a page has sign-in, roles or an audit trail on the existing site, then the refreshed page must keep the same single sign-on, access and audit behaviour; any difference blocks release, and nobody may override.
  - Entities: e_check_result, e_audit_event
  - Triggered by: regression check run, release request
- **`r_rollback_proven` — Rollback demonstrated before go-live** *(Block)*: When a rollback to the previous version has not been demonstrated once, then go-live is blocked; the customer's named approver is the only one who may override, with a recorded reason.
  - Entities: e_release, e_audit_event
  - Triggered by: go-live request
- **`r_review_access` — Review screens limited by role** *(Block)*: When a user is not the reviewer or release owner, then the preview and report screens show access-denied and no data. Assumed: both roles come from the customer's single sign-on.
  - Entities: e_check_result, e_release
  - Triggered by: opening a review screen
- **`r_browser_list` — Stated browsers and screen sizes** *(Warn)*: When a stated browser or screen size has no check result, then show a warning on the report and ask for confirmation before release. Assumed: the customer or Teksplan states the list.
  - Entities: e_check_result
  - Triggered by: opening the report, release request
- **`r_performance` — Page speed not worse** *(Warn)*: When a page's Core Web Vitals after the refresh are worse than before, then show a warning and ask the release owner to confirm before release.
  - Entities: e_check_result
  - Triggered by: regression check run
- **`r_changes_recorded` — Decisions and changes recorded** *(Info)*: When a decision, release or rollback happens, then who, what and when are recorded in e_audit_event, and records cannot be edited.
  - Entities: e_audit_event, e_release
  - Triggered by: approval decision, release, rollback
### Workflows

#### `w_confirm_summary` — Confirm the site summary

**Trigger**: The exploration of the repository is finished and the written summary is ready.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Reviewer | Opens the page and check report. | Every page, its content, behaviours and links from e_page_inventory are listed (r_review_access). |
| 2 | Reviewer | Compares the list to the site they know and marks it as matching or notes a difference. | The decision is saved with who and when in e_audit_event (r_changes_recorded). |
| 3 | Reviewer | Reopens the report. | The report shows the summary as confirmed or lists the noted differences for correction. |

**Rules applied**: r_review_access, r_changes_recorded

#### `w_approve_look` — Approve the new look

**Trigger**: The refreshed pages are ready for review.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Reviewer | Opens the design preview and chooses a page. | Before and after views are shown at compact and expanded widths. |
| 2 | Reviewer | Chooses Approve, or Request changes with a reason, and confirms in the dialog. | The decision is saved in e_audit_event (r_changes_recorded). |
| 3 | Release owner | Opens the release. | The release shows Approved, with who and when; if the look was not approved, release shows as blocked (r_approval_before_release). |

**Rules applied**: r_approval_before_release, r_changes_recorded, r_contrast_wcag

#### `w_release_checks` — Check before release

**Trigger**: The release owner asks for a release.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Release owner | Starts the regression and accessibility checks on the stated browsers and screen sizes. | Results appear per page in the report. |
| 2 | System | Applies the rules to the results. | The release is blocked with the reason if content, links, functions, contrast or sign-in checks fail (r_content_preserved, r_functions_work, r_contrast_wcag, r_signin_unchanged); warnings show for browsers and page speed. |
| 3 | Release owner | Confirms any warnings once all blocking checks pass. | The release shows Ready for go-live. |

**Rules applied**: r_content_preserved, r_functions_work, r_contrast_wcag, r_signin_unchanged, r_browser_list, r_performance

#### `w_go_live` — Go live with rollback proven

**Trigger**: The release is ready and approved.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Release owner | Demonstrates a rollback to the previous version once. | The rollback is recorded in e_release and e_audit_event. |
| 2 | Release owner | Requests go-live. | Go-live is refused with the reason if approval or the rollback is missing (r_approval_before_release, r_rollback_proven). |
| 3 | Visitor | Opens any existing page on the live site. | The page appears in the refreshed look with the same content and links as before. |

**Rules applied**: r_approval_before_release, r_rollback_proven, r_changes_recorded

#### `w_visitor_use` — Visitor uses the refreshed site

**Trigger**: A visitor opens the live site.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Visitor | Opens a page and uses the navigation. | The same destinations as before open, in the refreshed look. |
| 2 | Visitor | Uses an existing function. | The function gives the same result as before. |
| 3 | Visitor | Opens a page that needs sign-in without being signed in. | The existing sign-in or access-denied behaviour applies, in the new look (r_signin_unchanged). |

**Rules applied**: r_signin_unchanged, r_content_preserved


## 5. Design System: Material Design 3

Every shared component above names the component it is built from, and every screen has a layout for each          window size class it supports. Build from these; do not invent components or token values.

### Theme

- **Source colour**: `#1F5FA8`
- **Colour scheme**: both

#### Colour roles

| Role | Value |
|---|---|
| `primary` | #1F5FA8 (placeholder, replaced by the brand primary) |
| `on_primary` | #FFFFFF |
| `primary_container` | #D6E3FF |
| `on_primary_container` | #001B3E |
| `secondary` | #555F71 |
| `on_secondary` | #FFFFFF |
| `error` | #BA1A1A |
| `on_error` | #FFFFFF |
| `error_container` | #FFDAD6 |
| `on_error_container` | #410002 |
| `surface` | #FAF9FD |
| `on_surface` | #1A1B1F |
| `on_surface_variant` | #44474E |
| `surface_container_low` | #F4F3F7 |
| `surface_container_highest` | #E3E2E6 |
| `outline` | #74777F |
| `outline_variant` | #C4C6D0 |
| `inverse_surface` | #2F3033 |
| `inverse_on_surface` | #F1F0F4 |

#### Type scale

| Role | Value |
|---|---|
| `headline_medium` | brand font (existing), 1.75rem, weight 400 |
| `title_large` | brand font, 1.375rem, weight 400 |
| `title_medium` | plain font, 1rem, weight 500 |
| `body_large` | plain font, 1rem, weight 400 |
| `body_medium` | plain font, 0.875rem, weight 400 |
| `label_large` | plain font, 0.875rem, weight 500 |

#### Shape

| Role | Value |
|---|---|
| `extra_small` | 4px |
| `small` | 8px |
| `medium` | 12px |
| `extra_large` | 28px |
| `full` | pill (9999px) |

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** web.dev Learn: Responsive design — [https://web.dev/learn/design](https://web.dev/learn/design) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS — [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) *(page opened 2026-12-15)*
4. **[4]** web.dev: Core Web Vitals — [https://web.dev/articles/vitals](https://web.dev/articles/vitals) *(page opened 2026-12-15)*
5. **[5]** W3C Design Tokens Community Group — [https://www.w3.org/community/design-tokens/](https://www.w3.org/community/design-tokens/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

