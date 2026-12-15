# UI Architecture & Business Logic Analysis

## 1. Frontend Stack

- **Framework**: HTML and CSS
- **State management**: None: a single static page with fixed content and no client state.

**Design notes**: Scope (mvp): one public index page that shows the exact lowercase text "good morning" in red. It has no navigation, controls, images, branding or other text (R1, R2, R3).

Library: no component library is loaded, because the page uses no catalog component. The Material Design 3 tokens are defined as CSS custom properties (--md-sys-color-primary, --md-sys-color-surface, --md-sys-color-on-surface, --md-sys-typescale-headline-large-*), and only those properties are used in styles. Material Web (@material/web 2.x) is not used. It is in maintenance mode, Google has not brought Expressive to the web, and nothing on the page needs it. Confirm this choice if components are added later.

Design: baseline Material Design 3, not Expressive. Seed colour #C62828. Scheme variant FIDELITY, so the generated primary stays a recognisable red. Contrast level 0. Colour scheme: light only at mvp.

Red text: the greeting uses on_surface layout with the primary role as its text colour, about #B3261E on surface about #FFFBFF. That pair should reach about 6:1, above the WCAG 2.2 SC 1.4.3 minimum of 4.5:1. Confirm it with a contrast checker after regenerating the scheme from the seed. Never hand-edit the generated values.

Accessibility target: WCAG 2.2 AA.
- The page language is set to English.
- The greeting is real text, not an image, sized in rem so it scales to 200% without clipping.
- Red carries no meaning, so colour is not the only signal for anything.
- Nothing is focusable, so no keyboard path is needed. A screen reader announces "good morning" as the page's only content.
- No motion.
- Checks before release: contrast checker, browser zoom to 200%, a screen reader pass, and the W3C Nu Html Checker.

Assumed:
- No sign-in. The page is public, so there is no login, access-denied or session-expired state.
- No custom error page. If the host cannot serve the page, the host's own error is shown.
- A standard red was accepted, because the customer named no shade.
- No dark scheme at mvp.

Left out at mvp:
- Dark scheme and high-contrast pair.
- Branding and logo.
- Other languages and right-to-left layout.
- Time-of-day greeting.
- Any navigation or controls.

Must be added before staging:
- An automated check that the page shows exactly "good morning" in the primary red at 4.5:1 or more.
- A dark scheme generated from the same seed and variant, if the customer wants one.

## 2. Screens

### `scr_index` — Index page (`/`)

**Purpose**: Any visitor (no sign-in, no roles) wants to open the site's index address and see the greeting "good morning" in red. All visitors have the same view; there is no restricted content, so no forbidden state exists.

**User flow**:

1. Visitor opens the site's index address over HTTPS.
2. The host serves the static page with no errors.
3. The visitor sees the exact text "good morning" in the primary red (headline_large) on the surface background, and nothing else.
4. A screen-reader user hears "good morning" as the page's only content.
5. Error: if the host cannot serve the page, the browser shows the host's own error message (assumed: no custom error page at mvp).

**Entities**: e_index_page

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | — | A single pane on the surface background with 16dp margins. The greeting "good morning" is centred horizontally and vertically, and wraps only if text is enlarged to 200%. |
| medium | — | Same as compact with 24dp margins: one pane with the greeting centred. |
| expanded | — | One pane with 24dp margins. The greeting stays centred at the same type size; it is not stretched or enlarged to fill the width. |
| large | — | Same as expanded: one centred greeting in one pane, surrounded by surface. |
| extra_large | — | Same as expanded: one centred greeting in one pane, surrounded by surface. |

#### Wireframe

**Compact (`compact`)**:

![Index page (compact) wireframe](wireframes/scr_index-compact.svg)

- `column`: Index page: single pane on surface background, 16dp margins, content centred; no navigation *(entity: `e_index_page`)*
  - `text`: Greeting "good morning" in red, centred horizontally and vertically; wraps only when text is enlarged to 200% *(entity: `e_index_page`)*

**Expanded (`expanded`)**:

![Index page (expanded) wireframe](wireframes/scr_index-expanded.svg)

- `row`: Index page: single pane on surface background, 24dp margins, content centred; no navigation rail *(entity: `e_index_page`)*
  - `column`: Centred content pane; greeting keeps its type size and is not stretched to fill the width
    - `text`: Greeting "good morning" in red, centred horizontally and vertically *(entity: `e_index_page`)*

## 4. Business Logic Analysis

Mvp: a static, public index page with fixed content. There are no sign-in, roles, data entry or approvals. The two rules record the customer's stated content requirements so the tester can verify them. The audit trail (e_audit_event) and restricted, role-based access to who changes the page are left for staging.

### Business Rules

- **`br_greeting_text` — Exact greeting text** *(Info)*: When the index page renders, then it shows exactly the lowercase text "good morning" and no other visible content.
  - Entities: e_index_page
  - Triggered by: scr_index
- **`br_greeting_red` — Greeting shown in readable red** *(Info)*: When the index page renders, then the text "good morning" is shown in the theme's primary red with a contrast of at least 4.5:1 against the page surface.
  - Entities: e_index_page
  - Triggered by: scr_index
### Workflows

#### `wf_view_greeting` — Visitor views the greeting

**Trigger**: A visitor opens the site's index address in a browser.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Visitor | Opens the site's index address over HTTPS. | The host returns the index page with no errors. |
| 2 | System | Renders the page. | The page shows exactly "good morning" and nothing else (br_greeting_text). |
| 3 | Visitor | Looks at the page. | The visitor sees "good morning" in red, readable at 4.5:1 contrast or more on the page background (br_greeting_red). |

**Rules applied**: br_greeting_text, br_greeting_red


## 5. Design System: Material Design 3

Every shared component above names the component it is built from, and every screen has a layout for each          window size class it supports. Build from these; do not invent components or token values.

### Theme

- **Source colour**: `#C62828`
- **Colour scheme**: light

#### Colour roles

| Role | Value |
|---|---|
| `primary` | #B3261E (approximate; regenerate from seed #C62828, FIDELITY, contrast 0) |
| `surface` | #FFFBFF (approximate) |
| `background` | #FFFBFF (approximate) |
| `on_surface` | #201A19 (approximate; not used for the greeting, kept for any future text) |

#### Type scale

| Role | Value |
|---|---|
| `headline_large` | System sans-serif stack (Roboto where installed), 2rem size, 2.5rem line height (32/40), weight 400 |

#### Shape

| Role | Value |
|---|---|
| `none` | 0 |

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

