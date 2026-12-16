# UI Architecture & Business Logic Analysis

## 1. Frontend Stack

- **Framework**: Static HTML and CSS, no framework and no build step. index.html is updated (existing file); a new stylesheet and new image files are added as new files. WEB-INF is not touched. Material Design 3 is applied as design tokens only: colour, type and shape roles are defined as CSS custom properties (--md-sys-color-primary and so on) in the new stylesheet. No Material component library is added, because the page needs no interactive component and the stack has no build step.
- **State management**: None. The page is static and read-only: no scripts, no cookies, no stored state, no forms. Light or dark scheme follows the visitor's system setting through CSS only (assumed).

**Design notes**: Library: none added. Material Design 3 baseline (not Expressive) is built by hand as CSS custom properties. If Material Web (@material/web) were chosen later, note it is in maintenance mode and has no Expressive support; its current status must be checked. Seed colour: #3F5F90 (a calm blue, chosen by Teksplan because the request names no brand). Scheme variant: TONAL_SPOT, contrast level 0. Light and dark schemes are both defined. Typography: at most two families, a brand family for display and headline and a plain family for body and label; sizes in rem so the visitor's font setting applies; the font files must cover Latin only because the page is English (assumed). Fonts are system fonts or self-hosted new files; no third-party font service, to keep no outside connection (R3) and no tracking. Accessibility target: WCAG 2.2 AA as good practice, not a legal duty (assumption; if the page is aimed at EU consumers the customer should confirm whether the European Accessibility Act applies). Checks by a person: keyboard-only tab order with visible focus ring, text at 200% without clipping, contrast at least 4.5 to 1 for text and 3 to 1 for controls, alt text on every meaningful image (decorative images have empty alt), the page language set to English, one h1 and ordered headings, a skip link to main content, targets at least 48dp for any link, and reduced-motion respected (any motion is off when the visitor asks for less). Colour is never the only signal. Responsive: compact (under 600dp) and expanded (840dp and wider) are designed; medium, large and extra_large reuse the nearest layout with content kept to a readable line length of about 40 to 60 characters. Right-to-left is not required (assumed English only). Content: every text and every image is placeholder content, clearly replaceable (R3); images are new files with no link to the customer's accounts. No analytics, no cookies, no forms, no sign-in screen (R4). Assumed: the visitor-facing page needs no login, access-denied or session-expired state because there is no sign-in. Error state: the server's own 404 page is unchanged. Manual check: open the address on a current desktop browser and a current mobile browser, as the success criteria state.

## 2. Screens

### `scr_landing` — Personal landing page (`/`)

**Purpose**: Anonymous visitor wants to learn who the customer is. This is the only screen and replaces the 'Hello world' index.html at the same address. Every visitor has the same read-only view; administrators who deploy see the same page and use the WebLogic Console, not this screen.

**User flow**:

1. Visitor opens the site address over HTTPS and sees the page instead of 'Hello world'.
2. The page loads; a short wait shows nothing blocking because there is no data call, and the text is visible before the images.
3. Visitor sees the name or heading and a short introduction in the hero (placeholder text).
4. Visitor scrolls or uses the top bar links to jump to About, Highlights and Contact details sections; the focus lands on the section heading.
5. Visitor reads the About section card with a short placeholder biography.
6. Visitor reads the Highlights cards (placeholder skills or interests).
7. Visitor reads the placeholder contact line; it is plain text or a placeholder link, and there is no form.
8. Image fails to load: the alt text shows and the layout does not shift.
9. Style file fails to load: the page still reads in order as plain HTML (assumed fallback).
10. Keyboard visitor presses Tab: a skip link appears first and jumps to the main content; focus order follows reading order and the focus ring is always visible.
11. Visitor on a phone sees one column; on a wide window sees a two-column hero with the readable text column limited in width.
12. Forbidden: there is no restricted area, so no forbidden step applies; any path other than the site address is handled by the server and is unchanged.

**Components used**: cmp_top_bar, cmp_hero, cmp_section_card, cmp_link_row, cmp_footer

**Layouts**:

| Window size | Navigation | Arrangement |
|---|---|---|
| compact | `top_app_bar` | One column with 16dp margins. A top app bar holds the visitor's name as the title and anchor links to sections (collapsed into a short row of text links). Below it: hero with heading and introduction, then About card, Highlights cards stacked, Contact line, footer. |
| expanded | `top_app_bar` | 24dp margins and content centred with a readable width. The top app bar shows the name and the section links in one row. The hero is two columns: heading and introduction on the left, a placeholder image on the right. About and Highlights cards sit in a grid of two or three columns; Contact and footer span the full width. |

#### Wireframe

**Compact (`compact`)**:

![Personal landing page (compact) wireframe](wireframes/scr_landing-compact.svg)

- `column`: Landing page, compact, one column with 16dp margins
  - `app_bar`: Visitor's name as title, short row of section links *(component: `cmp_top_bar`)*
    - `text`: Visitor's name
    - `row`: Section links: About, Highlights, Contact
      - `button`: About
      - `button`: Highlights
      - `button`: Contact
  - `card`: Hero introduction *(component: `cmp_hero`)*
    - `text`: Heading
    - `text`: Short introduction
  - `card`: About *(component: `cmp_section_card`)*
    - `text`: About heading
    - `text`: About text
  - `column`: Highlights, cards stacked
    - `card`: Highlight 1 *(component: `cmp_section_card`)*
      - `text`: Highlight title and text
    - `card`: Highlight 2 *(component: `cmp_section_card`)*
      - `text`: Highlight title and text
    - `card`: Highlight 3 *(component: `cmp_section_card`)*
      - `text`: Highlight title and text
  - `list`: Contact *(component: `cmp_link_row`)*
    - `list_item`: Email link
    - `list_item`: Profile link
  - `text`: Footer *(component: `cmp_footer`)*

**Expanded (`expanded`)**:

![Personal landing page (expanded) wireframe](wireframes/scr_landing-expanded.svg)

- `column`: Landing page, expanded, 24dp margins, content centred at readable width
  - `app_bar`: Name and section links in one row *(component: `cmp_top_bar`)*
    - `text`: Visitor's name
    - `row`: Section links
      - `button`: About
      - `button`: Highlights
      - `button`: Contact
  - `row`: Hero, two columns *(component: `cmp_hero`)*
    - `column`: Heading and introduction
      - `text`: Heading
      - `text`: Short introduction
    - `image`: Placeholder image
  - `grid`: About and Highlights, two or three columns
    - `card`: About *(component: `cmp_section_card`)*
      - `text`: About text
    - `card`: Highlight 1 *(component: `cmp_section_card`)*
      - `text`: Highlight text
    - `card`: Highlight 2 *(component: `cmp_section_card`)*
      - `text`: Highlight text
    - `card`: Highlight 3 *(component: `cmp_section_card`)*
      - `text`: Highlight text
  - `list`: Contact, full width *(component: `cmp_link_row`)*
    - `list_item`: Email link
    - `list_item`: Profile link
  - `text`: Footer, full width *(component: `cmp_footer`)*

## 3. Shared Components

### `cmp_top_bar` — Top bar (navigation)

Shows the visitor-facing name and anchor links to the page sections. Uses a nav landmark with an accessible name; every link has a visible focus state and a target of at least 48dp; the bar is not sticky, so it cannot hide focused content (WCAG 2.2). Differs from the catalog: it holds text links to sections of one page, not app destinations.

**Material Design 3 component**: `top_app_bar`

| Prop | Type | Required |
|---|---|---|
| `title` | `string` | true |
| `links` | `list of label and anchor` | true |

### `cmp_hero` — Hero introduction (section)

Shows the h1 heading, a short placeholder introduction and a placeholder image. Uses the surface_container_low fill (elevated card, level 1) with display_small or headline_large for the heading on the title role and body_large for the text. Image has alt text or an empty alt if decorative. Differs from the catalog: a full-width hero card without actions.

**Material Design 3 component**: `card`

| Prop | Type | Required |
|---|---|---|
| `heading` | `string` | true |
| `introduction` | `string` | true |
| `image_alt` | `string` | true |

### `cmp_section_card` — Section card (section)

Groups one subject (About, a highlight) under an h2 or h3 heading with body text. Filled or outlined card using surface_container_highest or an outline_variant border; text uses on_surface and on_surface_variant. The card is not clickable, so it has no button role.

**Material Design 3 component**: `card`

| Prop | Type | Required |
|---|---|---|
| `heading` | `string` | true |
| `body` | `string` | true |

### `cmp_link_row` — Contact link row (list)

Shows placeholder contact lines as plain text or placeholder links in a list. Each link has descriptive text, not 'click here'; any icon is decorative and hidden from assistive technology. No form and no input. Dividers use outline_variant.

**Material Design 3 component**: `list`

| Prop | Type | Required |
|---|---|---|
| `items` | `list of label and value` | true |

### `cmp_footer` — Footer (section)

Closes the page with a divider and a short placeholder line such as a copyright note. Differs from the catalog: a divider plus a text line, using on_surface_variant for the text.

**Material Design 3 component**: `divider`

| Prop | Type | Required |
|---|---|---|
| `text` | `string` | true |

## 4. Business Logic Analysis

The page is public, static and read-only, so it has almost no business logic. The rules below protect what the request forbids (no data connection, no interaction, no change to deployment settings) and what the production grade requires. Visitors have no role. Administrators who deploy use the customer's existing WebLogic server access. The repository history is the audit trail of who changed the site files and WebLogic server logs record deployments. The audit event entity (e_audit_event) is not shown on any screen because the page has no sign-in and no user action to record; audit is carried by the repository and server logs (assumed).

### Business Rules

- **`br_placeholder_only` — Placeholder content only** *(Block)*: When the page is prepared for release, then every text and every image must be placeholder content with no link to the customer's own data, accounts or content. Nobody may override.
  - Triggered by: release check, content change
- **`br_read_only` — Read-only page** *(Block)*: When the page is built or reviewed, then it must contain no sign-in, form, input, script that sends data, cookies or analytics. Nobody may override.
  - Triggered by: release check, content change
- **`br_keep_deployment` — Keep WEB-INF unchanged** *(Block)*: When the site files are changed, then WEB-INF/web.xml and WEB-INF/weblogic.xml must stay unchanged so the context root and deployment keep working; only the customer's server administrator may override, with a recorded reason.
  - Triggered by: file change, deployment
- **`br_encrypted` — Served over HTTPS** *(Block)*: When the page is released, then opening the site address must use an encrypted connection; the release is held until a person confirms it, and only the customer's server administrator may override.
  - Triggered by: release check
- **`br_rollback_ready` — Previous version kept for rollback** *(Block)*: When the new page is deployed, then the previous 'Hello world' version must exist as a tagged commit and a rehearsal must have shown it can be redeployed; only the customer's operations lead may override.
  - Triggered by: deployment
- **`br_manual_check` — Manual browser check** *(Warn)*: When the page changes, then a person should check it on a current desktop browser and a current mobile browser against the success criteria before release; a release may go ahead after the reviewer confirms in writing.
  - Triggered by: release check
- **`br_accessibility` — Accessibility check** *(Warn)*: Assumed: when the page changes, then a person should check keyboard use, visible focus, contrast, image text alternatives and 200% text size against WCAG 2.2 AA.
  - Triggered by: release check
- **`br_outage_alert` — Alert when the page stops responding** *(Info)*: When the external check of the site address gets no valid response, then the alert goes to the customer's operations contact so they follow the runbook.
  - Entities: e_audit_event
  - Triggered by: monitoring check fails
### Workflows

#### `wf_visit` — Visitor reads the landing page

**Trigger**: An anonymous visitor opens the site address in a browser.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Visitor | Opens the site address over HTTPS on a desktop or mobile browser. | The server returns the new personal landing page, not 'Hello world', with the hero heading and introduction visible. |
| 2 | Visitor | Scrolls or chooses a section link in the top bar. | The page jumps to the About, Highlights or Contact section and shows it with a visible focus ring. |
| 3 | Visitor | Looks for something to sign in to or fill in. | Nothing is offered: the page has no sign-in, form or other interaction, only readable placeholder content. |

**Rules applied**: br_placeholder_only, br_read_only, br_encrypted

#### `wf_deploy` — Administrator deploys the new page

**Trigger**: An administrator with existing WebLogic server access has the approved site files from the repository.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Administrator | Confirms that the previous 'Hello world' version is a tagged commit and that WEB-INF is unchanged. | The repository shows the tag and no change to WEB-INF/web.xml or WEB-INF/weblogic.xml. |
| 2 | Administrator | Installs the updated site in the WebLogic Console under Deployments, following the README steps. | The Console shows the deployment as active and the server log records the deployment. |
| 3 | Reviewer | Opens the site address on a desktop and a mobile browser and checks it against the success criteria. | The new page shows at the same address over HTTPS, styled consistently, with only placeholder content and no interaction. |

**Rules applied**: br_keep_deployment, br_rollback_ready, br_manual_check, br_accessibility, br_encrypted, br_placeholder_only, br_read_only

#### `wf_rollback` — Administrator rolls back to Hello world

**Trigger**: The new page is faulty, or the rollback rehearsal is run.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Administrator | Takes the tagged commit of the previous 'Hello world' version from the repository. | The previous site files are available as they were. |
| 2 | Administrator | Redeploys them through the WebLogic Console following the README steps. | The Console shows the deployment as active and the server log records it. |
| 3 | Reviewer | Opens the site address. | The page shows 'Hello world' at the same address, so the restore is proven; the target time is about 1 hour (assumed). |

**Rules applied**: br_rollback_ready, br_keep_deployment

#### `wf_outage` — Operations responds to a page-not-responding alert

**Trigger**: The external check of the site address fails.

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | Monitoring | Sends an alert to the customer's operations contact. | The contact receives the alert with the site address and the time of failure. |
| 2 | Operations contact | Follows the runbook: checks the WebLogic server and the deployment status in the Console. | The Console shows whether the deployment is active and the server logs show the cause. |
| 3 | Operations contact | Restarts the deployment or runs the rollback workflow if the cause is the new files. | The external check passes again and the alert clears; the page opens at the site address. |

**Rules applied**: br_outage_alert, br_rollback_ready


## 5. Design System: Material Design 3

Every shared component above names the component it is built from, and every screen has a layout for each          window size class it supports. Build from these; do not invent components or token values.

### Theme

- **Source colour**: `#3F5F90`
- **Colour scheme**: both

#### Colour roles

| Role | Value |
|---|---|
| `primary` | #3F5F90 |
| `on_primary` | #FFFFFF |
| `primary_container` | #D6E3FF |
| `on_primary_container` | #001B3E |
| `secondary` | #555F71 |
| `on_secondary` | #FFFFFF |
| `secondary_container` | #D9E3F8 |
| `on_secondary_container` | #121C2B |
| `tertiary` | #6F5675 |
| `on_tertiary` | #FFFFFF |
| `background` | #F9F9FF |
| `on_background` | #1A1C20 |
| `surface` | #F9F9FF |
| `on_surface` | #1A1C20 |
| `on_surface_variant` | #44474E |
| `surface_container_low` | #F3F3FA |
| `surface_container_highest` | #E2E2E9 |
| `outline` | #74777F |
| `outline_variant` | #C4C6D0 |
| `error` | #BA1A1A |
| `on_error` | #FFFFFF |

#### Type scale

| Role | Value |
|---|---|
| `display_small` | brand family, 2.25rem (36/44), weight 400 |
| `headline_large` | brand family, 2rem (32/40), weight 400 |
| `headline_small` | brand family, 1.5rem (24/32), weight 400 |
| `title_large` | brand family, 1.375rem (22/28), weight 400 |
| `title_medium` | plain family, 1rem (16/24), weight 500 |
| `body_large` | plain family, 1rem (16/24), weight 400 (approximate) |
| `body_medium` | plain family, 0.875rem (14/20), weight 400 (approximate) |
| `label_large` | plain family, 0.875rem (14/20), weight 500 (approximate) |

#### Shape

| Role | Value |
|---|---|
| `small` | 8px |
| `medium` | 12px |
| `large` | 16px |
| `extra_large` | 28px |
| `full` | 9999px |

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

