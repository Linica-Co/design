# UI rethinks (2 December 2026)

Full UI rethinks of all three apps — layout, navigation and information
architecture reconsidered from scratch, not a recolour (the token restyle
already done is separate). Each `.md` file is the design spec, written from
an audit of the live code on `main`, grounded in the design system
(`DESIGN_SYSTEM.md`, `tokens.json`) and the competitor research.

- `admin-ui-rethink.md` — admin app (ng-linica-admin): nav by job, Today
  dashboard, Diary, Stock, Clients/People, Reports.
- `booking-ui-rethink.md` — booking app (fe-fltr-linica): one
  treatment-first funnel, storefront home, nurse profiles, calendar,
  confirmation.
- `inventory-ui-rethink.md` — inventory app (fe-fltr-inventory): Today,
  one Use path, lots-first Stock, Fridges, Record.

The specs carry open decisions for Dee at the end of each file; the build
stories are the GitHub issues filed from them (ng-linica-admin #97–#103,
fe-fltr-linica #100–#106, fe-fltr-inventory #44–#48, plus dummy-data
stories ms-linica-api #135, fe-fltr-linica #107, ng-linica-admin #104).

`spaces/` holds static HTML exports of the three clickable Muse Spaces
built from these specs (slugs `admin-ui-rethink`, `booking-ui-rethink`,
`inventory-ui-rethink`). The Spaces themselves live in Muse as web
artifacts and are not publicly shared; the exports are snapshots of the
Spaces as built on 2 December 2026. They are self-contained pages — open
one in a browser to click through the rethink. If a Space is edited later,
re-export it and replace the snapshot here.
