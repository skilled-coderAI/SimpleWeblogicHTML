# Acceptance Test Specifications

One test (or test group) per task. The coding agent implements these in the project's test framework before the task is closed.

## T01 — A valid, minimal index document exists at the site root that declares its document language and character encoding and has an empty body ready for the greeting. (`t1`)

- **Files under test**: index.html (new)
- **Components**: c_index_page

### Acceptance criteria (must all hold)

- [ ] Open index.html in a current browser and see a blank page load with no errors in the browser console.
- [ ] Paste index.html into the W3C Nu Html Checker and see zero errors reported.
- [ ] Read index.html and see a language declaration on the html element and a character encoding declaration in the head, with no script, stylesheet link or framework reference.

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T02 — The index page shows exactly the lowercase text "good morning" in a red that reaches at least 4.5:1 contrast on the page background, and nothing else. (`t2`)

- **Files under test**: index.html
- **Components**: c_index_page

### Acceptance criteria (must all hold)

- [ ] Open index.html in a browser and see the exact lowercase text "good morning" and no other visible text, image, logo or link.
- [ ] Look at the page and confirm the greeting is clearly red; inspect the text in the browser's developer tools and see a red colour value applied to it.
- [ ] Enter the text colour and the page background colour into a contrast checker and see a ratio of at least 4.5:1.
- [ ] Paste the updated index.html into the W3C Nu Html Checker and see zero errors reported.

### Authored scenarios

#### `AS2` — Page contains the greeting and nothing else

**Given**
- The published index page is open in a browser with the network panel recording.

**When**
- The reviewer reloads the page and selects all visible text.

**Then**
- [ ] The selected text is exactly 'good morning', all lowercase with one space and no punctuation.
- [ ] The network panel shows the index document as the only request, apart from a browser-default favicon request.
- [ ] The page shows no image, logo, link or other visible element.

> Covers the reviewer success criterion and br_greeting_text.

#### `AS3` — Pure red on white fails the contrast rule

**Given**
- The greeting colour is set to #FF0000 on a #FFFFFF background.

**When**
- The reviewer enters both colours into a contrast checker.

**Then**
- [ ] The checker reports about 4.0:1, which is below 4.5:1, so br_greeting_red fails and t2 is not done.

> Negative twin of AS4. A plain 'red' keyword gives the same failing value.

#### `AS4` — A darker red passes the contrast rule

**Given**
- The greeting colour is set to #D00000 on a #FFFFFF background.

**When**
- The reviewer enters both colours into a contrast checker.

**Then**
- [ ] The checker reports at least 4.5:1, about 5.7:1, and the text still looks clearly red.

> Boundary partner of AS3. Any shade the customer confirms must reach 4.5:1 or more.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T03 — Visitors can open the site's index address over HTTPS and see the red greeting, giving the mvp baseline control of encryption in transit that the architecture requires. (`t3`)

- **Files under test**: index.html
- **Components**: c_static_host

### Acceptance criteria (must all hold)

- [ ] Open the site's index address over https:// in a browser and see "good morning" in red, with the browser showing a valid certificate and no warning or console error.
- [ ] Open the same address with http:// and see the browser end on the https:// address, or see that plain HTTP is not served.

### Authored scenarios

#### `AS1` — Visitor sees the red greeting over HTTPS

**Given**
- index.html with the red greeting is published on the static host.
- A current desktop browser has an empty cache.

**When**
- The visitor opens the site's index address with https:// in the browser.

**Then**
- [ ] The response status is 200 and the browser shows a valid certificate.
- [ ] The page shows exactly 'good morning' with a computed text colour in the red hue range.
- [ ] The browser console shows 0 errors.

> Traces wf_view_greeting steps 1 to 3, R1, R2 and R3.

#### `AS5` — Unauthorised account cannot change the page

**Given**
- A host account that is not on the customer's authorised staff list exists.
- The live page shows 'good morning' in red.

**When**
- That account tries to upload an index.html containing 'hello'.

**Then**
- [ ] The host refuses the upload.
- [ ] The live index address still shows 'good morning' in red.

> Authorisation negative case. A matching allowed upload by named staff is proven in the t3 republish criterion.


**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T04 — Only the customer's named authorised staff can change the published page, as the request's assumption that changes are made only by authorised staff and the architecture's change-access control require. (`t4`)

- **Components**: c_static_host

### Acceptance criteria (must all hold)

- [ ] Look at the host account's access list and see only the customer's named authorised staff able to change files.

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## T05 — A saved source copy and DEPLOY.md let the page be republished within the 1-day recovery time the architecture states, with no secrets in the page or its notes, as the request's assumption that secrets stay out of the page's content requires. (`t5`)

- **Files under test**: DEPLOY.md (new)
- **Components**: c_static_host

### Acceptance criteria (must all hold)

- [ ] Search index.html and DEPLOY.md for passwords, tokens or keys and find none.
- [ ] Follow DEPLOY.md to republish index.html from the saved source, then open the index address and see the same red greeting.

**Required automated checks:**

- [ ] Unit / integration test covering each criterion above.
- [ ] Test fails before the task is implemented (red).
- [ ] Test passes after the task is implemented (green).
- [ ] Test is wired into the project's standard test command.

## Sources

1. **[1]** WCAG 2.2 (W3C Recommendation) — [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/) *(page opened 2026-12-15)*
2. **[2]** CSS Color Module Level 4 (W3C) — [https://www.w3.org/TR/css-color-4/](https://www.w3.org/TR/css-color-4/) *(page opened 2026-12-15)*
3. **[3]** HTML Living Standard (WHATWG) — [https://html.spec.whatwg.org/](https://html.spec.whatwg.org/) *(page opened 2026-12-15)*
4. **[4]** Nu Html Checker (W3C) — [https://validator.w3.org/nu/](https://validator.w3.org/nu/) *(page opened 2026-12-15)*
5. **[5]** Let's Encrypt — [https://letsencrypt.org/](https://letsencrypt.org/) *(page opened 2026-12-15)*

> **Note:** 5 sources were found and opened while planning; the target is 15 to              20. Fewer could be found for this request, so check the claims that lack a mark.

> **Note:** 2 of 5 sources point only to a website's home page, not to the page that supports the claim. Verify those claims before relying on them.

