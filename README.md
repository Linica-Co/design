# Linica Design System

## Canonical UI — read this first

The canonical UI is the rethink specs at the repo root, plus the
clickable exports in [`spaces/`](spaces/):

- [`admin-ui-rethink.md`](admin-ui-rethink.md) — admin app (ng-linica-admin)
- [`booking-ui-rethink.md`](booking-ui-rethink.md) — booking app (fe-fltr-linica)
- [`inventory-ui-rethink.md`](inventory-ui-rethink.md) — inventory app (fe-fltr-inventory)
- [`cosmetic-ui-rethink.md`](cosmetic-ui-rethink.md) — cosmetic workflow app (linica-cosmetic; Flutter, desktop/tablet; future scope — photo, marking and prescriber screens are design-only until adviser sign-off)

These are the ONLY UI design source agents should build from. They are full
rethinks of all three apps — layout, navigation and information architecture
reconsidered from scratch, not a recolour — written from an audit of the live
code on `main`, grounded in the design system
([`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md), [`tokens.json`](tokens.json)) and
competitor research.

[`decommissioned/`](decommissioned/) is the archive of the pre-rethink
screens, prototype and website. Do NOT use it as a design source. If you are
an agent working on a Linica UI, build from the rethink specs above; if a
screen in `decommissioned/` disagrees with a rethink spec, the rethink spec
wins.

## App shape and delivery (decided 10 December 2026)

How each app is delivered. This is a delivery decision only — it does not
change the UI: the rethink specs above remain the only UI design source.

- **linica.org** is the entry point for the offering. Nurse, clinic and
  admin log in to the admin app from there.
- **Admin app** (ng-linica-admin) is a plain website, not a mobile app.
  Its PWA was removed (ng PR #197, for ng #78, merged 10 December 2026).
- **Booking app** (fe-fltr-linica) is mobile only, delivered as a PWA.
  No app store.
- **Inventory app** (fe-fltr-inventory) is a cut-down mobile PWA — log
  temperature, log quantity used, dashboard summary — plus the full
  inventory functionality in the admin app, enabled for nurse and clinic,
  with Admin read-only to resolve issues for them.

PWA was chosen as the mobile delivery route specifically to avoid paying
iOS/Android store fees. No store builds or Apple/Play artefacts are needed
for distribution.

Booking and inventory PWAs have real service workers (offline shell +
install support, merged fe PR #191 and fe-inv PR #74). Kill-switch workers
are not acceptable for them.

Install: the linica.org storefront offers booking + inventory PWA install
entry points with plain Apple/Android icons and "Install" wording (not App
Store / Google Play badges); Android triggers the browser install prompt,
iPhone needs Share -> Add to Home Screen guidance. In-app install buttons
(dismissible banner; Android/Chrome uses the captured `beforeinstallprompt`;
iOS Safari opens Share -> Add to Home Screen guidance) complete the install
flow (fe PR #199, fe-inv PR #80). Cross-origin limit: a button on
linica.org cannot fire `beforeinstallprompt` for booking.linica.org or
inventory.linica.org.

Open decision: whether the inventory mobile temperature/quantity logging
needs an offline queue that syncs later, for poor signal around fridges.
Shell + install first; the queue is a follow-on.

## The rethink specs (2 December 2026)

Each `.md` file is the design spec. The specs carry open decisions for Dee
at the end of each file; the build stories are the GitHub issues filed from
them (ng-linica-admin #97–#103, fe-fltr-linica #100–#106,
fe-fltr-inventory #44–#48, plus dummy-data stories ms-linica-api #135,
fe-fltr-linica #107, ng-linica-admin #104).

`spaces/` holds static HTML exports of the three clickable Muse Spaces
built from these specs (slugs `admin-ui-rethink`, `booking-ui-rethink`,
`inventory-ui-rethink`). The Spaces themselves live in Muse as web
artifacts and are not publicly shared; the exports are snapshots of the
Spaces as built on 2 December 2026. They are self-contained pages — open
one in a browser to click through the rethink. If a Space is edited later,
re-export it and replace the snapshot here.

## Design tokens

Foundation tokens for colour, spacing, radius, elevation and type live in
[`tokens.json`](tokens.json). [`TOKENS.md`](TOKENS.md) maps each token to
the screen that proves it and records where the current Flutter themes are
not canonical. Open questions are marked `TODO` rather than filled with
guessed values. The cross-surface design system — the decision, the token
summary, what a restyle is and is not, and per-surface status — is in
[`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md). Core components and states are in
[`components.md`](components.md). Route specs are in [`routes.md`](routes.md).
The accessibility checklist is in [`accessibility.md`](accessibility.md).
[`Linica Process User Flow.pdf`](Linica%20Process%20User%20Flow.pdf)
describes the overall process journey.

## Decommissioned (archive — not a design source)

- [`decommissioned/booking-app/`](decommissioned/booking-app/) — the old
  customer booking screens (19 PNGs).
- [`decommissioned/inventory-app/`](decommissioned/inventory-app/) — the
  old inventory management screens (9 PNGs).
- [`decommissioned/website/`](decommissioned/website/) — the approved
  main-website design (`Linica_Website.html`, uploaded by Dee 2 December
  2026) and its five photographs. This is the design the live site was
  rebuilt to match (ng-linica-admin #89).
- [`decommissioned/prototype/`](decommissioned/prototype/) — the old
  clickable prototype. It includes the 19 booking screens and 9 inventory
  screens, product switching, screen search, keyboard navigation, flow
  progress and enlarged image viewing.

### Opening the archived prototype

[Download the repository ZIP](https://github.com/Linica-Co/design/archive/refs/heads/main.zip).
Extract it, then open `decommissioned/prototype/index.html` in a browser.
Keep the extracted `decommissioned/booking-app/` and
`decommissioned/inventory-app/` folders alongside the
`decommissioned/prototype/` folder so the screen images load. The prototype
can also be opened from a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/decommissioned/prototype/`.

The repository is private, so downloading the ZIP requires repository
access. GitHub Pages sharing is likewise subject to this repository's
visibility and organization settings; the design screens should not be made
publicly accessible without approval.

The old hosted Adobe XD prototypes are reference only, not a design source:

- [Linica Booking App](https://xd.adobe.com/view/4e6c66a5-7d83-449f-84a2-e2997acd2607-1b3f/)
- [Linica Inventory App](https://xd.adobe.com/view/f8860247-986a-4ade-b765-bd8913df201d-add5/)
