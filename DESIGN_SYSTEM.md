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
| warning ink | `TODO` | Still open — confirm the exact mustard/gold hex in the Adobe XD specs. |

Type: **Figtree** (400/500/600/700/800) for body and headings; **IBM Plex Mono** (500/600) for mono accents (labels, numbers, codes). Body 17px. Hero headline `clamp(2.6rem, 6.2vw, 4.6rem)`. Section headings `clamp(2rem, 4.4vw, 3.1rem)`. Buttons Figtree 700, 1rem, padding 12px 22px, radius 12px (hero CTAs 14px).

Shape: cards **28px** radius with a soft shadow `0 24px 60px -24px rgba(7, 51, 43, .25)`. Buttons 12px radius (hero CTAs 14px). Spacing 4px increments, 8px base.

Dark mode: the website design defines a dark palette (prefers-color-scheme). Surfaces adopt it only where they already support dark mode; do not build dark mode as part of a restyle.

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
