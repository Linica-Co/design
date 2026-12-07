# Linica design system

Canonical UI: the three rethink specs at the repo root (`admin-ui-rethink.md`, `booking-ui-rethink.md`, `inventory-ui-rethink.md`) and the clickable exports in `spaces/` are the canonical UI — build from them. `decommissioned/` holds the pre-rethink screens, prototype and website as an archive; do not use it as a design source.

Decision (Dee, 2 Dec 2026): one shared style across every Linica surface — the main website, the admin app, the booking app, the inventory app, and the cosmetic workflow when it is built.

The style is the approved Linica website design (`linica-website` artifact, built 1 Dec 2026, Dee: "I like the website"). The design file is the source of truth for the brand tokens. Foundation tokens live in [`tokens.json`](tokens.json); [`TOKENS.md`](TOKENS.md) maps each token to the screen or design rule that proves it.

## Tokens

| Role | Value | Notes |
| --- | --- | --- |
| `primary` (teal) | `#0b6e5d` | Supersedes `#156571` (measured from the old sign-in PNGs). Text on teal stays white. |
| `tealBright` | `#0e8a74` | Hover / bright teal. |
| `tealDeep` | `#07332b` | Dark panels, deep backgrounds. |
| `tealDeep2` | `#0a453a` | Deep variant. |
| `tealInk` | `#093f34` | Text on teal-deep. |
| `bg` | `#ffffff` | Page background. |
| `bgSoft` | `#f4f8f6` | Soft section background. |
| `ink` | `#12211d` | Body text. Supersedes the mockup-measured `#000000`. |
| `ink2` | `#43554f` | Secondary text. |
| `ink3` | `#6d8078` | Tertiary text. |
| `line` | `#dde7e2` | Borders, dividers. |
| `mint` | `#e3f2ec` | Pastel section fill. |
| `sky` | `#e6eff7` | Pastel section fill. |
| `sand` | `#faf0e3` | Pastel section fill. |
| `rose` | `#f9ecec` | Pastel section fill. |
| `card` | `#ffffff` | Card fill. |
| `chip` | `#eef4f1` | Chip / ghost-button fill. |
| `surface` | `#ffffff` | Page fill (unchanged from the mockup measurement). |
| `error` | `#E33C3C` | Functional token, unchanged. |
| `success` | `#00CC99` | Functional token, unchanged. |
| `warningSurface` | `#EFECD9` | Functional token, unchanged. |
| `accent` (sky blue) | `TODO` | Still open — confirm the exact hex in the Adobe XD specs. Do not invent it. |
| warning ink | `#9a6a12` (provisional) | Provisional from the booking rethink prototype (light `--amber`); confirm the exact mustard/gold hex in the Adobe XD specs. |

## Dark mode (design #15, plan approved by Damo 7 Dec 2026)

Dark values live in [`tokens.json`](tokens.json) as a `dark` field on every colour token, taken from the booking rethink prototype's dark palette (`spaces/booking-ui-rethink.html`, `@media (prefers-color-scheme: dark)`). The inventory and admin prototypes are light-only; they adopt dark from these tokens.

Surface ramp — use the steps in order, outermost to innermost:

| Step | Token | Dark | Use |
| --- | --- | --- | --- |
| 0 | `page` | `#070c0a` | Outermost backdrop (`body`). |
| 1 | `bg` | `#0d1512` | App / screen background. |
| 2 | `surface` / `card` | `#16211b` | Cards, sheets, flow buttons. |
| 3 | `surface-2` (`chip`, `surfaceSubtle`) | `#1c2a22` | Chip / segment / disabled-button fill, subtle fields. |

Full dark values:

| Token | Light | Dark | Notes |
| --- | --- | --- | --- |
| `page` (new) | `#ffffff` (= `bg`) | `#070c0a` | Outermost backdrop. |
| `bg` | `#ffffff` | `#0d1512` | App / screen background. |
| `bgSoft` | `#f4f8f6` | `#0d1512` | Collapses into `bg` in dark (D1). |
| `surface` | `#FFFFFF` | `#16211b` | Cards, sheets, flow buttons. |
| `card` (new) | `#ffffff` | `#16211b` | Same as `surface`. |
| `surfaceSubtle` | `#FAFAFA` | `#1c2a22` | Collapses with `chip` into surface-2 (D5). |
| `chip` | `#eef4f1` | `#1c2a22` | Surface-2: chip / segment / disabled fill. |
| `ink` / `text` | `#12211d` | `#edf4f0` | Body text. |
| `ink2` | `#43554f` | `#b7c8c0` | Secondary text. |
| `ink3` | `#6d8078` | `#8ba398` | Tertiary text. |
| `line` | `#dde7e2` | `#27382f` | Borders, dividers. |
| `mint` | `#e3f2ec` | `#173528` | Pastel section fill. |
| `sky` | `#e6eff7` | `#17293c` | Pastel section fill. |
| `sand` | `#faf0e3` | `#3a3018` | Pastel section fill. |
| `rose` | `#f9ecec` | `#3c2721` | Pastel section fill. |
| `primary` | `#0b6e5d` | `#2ea98d` | Primary button fill — see the button rule below. |
| `tealBright` | `#0e8a74` | `#2ea98d` | Collapses with `primary` in dark (D5). |
| `tealDeep` | `#07332b` | `#0d5c4b` | Hero / deep panels. |
| `tealDeep2` | `#0a453a` | `#0d5c4b` | Collapses with `tealDeep` in dark (D5). |
| `tealInk` | `#093f34` | `#d9f2e8` | Text on teal-deep (6.72:1). |
| `error` | `#E33C3C` | `#f0938c` | Error text / icons. Do not use light `#E33C3C` as dark text (4.39:1, fails AA). |
| `errorSurface` | `#FAD8D8` | `#3c2721` | Dark red tint behind danger text (6.15:1). |
| `success` | `#00CC99` | `#00CC99` | Unchanged; passes as dark text / icon (8.91:1). |
| `successSurface` | `#CCF5EB` | `#173528` | Dark green tint. |
| `warning` | `#9a6a12` (provisional) | `#e0aa4e` | Light value provisional pending XD confirmation (D4). |
| `warningSurface` | `#EFECD9` | `#3a3018` | Warm tint; amber icon on it is 6.21:1. |
| `accent` | `TODO` | `TODO` | Deferred — no dark value until the light accent hex is confirmed in Adobe XD (D6). Do not invent it. |

Primary button rule (dark): teal `#2ea98d` fill with dark ink `#12211d` text (5.69:1). White text on dark teal is 2.93:1 and teal-ink text is 2.48:1 — both fail AA, so they must not be used. The light button stays white text on `#0b6e5d` (6.17:1). The booking prototype's own dark button / badge patterns were fixed to the dark-ink text in the same commit (design #15, D3).

Elevation in dark: `darkShadow` is `0 24px 60px -24px rgba(0, 0, 0, 0.5)` (the light card geometry with the prototype's dark alpha) and `darkShadowSm` is `0 4px 14px rgba(0, 0, 0, 0.4)` (the prototype dark `--shadow-sm`). Note the prototype's own `--shadow` is a different geometry (`0 14px 34px rgba(0,0,0,.5), 0 2px 6px rgba(0,0,0,.4)`); the token-level choice stands.

Contrast (WCAG 2.1, script-computed; AA is 4.5:1 normal text, 3:1 large text / UI):

| Pair | Ratio | Verdict |
| --- | --- | --- |
| ink on bg (body) | 16.59:1 | pass |
| ink on surface (body on card) | 14.83:1 | pass |
| ink on page | 17.64:1 | pass |
| ink on surface-2 | 13.39:1 | pass |
| ink-2 on bg / surface | 10.62 / 9.50:1 | pass |
| ink-3 on bg / surface / surface-2 | 6.87 / 6.15 / 5.55:1 | pass |
| teal text on bg / surface | 6.33 / 5.66:1 | pass |
| ink / white / teal-ink on teal-deep | 7.10 / 7.93 / 6.72:1 | pass |
| teal-ink on mint (tag / avatar) | 11.30:1 | pass |
| ink-2 on mint / sky / sand / rose | 7.64 / 8.48 / 7.45 / 8.00:1 | pass |
| danger on bg / surface / rose | 8.17 / 7.30 / 6.15:1 | pass |
| amber on bg / surface / sand | 8.85 / 7.91 / 6.21:1 | pass |
| success on bg / surface | 8.91 / 7.97:1 | pass |
| dark ink `#12211d` on teal (primary button, fixed) | 5.69:1 | pass |
| white on teal / teal-ink on teal (old button text) | 2.93 / 2.48:1 | fail — must not ship |

Type: **Figtree** (400/500/600/700/800) for body and headings; **IBM Plex Mono** (500/600) for mono accents (labels, numbers, codes). Body 17px. Hero headline `clamp(2.6rem, 6.2vw, 4.6rem)`. Section headings `clamp(2rem, 4.4vw, 3.1rem)`. Buttons Figtree 700, 1rem, padding 12px 22px, radius 12px (hero CTAs 14px).

Shape: cards **28px** radius with a soft shadow `0 24px 60px -24px rgba(7, 51, 43, .25)`. Buttons 12px radius (hero CTAs 14px). Spacing 4px increments, 8px base.

Photography: the website's five photos stay on the website. Other surfaces keep their own imagery. The style is typography, colour, radius, shadow and card/section treatment — not the same photos.

## What a restyle is (and is not)

- Style only: typography, colour, radii, shadows, button/card treatment, section patterns.
- No behaviour change, no flow change, no copy change.
- All existing content rules still apply: no dollar amount for Linica, no testimonials, no ratings, no Schedule 4 product names, Phase 2 AI concept-only, cosmetic workflow in development.

## Per-surface status

| Surface | Repo | Issue | Status |
| --- | --- | --- | --- |
| Main website (linica.org) | ng-linica-admin | #89 | Rebuild to match the design; the reference implementation. Defines the tokens in shared styles. |
| Admin app UI | ng-linica-admin | #90 | Starts after #89 merges; reuses its tokens. |
| Booking app | fe-fltr-linica | #96 | Restyle in progress. |
| Inventory app | fe-fltr-inventory | #42 | Restyle in progress. |
| Cosmetic workflow | linica-cosmetic | #29 | Planning note only; uses this system when built. |

Parent tracking issue: linica #32.

## Sources

- The approved website design: `linica-website` artifact (exported design file held in the workspace as `Linica_Website.html`).
- The old PNG mockups in `decommissioned/booking-app/` and `decommissioned/inventory-app/` remain the source for the functional tokens (error, success, warning surface) and for anything the website design does not define.
- The HTML prototype viewer in `decommissioned/prototype/index.html` uses rose `#BD7779` and canvas `#F7F5F2` for the viewer chrome only. Do not implement them as product tokens.
