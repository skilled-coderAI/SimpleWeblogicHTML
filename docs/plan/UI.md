# UI Architecture & Business Logic Analysis

## 1. Frontend Stack

- **Framework**: Plain HTML, CSS and JavaScript in the existing index.html (no framework, no build step). The Material 3 tokens are written as CSS custom properties (--md-sys-color-primary and so on) and used for all styles. A native select element is used for the dropdown.
- **State management**: No state library. The selected country lives in one variable in the page and is written to a status element when the select changes. It is not saved, sent or remembered. Reloading the page returns to the 'Select a country' prompt.

**Design notes**: Library: no framework. Material 3 is applied as a custom theme over CSS custom properties, not as a component library. @material/web is in maintenance mode and has no Expressive support, so it is not added; the native select is styled to follow the Material 3 outlined text field. This is baseline Material 3, not Expressive. Seed colour #1B5E91, scheme variant NEUTRAL, contrast level 0 (standard), light and dark schemes generated from the seed; the dark scheme follows the visitor's system setting. Assumed: a restrained blue seed because the request names no brand; the customer can replace it, and the roles are regenerated from the new seed. Accessibility target: WCAG 2.2 AA. (1) Perceivable: text contrast at least 4.5 to 1 and control borders at least 3 to 1, using paired roles (on_surface on surface, outline for the select border). The selected country is shown as text, not by colour alone. The layout works at 200% text size. (2) Operable: the select works by keyboard alone with a visible focus ring, focus is not hidden by any bar, and the touch target is at least 48 by 48 dp (larger than the WCAG 24 px minimum). (3) Understandable: the page language is set to English, the select has a visible label that stays in view (never a placeholder alone), and the first option is the prompt 'Select a country'. (4) Robust: the native select gives name, role and value to assistive technology, and the selected country sits in a polite live region, so a screen reader announces it. Checks before release: keyboard only, one screen reader on desktop and one on mobile, and a contrast scan. The countries of the world are listed by common English names in alphabetical order, as a fixed list inside index.html (the customer gave no list). Assumed: the European Accessibility Act probably does not reach a page with no commerce; recorded as a question for the customer. Assumed: no motion beyond a short fade of the selection result, which is turned off when the visitor asks the system to reduce motion. Assumed: the page works in current desktop and mobile browsers. Icons: Material Symbols outlined, one only, if used: 'public' (globe, decorative, hidden from assistive technology). Check the current browser support of any CSS feature used before release. Existing WEB-INF descriptors are not changed.

## 2. Screens

### `s_country_page` — Country page (`/`)

**Purpose**: All visitors (public, no roles, no sign-in) open the existing index page and want to choose a country and see their choice. The restyled page has a heading, a short supporting line, a country dropdown centred horizontally and vertically, and the selected country shown below it. There is no other screen and no login. Staff who deploy the site do not use this screen differently from visitors.

**User flow**:

1. The visitor opens the page at its current address; the restyled page shows a heading, the labelled dropdown in the centre of the window and the prompt 'Select a country'. The selected-country area shows 'No country selected yet'.
2. The visitor opens the dropdown with a click, a tap, or the keyboard (Tab to focus it, then Enter, Space or the arrow keys); the alphabetical list of country names opens.
3. The visitor picks one country name; the dropdown closes and shows that name.
4. The page shows 'Selected country: <name>' straight away, and a screen reader announces it.
5. The visitor picks a different country; the page shows the new country and no longer shows the previous one.
6. Edge: the visitor reloads the page; the dropdown returns to the prompt and the display to 'No country selected yet' because nothing is saved.
7. Edge: the window is narrow (a phone) or text is enlarged to 200%; the dropdown stays centred, the label stays visible and nothing is clipped.
8. Error: if scripts are blocked or fail, the page still shows the label and the native dropdown, and a note 'The selected country cannot be shown on this page without JavaScript' appears in place of the display.
9. Forbidden: not applicable, there are no roles or restricted content; a visitor cannot reach anything else on the site from this page.

**Components used**: c_page_shell, c_country_select, c_selected_country_display

**Entities**: e_country_option, e_selected_country

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | — | One pane with 16dp margins and no navigation, because there is only one page. The heading sits at the top; the card holding the label and dropdown is centred horizontally and vertically in the window and spans the width minus margins; the selected country shows directly below the dropdown inside the same card. |
| expanded | — | One pane with 24dp margins and no navigation. The card holding the label and dropdown is centred horizontally and vertically, with a readable maximum width of about 480dp; the selected country shows below the dropdown in the same card. The background uses a quiet surface fill so the card stands out. |

#### Wireframe

**Compact (`compact`)**:

![Country page (compact) wireframe](wireframes/s_country_page-compact.svg)

- `column`: Country page, compact, one pane, 16dp margins, no navigation
  - `text`: Heading
  - `text`: Short supporting line
  - `card`: Page shell, centred horizontally and vertically *(component: `c_page_shell`)*
    - `text`: Country label
    - `text_field`: Country dropdown, choose a country *(component: `c_country_select`, entity: `e_country_option`)*
    - `text`: Selected country shown below the dropdown, announced to screen readers; empty prompt until a choice is made *(component: `c_selected_country_display`, entity: `e_selected_country`)*

**Expanded (`expanded`)**:

![Country page (expanded) wireframe](wireframes/s_country_page-expanded.svg)

- `row`: Country page, expanded, one pane, 24dp margins, no navigation
  - `column`: Quiet surface background, content centred, maximum width about 480dp
    - `text`: Heading
    - `text`: Short supporting line
    - `card`: Page shell, centred horizontally and vertically *(component: `c_page_shell`)*
      - `text`: Country label
      - `text_field`: Country dropdown, choose a country *(component: `c_country_select`, entity: `e_country_option`)*
      - `text`: Selected country shown below the dropdown, announced to screen readers; empty prompt until a choice is made *(component: `c_selected_country_display`, entity: `e_selected_country`)*

## 3. Shared Components

### `c_page_shell` — Page shell (layout)

Gives the page its styled background, the heading and the centred card (filled card using surface_container_highest, shape medium) that holds the dropdown and the result. Keeps the content centred horizontally and vertically at compact and expanded sizes, and has a main landmark and one level-one heading. Difference from the catalog: it is a full-page container, not a small card.

**Material Design 3 component**: `card`

| Prop | Type | Required |
|---|---|---|
| `heading` | `string` | true |
| `supporting_text` | `string` | false |

### `c_country_select` — Country select (input)

A native select styled like an outlined text field (outline border, extra_small corners, 56dp high, label that stays visible). Holds the fixed alphabetical country list from e_country_option and starts on the prompt 'Select a country'. The label is tied to the control; the focus ring is visible; the target is at least 48dp. Difference from the catalog: it is a native select, not a text input with a menu.

**Material Design 3 component**: `text_field`

| Prop | Type | Required |
|---|---|---|
| `label` | `string` | true |
| `options` | `string[]` | true |
| `prompt` | `string` | true |
| `on_change` | `function` | true |

### `c_selected_country_display` — Selected country display (output)

Shows 'Selected country: <name>' or 'No country selected yet' as text in a polite live region (role status), so a screen reader announces each change. It replaces the previous value and is shown inline under the dropdown, not as a timed message, so nothing disappears. Uses on_surface text on surface_container_low with an icon-free text label. Difference from the catalog: it stays on the page and does not time out like a snackbar.

**Material Design 3 component**: `snackbar`

| Prop | Type | Required |
|---|---|---|
| `country_name` | `string` | false |
| `empty_text` | `string` | true |

## 4. Business Logic Analysis

The page has one task: a visitor picks a country and the page shows it. The data is a fixed list inside index.html and the choice stays in the browser. There are no roles, no sign-in, no server calls and no stored data. The baseline controls (single sign-on, roles and audit for the people who deploy, encryption, backup, monitoring) belong to the customer's WebLogic server and deployment process, not to the page; they appear here as rules only where they limit what the change may do.

### Business Rules

- **`r_one_country_shown` — Only the latest country is shown** *(Info)*: When the visitor picks a country, then the page shows that country and no longer shows any previously chosen country.
  - Entities: e_selected_country
  - Triggered by: c_country_select
- **`r_no_storage` — The choice is not stored** *(Block)*: When a country is picked, then the page keeps it in the browser only and must not save it, send it to a server or restore it after a reload.
  - Entities: e_selected_country
  - Triggered by: c_country_select
- **`r_start_empty` — Start with no country** *(Info)*: When the page opens or reloads, then the dropdown shows the prompt 'Select a country' and the display shows 'No country selected yet'. Assumed: chosen by Teksplan.
  - Entities: e_country_option, e_selected_country
  - Triggered by: c_country_select, c_selected_country_display
- **`r_prompt_not_a_country` — The prompt is not a country** *(Warn)*: When the prompt option is the current value, then the page shows no selected country and the prompt is not offered as a country name.
  - Entities: e_country_option
  - Triggered by: c_country_select
- **`r_descriptors_unchanged` — Deployment descriptors keep their behaviour** *(Block)*: When the page is changed and deployed, then WEB-INF/web.xml and WEB-INF/weblogic.xml must keep their behaviour and the page must still open at its current address. Nobody may override this within this change; a descriptor change needs a separate request. Assumed: the descriptor text was not seen.
  - Triggered by: c_page_shell
- **`r_accessible` — Accessible to keyboard and screen reader** *(Block)*: When the page is released, then the dropdown must work by keyboard alone, have a visible label and focus, and the selected country must be in a live region; a release without a passed accessibility check is stopped, and the release owner may override only with a written reason.
  - Entities: e_selected_country
  - Triggered by: c_country_select, c_selected_country_display
- **`r_release_pass` — Named test pass before release** *(Block)*: When a release is prepared, then a named test pass of the dropdown and the display of the selected country, on desktop and phone-sized screens, must be recorded before deployment; the release owner may override only with a written reason. Assumed: the repository has no automated tests.
  - Entities: e_selected_country
  - Triggered by: c_page_shell
- **`r_change_audit` — Deployment changes are audited** *(Warn)*: When an administrator deploys or rolls back the page, then the customer's WebLogic and deployment process records who did it and when. Assumed: provided by the customer, not by the page.
  - Entities: e_audit_event
  - Triggered by: c_page_shell
### Workflows

#### `w_select_country` — Visitor selects a country

**Trigger**: A visitor opens the page and wants to choose a country.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Visitor | Opens the page at its current address. | The restyled page shows the centred dropdown on the prompt 'Select a country' and 'No country selected yet' (rule r_start_empty). |
| 2 | Visitor | Opens the dropdown by click, tap or keyboard. | The alphabetical list of country names is shown. |
| 3 | Visitor | Picks one country name. | The dropdown shows the name and the page shows 'Selected country: <name>' straight away; a screen reader announces it (rules r_one_country_shown, r_accessible). |
| 4 | Nobody (system) | Keeps the choice in the browser only. | Nothing is saved or sent; a reload returns to the prompt (rule r_no_storage). |

**Rules applied**: r_start_empty, r_one_country_shown, r_no_storage, r_accessible

#### `w_change_country` — Visitor changes the country

**Trigger**: A visitor who has already picked a country picks a different one.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Visitor | Opens the dropdown again and picks another country. | The dropdown shows the new name. |
| 2 | Visitor | Reads the page. | The page shows only the new country and no longer shows the previous one (rule r_one_country_shown). |

**Rules applied**: r_one_country_shown

#### `w_release_and_rollback` — Administrator releases and rolls back the page

**Trigger**: A WebLogic administrator prepares the restyled page for release.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Tester | Runs the named test pass for the dropdown, the display, keyboard use and screen reader on desktop and phone sizes. | The pass result is recorded; release stops if a check fails (rules r_release_pass, r_accessible). |
| 2 | WebLogic administrator | Deploys the tagged version by the documented steps. | The page opens at its current address with the new look, the descriptors behave as before and the deployment is audited (rules r_descriptors_unchanged, r_change_audit). |
| 3 | WebLogic administrator | If the page fails, redeploys the earlier tagged version. | The previous 'Hello world' page is served at the same address and the rollback is audited (rule r_change_audit). |

**Rules applied**: r_release_pass, r_accessible, r_descriptors_unchanged, r_change_audit


## 5. Design System: Material Design 3

Every shared component above names the component it is built from, and every screen has a layout for each          window size class it supports. Build from these; do not invent components or token values.

### Theme

- **Source colour**: `#1B5E91`
- **Colour scheme**: both

#### Colour roles

| Role | Value |
|---|---|
| `primary` | #1B6AA5 |
| `on_primary` | #FFFFFF |
| `primary_container` | #D2E4FF |
| `on_primary_container` | #001D36 |
| `secondary_container` | #D6E4F6 |
| `on_secondary_container` | #101C2B |
| `background` | #F8F9FF |
| `on_background` | #191C20 |
| `surface` | #F8F9FF |
| `on_surface` | #191C20 |
| `on_surface_variant` | #43474E |
| `surface_container_low` | #F2F3FA |
| `surface_container_highest` | #E0E2E9 |
| `outline` | #73777F |
| `outline_variant` | #C3C6CF |
| `error` | #BA1A1A |
| `on_error` | #FFFFFF |

#### Type scale

| Role | Value |
|---|---|
| `headline_medium` | Roboto, 1.75rem (28px) / 36px, weight 400 |
| `title_large` | Roboto, 1.375rem (22px) / 28px, weight 400 |
| `body_large` | Roboto, 1rem (16px) / 24px, weight 400 |
| `body_small` | Roboto, 0.75rem (12px) / 16px, weight 400 |
| `label_large` | Roboto, 0.875rem (14px) / 20px, weight 500 |

#### Shape

| Role | Value |
|---|---|
| `extra_small` | 4px |
| `medium` | 12px |
| `extra_large` | 28px |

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

