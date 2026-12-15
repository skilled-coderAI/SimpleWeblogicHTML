# UI Architecture & Business Logic Analysis

## 1. Frontend Stack

- **Framework**: Existing site's HTML and plain CSS (flexbox/grid), no new library. Material Design 3 is applied as design tokens (CSS custom properties such as --md-sys-color-primary) and the catalog's component patterns, hand-built in plain CSS because the stack adds no library. Library and version: none; if Material Web (@material/web) were ever adopted, its maintenance-mode status and the lack of Expressive on the web must be checked first.
- **State management**: None. The index page is static and the greeting is fixed text, so there is no client state, no API call and no stored visitor data.

**Design notes**: Design system: Material Design 3, baseline (not Expressive; the web has no Expressive support, and anything Expressive would be a custom build). Seed colour: a green, assumed #2E7D32 because the request asks for a green greeting and names no brand; if the existing site has a brand colour, the customer's brand takes precedence and the seed is changed to match. Scheme variant: TONAL_SPOT, contrast level 0 by default. Assumed: the Material 3 tokens are applied only to the existing index page, not site-wide. The greeting is shown in the 'primary' role on a 'surface' background, with a light and dark scheme. Contrast of the greeting against its background must be at least 4.5:1 (WCAG 2.2 SC 1.4.3). It is verified with a contrast checker on both schemes, and a darker green is chosen if it fails. Accessibility target: WCAG 2.2 AA. The greeting is text, not an image. Text scales to 200% without clipping. Touch targets are at least 48dp for every existing link and button (larger than the 24 CSS px that WCAG 2.2 asks for). Focus is visible on every existing control. Colour is not the only signal, so the greeting is read as text by assistive technology. The page language is set to English. Layout works right to left in principle, though the greeting is English only. Checks: keyboard-only pass, screen reader pass, 200% zoom, and phone and desktop widths with no overlap or cut-off. Type roles: display_small or headline_large for the greeting; the page's other text uses title, body and label roles. One font family for body, and the site's existing brand font may be kept for the greeting. Everything the index page offered before stays visible and working; the restyle changes appearance only. No login screen: sign-in is not part of this page. Staff publishing goes through the existing single sign-on and is outside the UI. The before and after comparison is agreed with the customer. Assumed: the existing page's content list is captured before the change so the 'nothing lost' check has a reference.

## 2. Screens

### `s_index` — Index page (`/`)

**Purpose**: Every visitor to the public entry page sees a greeting in green text and the page's existing content, restyled to look more stylish. There is no sign-in and no role difference: all visitors see the same page. Staff who publish changes do so through the existing single sign-on, outside this page.

**User flow**:

1. Visitor opens the index page over an encrypted connection.
2. The page shows the greeting 'Hi, Good Morning!' in green at the top, readable at 4.5:1 or better.
3. Visitor scrolls the restyled content; every item the page offered before is still visible.
4. Visitor selects an existing link or button; it works as it did before the change.
5. Visitor uses a phone or a desktop; the layout adapts with no text overlapping or cut off.
6. Error: if the page fails to load, the hosting's standard error response shows and monitoring alerts the responsible team (no new error screen is designed).
7. Empty: the page has no data-driven lists, so there is no empty state.
8. Forbidden: not applicable, as the page is public and has no restricted content.

**Components used**: c_greeting, c_content_card, c_action_button

**Entities**: e_page_version

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | `top_app_bar` | One column with 16dp margins. The top_app_bar (if the page already has a header) sits at the top, then the greeting in headline_large green text, then the existing content as stacked cards, then the existing links. Navigation_bar is used only if the page already has top-level destinations. |
| medium | `top_app_bar` | One column with 24dp margins. The greeting leads, and cards sit in two columns where the content allows. The content keeps a readable line length. |
| expanded | `navigation_rail` | 24dp margins. The greeting in display_small leads at the top of the content area, and cards sit in a grid of two or three columns below it. A navigation_rail appears only if the existing page already has top-level navigation; otherwise a top_app_bar is kept. |

#### Wireframe

**Compact (`compact`)**:

![Index page (compact) wireframe](wireframes/s_index-compact.svg)

- `column`: Index page, compact, one column with 16dp margins
  - `app_bar`: Top app bar (kept only if the page already has a header)
  - `card`: Greeting in green headline text *(component: `c_greeting`)*
    - `text`: Greeting message in green
  - `list`: Existing content, stacked cards
    - `list_item`: Content card 1 *(component: `c_content_card`)*
      - `text`: Existing content, restyled
    - `list_item`: Content card 2 *(component: `c_content_card`)*
      - `text`: Existing content, restyled
  - `row`: Existing links
    - `button`: Existing link or button *(component: `c_action_button`)*

**Expanded (`expanded`)**:

![Index page (expanded) wireframe](wireframes/s_index-expanded.svg)

- `row`: Index page, expanded, 24dp margins
  - `nav_rail`: Navigation rail (only if the page already has top-level navigation)
  - `column`: Content area with readable line length
    - `app_bar`: Top app bar (kept when there is no rail)
    - `card`: Greeting in green display_small text *(component: `c_greeting`)*
      - `text`: Greeting message in green
    - `grid`: Existing content in two or three columns
      - `card`: Content card 1 *(component: `c_content_card`)*
        - `text`: Existing content, restyled
      - `card`: Content card 2 *(component: `c_content_card`)*
        - `text`: Existing content, restyled
      - `card`: Content card 3 *(component: `c_content_card`)*
        - `text`: Existing content, restyled
    - `row`: Existing links
      - `button`: Existing link or button *(component: `c_action_button`)*

## 3. Shared Components

### `c_greeting` — Greeting message (text)

Shows the fixed English text 'Hi, Good Morning!' in the primary green role on the surface background, at 4.5:1 contrast or better in both schemes. It is plain text, set in the page language, with no personal data and no time-based change. Built from the catalog's card pattern only if it needs a container; if nothing fits, plain text in a type role, which differs from the catalog because the catalog has no text-only component.

**Material Design 3 component**: `card`

| Prop | Type | Required |
|---|---|---|
| `text` | `string` | true |

### `c_content_card` — Content card (container)

Holds each block of existing index page content in a filled or outlined card (surface_container_low, medium corners). It keeps the original text, links and images unchanged, with 200% text scaling and a readable line length. Images that carry meaning keep their text labels.

**Material Design 3 component**: `card`

| Prop | Type | Required |
|---|---|---|
| `title` | `string` | false |
| `body` | `string` | true |

### `c_action_button` — Existing link or button (action)

Restyles each existing action as a button (filled for the main action, text for others) with a target of at least 48dp, a visible focus state, a keyboard-reachable link and the same destination as before. Only one filled button per view.

**Material Design 3 component**: `button`

| Prop | Type | Required |
|---|---|---|
| `label` | `string` | true |
| `href` | `string` | true |
| `variant` | `string` | false |

## 4. Business Logic Analysis

The change is a presentation change to the existing index page: a restyle, a fixed greeting and green greeting text. The business rules protect readability, the page's existing behaviour, and safe release for production. There is no sign-in, role or data rule on the page itself, since it is public and collects nothing. Publishing rules reuse the existing single sign-on and audit trail.

### Business Rules

- **`r_contrast` — Greeting contrast** *(Block)*: When the greeting colour is chosen, then it must meet at least 4.5:1 contrast against its background in each colour scheme, or it must not be released. Nobody may override.
  - Entities: e_page_version
  - Triggered by: R3, Publish of a new index page version
- **`r_nothing_lost` — Existing content preserved** *(Block)*: When the restyled page is checked, then every item, link and action the index page offered before the change must still be visible and working, or it must not be released. Only the customer may waive an item, in writing.
  - Entities: e_page_version
  - Triggered by: R1, Publish of a new index page version
- **`r_responsive` — No overlap or cut-off** *(Block)*: When the page is viewed at phone and desktop widths and at 200% text size, then no text may overlap or be cut off, or the change must not be released. Nobody may override.
  - Entities: e_page_version
  - Triggered by: R1, Publish of a new index page version
- **`r_greeting_text` — Greeting wording** *(Warn)*: When the page is shown, then the greeting reads 'Hi, Good Morning!' unless the customer supplies other wording, and it is the same for every visitor at all times of day. Assumed: no time-of-day or name logic.
  - Entities: e_page_version
  - Triggered by: R2
- **`r_no_personal_data` — No secrets or personal data** *(Block)*: When the page or greeting is built, then it must hold no secrets and no personal data, and it must be served over an encrypted connection, or it must not be released. Nobody may override.
  - Entities: e_page_version
  - Triggered by: Publish of a new index page version
- **`r_authorised_publish` — Authorised publishing and audit** *(Block)*: When a change is published to the index page, then only a person authorised through the existing single sign-on and role-based access may publish it, and an audit event of who, what and when is recorded and cannot be edited. Nobody may override. Assumed: unchanged from the current arrangement.
  - Entities: e_audit_event, e_page_version
  - Triggered by: Publish of a new index page version
- **`r_rollback_ready` — Tested rollback before release** *(Block)*: When a release is planned, then a tested return to the previous index page version and a written runbook must exist, or the release must not start. The release owner may not override.
  - Entities: e_page_version
  - Triggered by: Staged release
- **`r_staged_release` — Staged release gate** *(Warn)*: When the new page is served to a small share of visitors, then the team should confirm availability and the checks before showing it to all visitors; going ahead without that confirmation needs a recorded reason.
  - Entities: e_page_version
  - Triggered by: Staged release
- **`r_availability_alert` — Availability alert** *(Info)*: When the index page stops loading, then an alert must reach the responsible team. Assumed target: 99.9% availability per month.
  - Triggered by: Monitoring check fails
### Workflows

#### `w_visit` — Visitor opens the index page

**Trigger**: A visitor opens the index page on a desktop or a phone.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Visitor | Opens the index page address. | The page loads over an encrypted connection. |
| 2 | Visitor | Reads the top of the page. | The greeting 'Hi, Good Morning!' shows in green text at readable contrast, above the restyled content. |
| 3 | Visitor | Selects an existing link or button. | It opens the same destination as before the change. |
| 4 | Visitor | Resizes the window or uses a phone. | The layout adapts and no text overlaps or is cut off. |

**Rules applied**: r_greeting_text, r_contrast, r_nothing_lost, r_responsive, r_no_personal_data

#### `w_publish` — Staff publish the restyled page in stages

**Trigger**: An authorised staff member decides to release the restyled index page with the greeting.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Staff member | Signs in with the company's single sign-on and starts a publish. | Access is granted only to authorised roles; otherwise the publish is refused with a reason. |
| 2 | Reviewer | Runs the contrast, phone and desktop, and nothing-lost checks, and compares before and after with the customer. | Each check shows pass or fail; any failed block rule stops the release with the reason shown. |
| 3 | Operations | Confirms the rollback was tested and the runbook is written. | The release is allowed to start only when both exist. |
| 4 | Staff member | Releases the page to a small share of visitors. | The new version is served to that share and an audit event of who, what and when is recorded. |
| 5 | Staff member | Confirms availability and releases to all visitors. | All visitors see the new page, and the page version shows as current. |

**Rules applied**: r_authorised_publish, r_contrast, r_nothing_lost, r_responsive, r_no_personal_data, r_rollback_ready, r_staged_release

#### `w_rollback` — Operations return to the previous index page

**Trigger**: The index page fails to load or a defect is found after release.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Monitoring | Detects the index page is not loading. | An alert reaches the responsible team. |
| 2 | Operations | Follows the written runbook to return to the previous page version. | The previous index page version is served again. |
| 3 | Operations | Opens the index page to check it. | The previous page loads and the availability check passes; an audit event records who returned it and when. |

**Rules applied**: r_rollback_ready, r_authorised_publish, r_availability_alert


## 5. Design System: Material Design 3

Every shared component above names the component it is built from, and every screen has a layout for each          window size class it supports. Build from these; do not invent components or token values.

### Theme

- **Source colour**: `#2E7D32`
- **Colour scheme**: both

#### Colour roles

| Role | Value |
|---|---|
| `primary` | #2E7D32 (light, approximate; generated from the seed, darken if the contrast check fails) |
| `on_primary` | #FFFFFF |
| `primary_container` | #B8F2B4 (approximate) |
| `on_primary_container` | #002106 (approximate) |
| `surface` | #F8FBF4 (approximate) |
| `on_surface` | #191D18 (approximate) |
| `on_surface_variant` | #414941 (approximate) |
| `surface_container_low` | #F2F5EC (approximate) |
| `outline_variant` | #C1C9BE (approximate) |

#### Type scale

| Role | Value |
|---|---|
| `display_small` | 36/44, weight 400, in rem (greeting on expanded sizes) |
| `headline_large` | 32/40, weight 400, in rem (greeting on compact sizes) |
| `title_medium` | 16/24, weight 500 |
| `body_large` | 16/24, weight 400 |
| `label_large` | 14/20, weight 500 |

#### Shape

| Role | Value |
|---|---|
| `medium` | 12px (cards) |
| `full` | pill (buttons) |
| `extra_small` | 4px |

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** MDN Web Docs: CSS color property — [https://developer.mozilla.org/en-US/docs/Web/CSS/color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) *(page opened 2026-12-15)*
3. **[3]** MDN Web Docs: CSS layout — [https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout) *(page opened 2026-12-15)*
4. **[4]** MDN Web Docs: Date.prototype.getHours() — [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getHours) *(page opened 2026-12-15)*

> **Note:** 4 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

