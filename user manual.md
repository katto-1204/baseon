# Baseon User Manual

## 1) System Covered
**System name:** Baseon Landing + Auth + Pro Upgrade Flow  
**Type:** Web app / software system  
**Current screens:**
- Landing page: `index.html`
- Dashboard page: `dashboard.html`

---

## 2) Working Link (Bonus)
Use one of the following:
- **Local working link:** open `index.html` in browser
- **Deployed link (replace with your final URL):** `https://<your-domain-or-github-pages-link>`

> Example GitHub Pages format: `https://<username>.github.io/<repo>/`

---

## 3) Quick User Goal
A user wants to:
1. Sign in or create an account
2. Start **Free** plan (login required)
3. Upgrade to **Pro** (login + payment form required)
4. Access dashboard with plan-based interface

---

## 4) Norman’s Model of Interaction (Applied)
This manual follows Norman’s 7 stages and maps each to the current Baseon flow.

| Norman Stage | What the User Does | What Baseon Does |
|---|---|---|
| 1. Form goal | “I want to launch my page fast.” | Shows clear CTA buttons (`Get Started — Free`, `Start Free`, `Get Pro`). |
| 2. Form intention | Chooses Free or Pro path. | Stores intended flow (`free` or `pro`) in app state. |
| 3. Specify action | Clicks CTA / Sign in / Create account. | Opens the correct modal (Sign in / Create account / Payment). |
| 4. Execute action | Enters email/password (and payment for Pro). | Validates form input and processes submit events. |
| 5. Perceive state | Sees success feedback text in modal. | Displays status message (e.g., signed in, payment successful). |
| 6. Interpret state | Understands what happened next. | Redirects to dashboard with plan context (`?plan=free` or `?plan=pro`). |
| 7. Evaluate outcome | Confirms correct destination and features. | Dashboard updates cards, tasks, and UI mode based on plan. |

---

## 5) ACM-Oriented Interaction Principles Used
(Practical ACM-style HCI checklist)

- **Consistency:** Same brand colors, typography (Inter), button style, and modal behavior across flows.
- **Feedback:** Every important submit action returns immediate success/status text.
- **Visibility:** User always sees current context (modal title, plan pill in dashboard).
- **Error prevention:** Required fields and minimal input constraints are used before progression.
- **Simple interaction loop:** Click → input → system process → output/redirect.

---

## 6) User → Input → Machine (System Process) → Output

### A) Sign In Flow ("sign in like this")
1. **User:** Clicks `Sign in`  
2. **Input:** Email + password submitted  
3. **Machine process:**
   - Opens Sign in modal
   - Validates required fields
   - Sets login state (`baseonIsLoggedIn = true`)
   - Continues pending flow (Free or Pro)
4. **Output:**
   - Success message shown
   - Redirect to `dashboard.html?plan=free` **or** Payment modal for Pro path

### B) Create Account Flow
1. **User:** Clicks `Get started` / `Create account`  
2. **Input:** Name, company (optional), email, password  
3. **Machine process:** Validates fields, stores login state, chooses next step by selected plan  
4. **Output:** Redirect to Free dashboard or proceed to Pro payment

### C) Start Free Flow
1. **User:** Clicks `Start Free`  
2. **Input:** Auth credentials (if not yet logged in)  
3. **Machine process:** Requires login first  
4. **Output:** Redirect to `dashboard.html?plan=free`

### D) Get Pro Flow
1. **User:** Clicks `Get Pro`  
2. **Input:** Auth credentials + payment form (card name/number/expiry/CVC)  
3. **Machine process:** Requires login, then payment submit  
4. **Output:** Redirect to `dashboard.html?plan=pro`

### E) Dashboard + Logout
1. **User:** Opens dashboard and optionally logs out  
2. **Input:** `Log out` button click  
3. **Machine process:** Clears login state (`baseonIsLoggedIn = false`)  
4. **Output:** Returns to landing page (`index.html`)

---

## 7) Interaction Flow Diagram (Image for Upload)
Use this file as your picture-format submission:

**Image file:** `user-manual-flow.svg`

You can submit/upload this SVG directly, or convert it to PNG/JPG if your class portal requires raster images.

---

## 8) UI Readability Notes (Fonts, Icons, Images)
- **Font:** Inter (clean, readable for web UI)
- **Icons:** Existing inline SVG icons + semantic visual chips/pills
- **Images/visual aid:** Included flow image (`user-manual-flow.svg`) for step understanding
- **Color usage:** High-contrast dark background + orange highlights for action focus

---

## 9) Short User Procedure (Ready for Demo)
1. Open `index.html`
2. Click `Sign in` and enter credentials
3. Click `Start Free` → observe redirect to Free dashboard
4. Go back, click `Get Pro` → sign in (if needed) → submit payment form
5. Confirm redirect to Pro dashboard and upgraded interface
6. Click `Log out` and confirm return to landing page

---

## 10) Submission Checklist (Based on Rubric)
- [x] Manual follows Norman’s Model / ACM interaction principles
- [x] User-system flow is clearly illustrated
- [x] Fonts/icons/images are explicitly used for readability
- [x] Picture-format flow asset provided (`user-manual-flow.svg`)
- [ ] Deployed URL added (bonus)
