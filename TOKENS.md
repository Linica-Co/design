# Linica foundation tokens

This document maps the roles in [`tokens.json`](tokens.json) to the screens that prove them. It does not restyle either Flutter app.

**Design-system update, Dec 2026 (Dee, 2 Dec 2026; parent linica #32):** the brand tokens now come from the approved website design (`linica-website` artifact), not from the PNG mockups. Where a mockup measurement disagrees with the website design on a brand token, the website design wins and the supersession is recorded on that entry. The mockups remain the source for the functional tokens (error, success, warning surface) and for anything the website design does not define. The cross-surface guide — the decision, the token summary, what a restyle is and is not, per-surface status — is in [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md).

Export scale: every PNG in `decommissioned/booking-app/` and `decommissioned/inventory-app/` is 188px wide. The Adobe XD artboards are 375px wide (scale 375/188 ≈ 1.9947). Values below are either exact samples from those PNGs, the 4/8 spacing rule from the historical README, values from the approved website design, or an explicit `TODO`.

The historical README (commit `f1e3b92`, the text issues #1–#3 refer to) recommended a soft rose/coral primary, teal or graphite accents, off-white surfaces, charcoal text, and an 8px spacing base. The current README dropped that section when the clickable prototype was added on 18 November 2026. Where the mockups and that written direction disagree, the mockups win and the disagreement is called out. Rose/coral is **not** published as a token: it does not appear in the product PNGs. (The `rose` pastel `#f9ecec` in the design system is a section fill from the website design, not the historical rose/coral primary.)

The HTML prototype viewer in `decommissioned/prototype/index.html` uses rose `#BD7779` and canvas `#F7F5F2`. Those colours style the viewer chrome only. Do not implement them as product tokens.

## Colour

| Role | Value | Dark | Screen that proves it | PNG / source |
| --- | --- | --- | --- | --- |
| `primary` | `#0b6e5d` (deep teal) | `#2ea98d` | Approved website design — primary button fill, hero accents | Website design (`Linica_Website.html`). Supersedes `#156571`, the exact header fill on the sign-in PNGs. The apps' themes still use `#156571` and are being restyled under linica #32. Dark button text is dark ink `#12211d` (5.69:1); white text on dark teal is 2.93:1 and fails AA (design #15). |
| `tealBright` | `#0e8a74` | `#2ea98d` | Approved website design — hover / bright teal | Website design. Collapses with `primary` in dark (design #15, D5). |
| `tealDeep` | `#07332b` | `#0d5c4b` | Approved website design — dark panels, deep backgrounds | Website design |
| `tealDeep2` | `#0a453a` | `#0d5c4b` | Approved website design | Website design. Collapses with `tealDeep` in dark (design #15, D5). |
| `ink` / `text` | `#12211d` | `#edf4f0` | Approved website design — body text | Website design. Supersedes the mockup-measured `#000000` (solid headline/body fill in the PNGs). |
| `ink2` | `#43554f` | `#b7c8c0` | Approved website design — secondary text | Website design |
| `ink3` | `#6d8078` | `#8ba398` | Approved website design — tertiary text | Website design |
| `line` | `#dde7e2` | `#27382f` | Approved website design — borders, dividers | Website design |
| `page` | `#ffffff` (= `bg`) | `#070c0a` | Outermost backdrop | Booking rethink prototype dark palette (design #15). New token; in light it equals `bg`. |
| `bg` | `#ffffff` | `#0d1512` | Approved website design — page background | Website design |
| `bgSoft` | `#f4f8f6` | `#0d1512` | Approved website design — soft section background | Website design. Collapses into `bg` in dark (design #15, D1). |
| `mint` | `#e3f2ec` | `#173528` | Approved website design — pastel section fill | Website design |
| `sky` | `#e6eff7` | `#17293c` | Approved website design — pastel section fill | Website design |
| `sand` | `#faf0e3` | `#3a3018` | Approved website design — pastel section fill | Website design |
| `rose` | `#f9ecec` | `#3c2721` | Approved website design — pastel section fill | Website design |
| `chip` | `#eef4f1` | `#1c2a22` | Approved website design — chip / ghost-button fill | Website design. Surface-2 in dark (design #15, D5). |
| `accent` | `TODO` — sky blue, antialiased only | `TODO` | Clinic/location labels (“KPA - HQ @ Parkdale”) | [`decommissioned/booking-app/select-nurse.png`](decommissioned/booking-app/select-nurse.png), [`decommissioned/booking-app/review-pay.png`](decommissioned/booking-app/review-pay.png), [`decommissioned/booking-app/treatments.png`](decommissioned/booking-app/treatments.png). Stays TODO in dark too (design #15, D6). |
| `surface` | `#FFFFFF` | `#16211b` | Page fill on interior booking and inventory screens | [`decommissioned/booking-app/treatments.png`](decommissioned/booking-app/treatments.png), [`decommissioned/booking-app/review-pay.png`](decommissioned/booking-app/review-pay.png), [`decommissioned/inventory-app/overview.png`](decommissioned/inventory-app/overview.png) |
| `card` | `#ffffff` | `#16211b` | Card fill | Same as `surface` in both modes (design #15). New `tokens.json` key. |
| `error` | `#E33C3C` | `#f0938c` | Temperature warning icon and out-of-range bar | [`decommissioned/inventory-app/reports.png`](decommissioned/inventory-app/reports.png), [`decommissioned/inventory-app/report-outside-temps.png`](decommissioned/inventory-app/report-outside-temps.png). Dark value is error text / icons; do not use light `#E33C3C` as dark text (4.39:1, fails AA). |
| `error` | `#E33C3C` (Cancel samples `#E33F3F`) | `#f0938c` | Cancel control on an upcoming appointment | [`decommissioned/booking-app/current-services-name-4.png`](decommissioned/booking-app/current-services-name-4.png) |
| `success` | `#00CC99` | `#00CC99` | “5% increase in usage this week” and in-range temperature | [`decommissioned/inventory-app/reports.png`](decommissioned/inventory-app/reports.png). Unchanged in dark (8.91:1 on bg). |
| `warning` (ink) | `#9a6a12` (provisional) | `#e0aa4e` | “LOW UN-ALLOCATED STOCK” chip label and icon | [`decommissioned/inventory-app/overview-low-un-allocated-stock.png`](decommissioned/inventory-app/overview-low-un-allocated-stock.png). Light value is provisional from the booking rethink prototype (light `--amber`); confirm in the Adobe XD specs (design #15, D4). |
| `warningSurface` | `#EFECD9` | `#3a3018` | Fill of that low-stock chip | [`decommissioned/inventory-app/overview-low-un-allocated-stock.png`](decommissioned/inventory-app/overview-low-un-allocated-stock.png) |

Supporting fills, not substitutes for the required roles: `errorSurface` `#FAD8D8` (dark `#3c2721`, rose) on [`decommissioned/inventory-app/report-outside-temps.png`](decommissioned/inventory-app/report-outside-temps.png); `successSurface` `#CCF5EB` (dark `#173528`, mint) on [`decommissioned/inventory-app/reports.png`](decommissioned/inventory-app/reports.png); `surfaceSubtle` `#FAFAFA` (dark `#1c2a22`, surface-2) on treatment cards in [`decommissioned/booking-app/treatments.png`](decommissioned/booking-app/treatments.png).

Open questions:

- **Accent:** what is the exact sky-blue hex for location labels in the Adobe XD specs? PNG samples include `#228CFF` and `#278EFF` plus mid-blues from antialiasing. `#027BFF` has been mentioned in app design-parity notes but was not a solid sample in these exports and is not used here.
- **Warning ink:** the light value is provisionally `#9a6a12` from the booking rethink prototype (design #15, D4) — still to confirm against the Adobe XD specs.

## Spacing, radius, elevation, type

| Token | Value | Proving screen / rule | PNG or source |
| --- | --- | --- | --- |
| Spacing scale | 4px increments, 8px base | Historical README foundation rule | Commit `f1e3b92` |
| `radius.card` | `28px` | Approved website design — cards | Website design (`--radius: 28px`). Resolves the earlier TODO. |
| `radius.button` | `12px` | Approved website design — `.btn` | Website design (base `.btn` border-radius 12px, padding 12px 22px; hero CTAs `.hero-ctas .btn` are 14px). Resolves the earlier TODO; the slot-chip observation was not the button token. Corrected Dec 2026 (design #12) — PR #11 had written 14px from the hero-CTA rule. |
| `elevation.card` | Soft shadow `0 24px 60px -24px rgba(7, 51, 43, .25)`; dark `darkShadow` `0 24px 60px -24px rgba(0, 0, 0, 0.5)`, `darkShadowSm` `0 4px 14px rgba(0, 0, 0, 0.4)` (design #15) | Approved website design — cards | Website design. Supersedes the mockup finding of `0` (hairline border, no drop shadow); the hairline border remains alongside the shadow. |
| Type `body` | Figtree, 17px | Approved website design | Website design |
| Type `headline` (hero) | Figtree, `clamp(2.6rem, 6.2vw, 4.6rem)` | Approved website design — `.hero h1` | Website design |
| Type `sectionHeading` | Figtree, `clamp(2rem, 4.4vw, 3.1rem)` | Approved website design — `.sec-head h2` | Website design |
| Type `button` | Figtree 700, 1rem | Approved website design — `.btn` | Website design |
| Type `label` / mono | IBM Plex Mono 500/600, 0.78rem | Approved website design — `.mono` | Website design. Fonts are loaded from Google Fonts on web; via the google_fonts package (or bundled files) in Flutter. |

A developer can use `color.surface` `#FFFFFF` and the card shadow above without guessing those values. Do not guess `accent`; it remains `TODO`. Warning ink is provisionally `#9a6a12` pending Adobe XD confirmation (design #15, D4).

## Current app themes are not canonical

Do not copy the following into `tokens.json` as brand tokens. These are the old themes the restyles are replacing (linica #32: fe-fltr-linica #96, fe-fltr-inventory #42, ng-linica-admin #89/#90). Some values happen to match the mockups because the apps have already started adopting measured colours; that does not make the app themes the source of truth.

### Booking app (`fe-fltr-linica`)

Shared theme, `lib/theme.dart` `LinicaColors` on `main`:

- surface `#FFFFFF`
- ink `#000000`
- brand `#156571`
- border `#DBDBDB`
- subtle `#EFEFF2`

The issue text described a black app bar and a cyan accent. That is no longer the shared theme. Cyan remnants remain in `lib/screens/booking/booking_calendar.dart` (`Colors.cyan.shade700`), `lib/helpers/dialog.dart` (`Colors.cyan`), and `lib/components/photo_component.dart` (`Colors.cyan.shade900`). Those leftovers are not brand tokens.

### Inventory app (`fe-fltr-inventory`)

Shared theme, `lib/theme/inventory_theme.dart` `InventoryTheme` on `main`:

- brand `#156571`
- ink `#12131A`
- muted `#59616A`
- border `#DBDBDB`
- subtle `#EFEFF2`
- warning `#8B3700` and warning surface `#FFF3DF`
- danger `#AE2424`
- scaffold white, primary actions black

The issue text cited background `0xFF0B232F` and accent `0xFF1E8B7E`. Those hex values are no longer in the shared theme. The current warning and danger hexes also do not match the PNG solids `#EFECD9` / `#E33C3C` and must not be copied forward as brand tokens.

Neither app is restyled in this issue.

## Cosmetic app dark mode (13 Dec 2026)

The cosmetic workflow app (linica-cosmetic) uses the dark values above unchanged: no token was added or changed for it. Its confirmed shell, the dark palette as used there, the measured WCAG contrast and the System / Light / Dark theme-switch behaviour are in [`cosmetic/confirmed/cosmetic-confirmed-design.md`](cosmetic/confirmed/cosmetic-confirmed-design.md).

