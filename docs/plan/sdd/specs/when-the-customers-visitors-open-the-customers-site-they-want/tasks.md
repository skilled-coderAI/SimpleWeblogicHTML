# Tasks

Ordered, atomic tasks. A downstream coding agent executes these top-to-bottom. Do not reorder without first re-validating dependencies.

## T01 — A valid, minimal index document exists at the site root that declares its document language and character encoding and has an empty body ready for the greeting. (`t1`) [(3)](https://html.spec.whatwg.org/)[(4)](https://validator.w3.org/nu/)

- **Complexity**: S
- **Files touched**: index.html (new)
- **Components**: c_index_page

**Acceptance criteria:**

- [ ] Open index.html in a current browser and see a blank page load with no errors in the browser console.
- [ ] Paste index.html into the W3C Nu Html Checker and see zero errors reported.
- [ ] Read index.html and see a language declaration on the html element and a character encoding declaration in the head, with no script, stylesheet link or framework reference.

## T02 — The index page shows exactly the lowercase text "good morning" in a red that reaches at least 4.5:1 contrast on the page background, and nothing else. (`t2`) [(1)](https://www.w3.org/TR/WCAG22/)[(2)](https://www.w3.org/TR/css-color-4/)[(4)](https://validator.w3.org/nu/)

- **Complexity**: S
- **Files touched**: index.html
- **Depends on**: t1
- **Components**: c_index_page

**Acceptance criteria:**

- [ ] Open index.html in a browser and see the exact lowercase text "good morning" and no other visible text, image, logo or link.
- [ ] Look at the page and confirm the greeting is clearly red; inspect the text in the browser's developer tools and see a red colour value applied to it.
- [ ] Enter the text colour and the page background colour into a contrast checker and see a ratio of at least 4.5:1.
- [ ] Paste the updated index.html into the W3C Nu Html Checker and see zero errors reported.

## T03 — Visitors can open the site's index address over HTTPS and see the red greeting, giving the mvp baseline control of encryption in transit that the architecture requires. (`t3`) [(5)](https://letsencrypt.org/)

- **Complexity**: S
- **Files touched**: index.html
- **Depends on**: t2
- **Components**: c_static_host

**Acceptance criteria:**

- [ ] Open the site's index address over https:// in a browser and see "good morning" in red, with the browser showing a valid certificate and no warning or console error.
- [ ] Open the same address with http:// and see the browser end on the https:// address, or see that plain HTTP is not served.

## T04 — Only the customer's named authorised staff can change the published page, as the request's assumption that changes are made only by authorised staff and the architecture's change-access control require. (`t4`)

- **Complexity**: S
- **Depends on**: t3
- **Components**: c_static_host

**Acceptance criteria:**

- [ ] Look at the host account's access list and see only the customer's named authorised staff able to change files.

## T05 — A saved source copy and DEPLOY.md let the page be republished within the 1-day recovery time the architecture states, with no secrets in the page or its notes, as the request's assumption that secrets stay out of the page's content requires. (`t5`)

- **Complexity**: S
- **Files touched**: DEPLOY.md (new)
- **Depends on**: t3
- **Components**: c_static_host

**Acceptance criteria:**

- [ ] Search index.html and DEPLOY.md for passwords, tokens or keys and find none.
- [ ] Follow DEPLOY.md to republish index.html from the saved source, then open the index address and see the same red greeting.

