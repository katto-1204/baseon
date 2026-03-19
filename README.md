# Baseon Landing + Dashboard (HCI Project)

A branded, interactive web prototype for Baseon with:
- Landing page (`index.html`)
- Authentication and account modals (Sign in / Create account)
- Pro payment modal flow
- Plan-aware dashboard (`dashboard.html`)
- User manual files (`user-manual.md`, `user manual.md`, `user-manual-flow.svg`, `Baseon — User Manual.pdf`)

## Features

- **Uniform branding/UI** using Inter font and orange/dark visual system.
- **Interactive auth flows**:
  - Sign in modal
  - Create account modal
- **Plan flows**:
  - `Start Free` requires login, then redirects to Free dashboard
  - `Get Pro` requires login, then payment form modal, then redirects to Pro dashboard
- **Dashboard behavior** based on query param:
  - `dashboard.html?plan=free`
  - `dashboard.html?plan=pro`
- **Persistent login state** via `localStorage` (`baseonIsLoggedIn`).
- **Floating User Manual button** (bottom-right) opens the PDF manual.

## Project Structure

- `index.html` — main landing page and all modal/flow logic
- `dashboard.html` — plan-based dashboard UI
- `README.md` — project documentation
- `user-manual.md` — user manual (Norman/ACM aligned)
- `user manual.md` — same manual with spaced filename variant
- `user-manual-flow.svg` — upload-ready interaction flow image
- `Baseon — User Manual.pdf` — PDF manual file

## How to Run

### Option 1: Open directly
1. Open `index.html` in your browser.
2. Use the CTAs to test flows.

### Option 2: Use VS Code Live Server (recommended)
1. Start a local server in this folder.
2. Open the served `index.html` URL.

## Core Interaction Flows

### Sign In
1. Click `Sign in` (or any CTA requiring auth).
2. Enter email and password.
3. On success, system continues pending flow.

### Start Free
1. Click `Start Free`.
2. If not logged in, sign in first.
3. Redirects to `dashboard.html?plan=free`.

### Get Pro
1. Click `Get Pro`.
2. If not logged in, sign in first.
3. Fill payment form.
4. Redirects to `dashboard.html?plan=pro`.

### Log Out
1. In dashboard, click `Log out`.
2. Returns to `index.html` and clears login state.

## Notes

- Payment flow is a **demo UI flow** (no real payment gateway integration).
- This project is a front-end prototype intended for HCI/interaction demonstration.

## Manual / Submission Assets

- Manual markdown: `user-manual.md`
- Flow image: `user-manual-flow.svg`
- Manual PDF: `Baseon — User Manual.pdf`

## Author

Created for coursework and interface design demonstration.
