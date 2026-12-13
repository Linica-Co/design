# Cosmetic workflow app — confirmed design (shell, with dark theme)

**Status: Confirmed by Dheeraj, 13 Dec 2026.**

This records the cosmetic app shell exactly as Dee reviewed it on 13 Dec 2026, plus the dark theme and theme switch he asked for in the same message:

> "save this and have dark theme as well with a toggle switch and default is how the device theme is. Save it in design as confirmed design"

**Scope.** This is the *shell*: navigation, the Episodes list, the Episode detail with its 7-step workflow list, the Clients stub, and the signed-out screen. It is the design for Flutter groundwork linica-cosmetic #29 / #31 / #32 / #33. The story screens for everything else in linica-cosmetic (the panels inside each workflow step, prescriber views, plans, audit, settings) are a separate proposal, [`cosmetic/stories/cosmetic-story-screens.md`](../stories/cosmetic-story-screens.md). Where that file describes the shell, this file wins.

**Look and feel.** The Linica design system, unchanged: [`DESIGN_SYSTEM.md`](../../DESIGN_SYSTEM.md) and [`tokens.json`](../../tokens.json). Figtree and IBM Plex Mono, primary teal `#0b6e5d` (dark `#2ea98d`), 28px card radius, 12px buttons, mint / sky / sand / rose fills.

**Example data only.** Every name, clinic and episode in the screenshots is fictional demo data from the prototype (nurse "Priya Nair", "Linica Demo Clinic"). There is no patient data and no photo. No product names appear.

**Where the code is.** The Flutter implementation is **held locally** on the build machine (branch `linica/cosmetic-dark-theme-toggle`, not pushed). Cosmetic app building stays paused until Dee says go. The screenshots here were taken from that build running on the web, Chrome emulating the device colour scheme. Nothing in this PR changes an app.

---

## 1. Navigation and layout

The shell changes shape with the window width, desktop and tablet first.

| Width | Navigation | Notes |
|---|---|---|
| ≥ 1100 px (desktop) | **Extended side rail**, 240 px | "Linica" wordmark and "COSMETIC" label on top. Destinations with label. At the bottom: the signed-in name and clinic, the theme switch (§5), and **Sign out**. |
| 720–1099 px (tablet) | **Compact side rail** with labels under the icons | Same order. The user name is hidden; the theme switch is one icon button that opens a menu; Sign out is an icon button. |
| < 720 px (phone) | **App bar + bottom bar** | App bar: "Linica Cosmetic" title, theme icon button (opens a menu), Sign out icon. Bottom bar: the destinations. The phone view is a courtesy; the app is designed for desktop and tablet. |

**Destinations are gated by role.**

| Destination | Nurse | Clinic admin |
|---|---|---|
| Episodes (`/episodes`) | yes | yes |
| Clients (`/clients`) | yes | yes |
| Clinic (`/clinic`) | no | yes |

- Clients and Clinic are placeholders for now: a heading and "The client list arrives in a later release." / "Clinic settings arrive in a later release."
- A nurse who opens `/clinic` is sent back to Episodes (screen 08).
- Nobody signed in: every route goes to `/signed-out` (screen 05).
- Deep links work: `/episodes/<id>` opens an episode directly (screen 06).

## 2. Screens

Light and dark screenshots are in [`screens/light/`](screens/light/) and [`screens/dark/`](screens/dark/). The file names match; each exists at desktop 1280×800 (`-desktop-`) and phone 390×844 (`-phone-`).

### 2.1 Episodes list — `/episodes`
Screenshots: `01-<desktop|phone>-episodes.png`, `02-…-episodes-filter-draft.png`

- Heading "Episodes" and the line "Your treatment episodes and where each one is up to."
- **Status filter chips:** *All (n)*, Draft, Awaiting consult, Approved, Declined, Treated, Closed. One is selected at a time; the selected chip is a filled teal chip with a check. Choosing a status filters the list; *All* clears it.
- **Desktop:** a table of pill-shaped rows with mono column labels: CLIENT, TREATMENT AREA, STATUS, CURRENT STEP, UPDATED. **Phone:** one card per episode: client name and status pill on top, "area · current step" and the updated time under it.
- **Status pill** = a coloured dot plus the status *text*; the meaning never depends on colour alone. Fills: Awaiting consult = sand, Approved = mint, Declined = rose, Treated = sky, Draft and Closed = chip grey.
- Tapping a row opens that episode's detail.
- States: *loading* (spinner, "Loading episodes"), *empty* ("No episodes yet." or "No <status> episodes." when a filter has no matches), *error* ("Couldn't load episodes." with a Retry button).

### 2.2 Episode detail — `/episodes/<id>`
Screenshots: `03-…-episode-detail-amelia-hart.png`, `06-…-episode-detail-sam-okafor-deeplink.png`

- A "← Episodes" back link, the client name as the heading, then the status pill, the treatment area and "Updated <date>".
- **Workflow**: the 7 steps in order — Consents, Photos, Marking, Suitability, Prescription, Treat, Finalise. Each is a card row with a number disc and a state on the right: **Done** (teal disc with a check), **Current step** (highlighted mint row, teal numbered disc), **Up next** (grey disc).
- The steps are a read-only list in this release; the line "The workflow steps open in a later release." sits under them. What happens inside each step is in the story-screens proposal.
- States: *loading* ("Loading episode"), *not found* ("This episode could not be found." with the back link, screen 07), *error* ("Couldn't load this episode." with Retry).

### 2.3 Clients — `/clients`
Screenshot: `04-…-clients-stub.png`. Heading "Clients" and "The client list arrives in a later release." The Clients item is selected in the navigation.

### 2.4 Signed out — `/signed-out`
Screenshot: `05-…-signed-out.png`. A single centred card: "Linica Cosmetic — Open Linica Cosmetic from the Linica admin dashboard to sign in." There is no sign-in form; people arrive from the admin dashboard (linica-cosmetic #32). The Sign out action returns here.

### 2.5 Role redirect — `/clinic` as a nurse
Screenshot: `08-…-clinic-deeplink-redirected.png`. The nurse lands on Episodes; the Clinic destination is not shown.

## 3. Screen index

| # | Screen | Desktop | Phone |
|---|---|---|---|
| 01 | Episodes list (All) | `01-desktop-episodes.png` | `01-phone-episodes.png` |
| 02 | Episodes list, Draft filter | `02-desktop-episodes-filter-draft.png` | `02-phone-episodes-filter-draft.png` |
| 03 | Episode detail (Amelia Hart) | `03-desktop-episode-detail-amelia-hart.png` | `03-phone-episode-detail-amelia-hart.png` |
| 04 | Clients (placeholder) | `04-desktop-clients-stub.png` | `04-phone-clients-stub.png` |
| 05 | Signed out | `05-desktop-signed-out.png` | `05-phone-signed-out.png` |
| 06 | Episode deep link (Sam Okafor) | `06-desktop-episode-detail-sam-okafor-deeplink.png` | `06-phone-episode-detail-sam-okafor-deeplink.png` |
| 07 | Episode not found | `07-desktop-episode-not-found.png` | `07-phone-episode-not-found.png` |
| 08 | Clinic deep link, nurse redirected | `08-desktop-clinic-deeplink-redirected.png` | `08-phone-clinic-deeplink-redirected.png` |

Dark-mode key screens: [desktop episodes](screens/dark/01-desktop-episodes.png), [desktop detail](screens/dark/03-desktop-episode-detail-amelia-hart.png), [phone episodes](screens/dark/01-phone-episodes.png), [phone detail](screens/dark/03-phone-episode-detail-amelia-hart.png).

## 4. Dark theme

The dark theme uses the dark values already in [`tokens.json`](../../tokens.json) (design #15). **No token was added or changed** for the cosmetic app, so no existing consumer is affected. [`TOKENS.md`](../../TOKENS.md) has a short cross-reference.

| Role | Light | Dark |
|---|---|---|
| Page (`bg` / `bgSoft`) | #f4f8f6 | #0d1512 |
| Surface / card | #ffffff | #16211b |
| Chip / segment fill | #eef4f1 | #1c2a22 |
| Border (`line`) | #dde7e2 | #27382f |
| Text (`ink`) | #12211d | #edf4f0 |
| Secondary text (`ink2`) | #43554f | #b7c8c0 |
| Tertiary text (`ink3`) | #6d8078 | #8ba398 |
| Primary (teal) | #0b6e5d | #2ea98d |
| Text on primary (`onBrand`) | #ffffff | #12211d |
| Teal ink (on mint) | #093f34 | #d9f2e8 |
| Mint fill | #e3f2ec | #173528 |
| Sky fill | #e6eff7 | #17293c |
| Sand fill | #faf0e3 | #3a3018 |
| Rose fill | #f9ecec | #3c2721 |
| Error (text / icon) | #e33c3c | #f0938c |
| Warning (dot) | — | #e0aa4e |
| Card shadow | 0 24px 60px −24px rgba(7,51,43,.25) | 0 24px 60px −24px rgba(0,0,0,.5) |

Rules carried over from design #15: dark button text is dark ink `#12211d` on the teal fill (white on dark teal is 2.93:1 and fails AA); error is text on the rose surface, never a solid `#e33c3c` fill with white text; the sky-blue `accent` stays TODO and is not used.

### 4.1 Contrast (WCAG AA) in the dark theme

Measured on the pairs the cosmetic app draws. All meet AA (4.5:1 for text, 3:1 for icons and dots). The Flutter build has a test that fails if any of these drops below its minimum.

| Pair | Ratio |
|---|---|
| Text on page / surface | 16.59 / 14.83 |
| Secondary text on surface | 9.50 |
| Tertiary text on surface / page / chip | 6.15 / 6.87 / 5.55 |
| Text on chip, mint, sky, sand, rose (status pills) | 13.39, 11.93, 13.25, 11.63, 12.50 |
| Teal ink on mint (selected navigation) | 11.30 |
| Teal text on surface / page (links, Sign out) | 5.66 / 6.33 |
| Dark ink on teal (primary button, filled chip) | 5.69 |
| Error text on surface / rose | 7.30 / 6.15 |
| Teal dot on mint, amber dot on sand | 4.55, 6.21 |

(Light-theme note, not changed here: `ink3` `#6d8078` on white and `error` `#e33c3c` as small text are just under 4.5:1. That is the existing design system; flagged for a follow-up, not decided in this PR.)

## 5. Theme mode: system default plus a toggle

**Default: follow the device.** On first launch the app is in *System* mode: it is light when the device is light, dark when the device is dark, and it changes live if the device changes.

**The switch overrides the device.** It has three choices: **System** (default), **Light**, **Dark**.

| Where | Control |
|---|---|
| Desktop (extended rail) | A 3-segment switch with icons (auto, sun, moon) at the bottom of the rail, above Sign out. The active segment is filled mint with teal ink. Tooltips: "System theme", "Light theme", "Dark theme". |
| Tablet (compact rail) | One icon button in the rail (the icon shows the current mode) that opens a menu with System, Light and Dark, the current one ticked. |
| Phone (app bar) | The same icon button, left of Sign out. |

Behaviour:
- Choosing Light or Dark **overrides the device setting**, and later changes on the device are ignored. Choosing System goes back to following the device.
- The choice is **remembered** on the device (browser local storage on the web) and applied at launch. If storage fails, the app keeps working and uses the choice for the session.
- The switch is in the app shell, so it is on every signed-in screen. The signed-out screen has no switch and just follows the device (or the saved choice).
- Screenshots: [`screens/theme-toggle/09-desktop-toggle-dark-chosen-on-light-device.png`](screens/theme-toggle/09-desktop-toggle-dark-chosen-on-light-device.png) (a light device, Dark chosen, still dark after a reload) and [`10-phone-theme-menu-open.png`](screens/theme-toggle/10-phone-theme-menu-open.png).

## 6. Accessibility

- Status is text plus a dot, never colour alone.
- The theme switch has a tooltip on every segment, a "Theme" label for screen readers, and the current choice is shown by fill and icon, not colour alone.
- Text contrast in dark: see §4.1. The app's tests fail if a dark pair drops below AA.
- Open item: the three-segment switch uses compact density (smaller than the 48 px minimum used by buttons). Check the touch target when the app is built for tablet.

## 7. Decisions and open items

- Decided (Dee, 13 Dec 2026): frontend is Flutter; the backend is inside ms-linica-api on the same database; this shell and its dark theme are confirmed.
- Not decided here: the content of the workflow steps (see the story-screens proposal), and the light-theme contrast follow-up in §4.1.
