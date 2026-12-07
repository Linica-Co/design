# Admin UI rethink — Linica admin app (ng-linica-admin)

**Date:** 2 Dec 2026
**Status:** Design proposal only. No code, no PR, no issue filed from this document.
**Scope:** the whole admin UI — layout, navigation, information architecture, key screens. The token restyle (PR #92, merged) is done and is **not** what this is about; the visual language stays exactly as the design system defines it (Linica-Co/design `DESIGN_SYSTEM.md`: Figtree + IBM Plex Mono, primary teal `#0b6e5d`, 28px card radius, soft shadow, mint/sky/sand/rose). This rethink changes **what is where and how the work flows**, not the tokens.

**Ground rule for this proposal:** nothing in it invents user data, prices, business figures or clinical content, and nothing contradicts Dee's product decisions (customers pay nothing; subscriptions nurses/clinics only; booking app holds no health information; cosmetic workflow is not being built right now; no S4 product names on customer-facing screens). Where a proposed screen needs data the API does not yet expose, the proposal says so and names the issue that gates it — it does not pretend the data exists.

---

## 1. What is wrong with the current admin UI

Evidence is from the live code on main (`Linica-Co/ng-linica-admin`, read 2 Dec 2026). File references are `src/app/...` unless stated.

### 1.1 The navigation is hidden, flat, and it lies about permissions

- **The primary nav starts closed.** `home.component.html` renders the sidenav with `opened="false"`, so on a desktop command-centre app the whole navigation is behind a hamburger click. A nurse opening the app sees a toolbar and an empty content area until she opens the menu. The shell also has no way to pin the nav open — `isExpanded` is hard-coded `true` and there is no collapse control; the only control is the hamburger that hides everything.
- **The nav is a flat list of nouns, not a workflow.** `home.component.ts` builds one ungrouped list: Home, Bookings, Treatments, Bundles, Clinics, Reports, Nurses, Customers, Products, "Review change requests". There is no grouping (daily work vs catalogue vs people vs admin), no counts except the admin review badge, and no indication of where you are beyond the route. The labels are database entities, not jobs: "Products" reads as stock but is a catalogue (see 1.5); "Reports" is really "booking counts" (see 1.6).
- **The menu disagrees with the routes.** `docs/ux/feature-map.md` (on main) records this precisely: the menu offers **Nurses to Clinic although the route denies Clinic** (guard returns `false` + snackbar), and **hides Nurses from Nurse although the route allows Nurse**. The menu is a second, wrong permission system sitting on top of the real one.
- **The nurse's actual daily workspace has no nav entry at all.** The `operations` module (`/operations`) is the confirm/decline inbox, the 7-day reconfirm queue, the appointment workspace with day-of checklist, clinical notes and before/after photos — the closest thing the admin has to a working day. Nothing links to it: not the sidenav, not the dashboard, not the bookings list. It is reachable only by typing the URL. Meanwhile the dashboard and the bookings list both show the same appointments a third and fourth way, and none of the four views links to the others.
- **Customers are admitted to the shell.** `home.component.ts` has an `isCustomer()` branch and serves Customers a Home + Bookings menu. Dee's decision is that admin is staff-only (nurses, clinics, admins). A customer session in the admin shell is a wrong turn that should not exist; the booking app is the customer surface. (Also noted in the #81 design audit as finding A2.)

### 1.2 The dashboard is today-only and passive

`_component/dashboard/dashboard.component.html` + `.ts`: a heading ("Today · Tue 2 Dec"), a one-line summary (N appointments today · N upcoming), a "Next appointment" card, and a list of today's appointments. That is the whole screen.

What it cannot do:
- **No week.** A nurse cannot see tomorrow, or Friday, without leaving for the bookings search — which requires a date and a treatment before it shows anything.
- **No "needs me".** Pending confirmations, the reconfirm queue, fridge alerts and expiring lots are invisible here. The only attention signal in the whole shell is the admin's change-request badge, buried in the closed nav.
- **No actions.** The next appointment has one action: "View booking", which opens the booking edit form — not the appointment workspace where the actual work (confirm, checklist, notes, photos) happens. Nothing on the dashboard confirms, declines, rebooks or starts anything.
- **No stock, no money, no week.** Stock status does not exist in the shell at all yet (see 1.5); revenue does not exist anywhere in the product (honestly stated on the Reports screen). The dashboard therefore answers exactly one question — "what time is my next appointment" — and the bookings list answers the same question again.

### 1.3 Bookings is a search form, not a diary

`booking/list/list.component.html`: an accent toolbar ("Bookings - Search" + Add), a search card with five fields (date **required**, treatment, nurse, clinic, customer), a Search/Reset pair, a text filter, then a `mat-table` with columns **Booking Id, Date, Title, Time**, edit/delete icons.

- **There is no calendar.** Every competitor in the research ships a calendar as the primary booking view (Timely: calendar + online booking; Fresha: multi-calendar; Cliniko: diary; Pabau: diary). Linica's admin makes the nurse *search* for her own diary, one date at a time, with a mandatory date and a mandatory treatment.
- **The table hides the people.** No client-name column (the row shows the booking *title*, and the client name is only resolved by a separate customer lookup), no nurse column, no status column. A nurse scanning for "who am I seeing, for what, confirmed or not" cannot tell from this table.
- **No confirm/decline here.** Confirm/decline exists only in the unlinked operations inbox. The bookings table offers edit (opens the long add/edit form) and delete (no confirmation — see 1.7).
- **The add/edit form is one long undifferentiated form** (`booking/add-edit/add-edit.component.html`): treatment, nurse, clinic, customer, date, start time, available slots — all as dropdowns in a single column, with Save at the top of the toolbar. It is a database record editor, not a booking flow.

### 1.4 Six identical CRUD lists, and the same screen six times over

Treatments, Bundles, Clinics, Nurses, Customers, Products are the same screen with a different noun: accent toolbar + title + Add, then a `mat-table` with image, name, phone, email (or title/about/fee) and edit/delete icon buttons. Consequences:

- **Nothing signals importance.** A treatment (the thing the business sells, edited weekly) looks exactly like a clinic branch (configured once). Daily work and once-off configuration are indistinguishable.
- **Products is not stock.** The product list shows catalogue fields — name, description, quantity, unit, min/max temperature, Live status (`product/list/list.component.html`). "Quantity" here is a catalogue field, not a balance; there is no lots table, no usage, no fridge, no expiry in the shell. A nurse looking for "how many vials do I have left" finds a catalogue entry instead. (The feature-map is explicit: "Catalogue quantity/unit are not operational stock balances. Do not rename Products to Inventory.")
- **Bundles is a top-level section for a sub-concept.** A bundle is a package of treatments. It gets the same weight in the nav as Bookings, while the appointment workspace — the actual work — gets none.
- **To see one nurse you visit four screens.** Relationships are 18 separate `modify-*` routes (`nurse/edit/:id/clinic`, `nurse/edit/:id/treatment`, `nurse/edit/:id/product`, `clinic/edit/:id/nurse`, …). Each is a checkbox picker on its own screen. There is no single "nurse" view, no single "clinic" view, no single "client" view. The feature-map already proposes inline link/unlink panels on a detail view; this rethink adopts that.

### 1.5 Stock does not exist in the shell yet — and when it lands it has no home

There is no `/inventory` route on main and no Inventory nav entry. PR #85 (issue #71, reviewed and approved, unmerged draft awaiting tests/CI) adds a lazy `/inventory` route with Usage / Temperature / Stock tabs, an add-fridge form and a stock-scope notice. That content is real and should land — but as currently placed it would be a seventh identical list screen hanging off the nav, with its own tabs, while the *alerts* it produces (fridge out of range, expiring lots) have nowhere to surface on the dashboard. Stock needs to be a first-class section with an alerts layer, not another tab set.

### 1.6 Reports is booking counts, and it lives in the wrong place

`booking/reports/reports.component.html`: date-range pickers, four summary cards (Bookings, Booked hours, Customers, Rebooking rate), "Bookings by treatment" and "Bookings by provider" tables, a rebooking paragraph, and two honest notes: no revenue figure exists ("Linica does not record payments yet") and utilisation is booked time only (no capacity data). It is a decent booking report. It is not a business report: no revenue (gated on payments, ms #110), no no-show rate (no `NO_SHOW` status exists anywhere — the #77 gate), no product cost, no per-nurse/per-clinic performance, no export button. And it lives at `/booking/reports`, so it reads as a sub-page of booking search rather than the place a clinic owner goes to understand the business. Business reporting has its own follow-on (ms #126, filed from the #77 gate check); the admin side should be a Reports section, not a booking tab.

### 1.7 Forms: no view mode, no delete confirmation, validation defects

From `docs/ux/feature-map.md` (on main): every record is viewed by opening its edit form; there is no read-only detail view. Generic delete has **no confirmation**, marks a record deleting and filters the local list without updating the data source, so the visible row can go stale. The add/edit mixin resets `loading` immediately after calling an unawaited async save, so it does not prevent repeat submission. Validation defects are documented (mismatched error keys, email/password checks keyed on `controlType`, no dirty-form guard, no field-level saving feedback). A rethink that keeps these forms as-is keeps the most dangerous interactions in the product exactly as they are.

### 1.8 Login still offers open self-registration

`account/login/login.component.html`: "New Member? Register" opens the registration bottom sheet, which offers Clinic / Nurse / Customer self-registration. Dee's decided sign-up model (linica #31, 2 Dec 2026) is the opposite: booking sign-up is always Customer; nurses and clinics sign up from the admin app **only after being asked/approved first**; the inventory app is sign-in only. The login screen still sells the old model. (The fix belongs to #31's API work, but the UI must change with it — see §6, decision 3.)

### 1.9 No way to find anything, and no way to know something needs you

The top bar holds the app name, the user's name + role, a profile icon and a logout icon — and nothing else. There is no global search (client? booking? treatment?), no alerts/notifications surface, no recently-viewed, no pending-work count. The shell knows things need attention (pending confirmations, pending change requests, fridge readings outside range) and tells the user about none of them except one badge on a nav item inside a closed drawer.

### 1.10 The shell and the website are two products joined by a URL

The public website (`/`, the reference implementation of the design system) sits outside the shell and outside `AuthGuard`; an authenticated user visiting `/` sees the marketing site, not their dashboard. That separation is correct — but the visual and navigational join is absent: nothing in the shell links back to the public site, nothing on the site (for a signed-in nurse) links into the app, and the shell still reads as default Material with tokens applied, while the website reads as Linica. The rethink does not redesign the website; it makes the shell feel like the same product (same header pattern, same card/section language, same "Linica is live" wayfinding).

---

## 2. Proposed information architecture and navigation

**Principle: organise around the nurse's day, not the database.** The current nav lists entities. The new nav lists jobs, in the order a nurse does them: *what needs me today → who am I seeing → who are my clients → what do I sell → what stock do I have → who works here → how is the business doing → what needs a decision.*

### 2.1 Primary navigation (left rail, always visible on desktop)

The rail is **open by default on desktop** (the `opened="false"` default goes), labelled, grouped with section headings, and collapsible to icons only by an explicit control — not hidden by default. Every entry shows a count badge where there is genuinely something pending; badges are counts of *work*, not decoration. The nav is generated from the user's role so it **never offers a destination the route will deny** (fixing the feature-map's menu/route mismatch as part of the rebuild, not as a separate ticket).

| Group | Entry | Route (kept where it exists) | Who sees it | Badge |
|---|---|---|---|---|
| **Today** | Today | `/dashboard` (redesigned, §3) | Everyone signed in | — |
| **Today** | Diary | `/booking` (redesigned, §4.1) | Everyone signed in | Unconfirmed bookings |
| **Clients** | Clients | `/customer` (redesigned, §4.5) | Nurse, Clinic, Admin | — |
| **Offer** | Treatments | `/treatment` (redesigned, §4.3) | Nurse, Clinic, Admin | — |
| **Offer** | Stock | `/inventory` (new home for PR #85's content, §4.2) | Nurse, Admin; Clinic scoped (see note) | Fridge alerts + lots expiring ≤ 7 days |
| **People** | People | `/nurse` + `/clinic` as two tabs (§4.5) | Nurse (own), Clinic (own), Admin (all) | — |
| **Business** | Reports | `/reports` (moved out of `/booking/reports`, §4.4) | Nurse, Clinic, Admin | — |
| **Admin** | Review | `/product/review` (admin only) | Admin | Pending change requests |
| **Admin** | Settings | `/profile` + account settings | Everyone signed in | — |

Notes on the moves:

- **Bundles stops being top-level.** It becomes a tab inside Treatments (§4.3). A bundle is a package of treatments; it does not deserve the same weight as the diary.
- **Products stops being top-level.** The product catalogue becomes the **Catalogue tab inside Stock** (§4.2): the catalogue is the list of *things you hold stock of*, and the admin review queue for catalogue changes sits next to it, where the person reviewing it is already looking at stock. This follows the feature-map's warning not to rename Products to Inventory — the section is Stock; Catalogue is a tab within it.
- **Operations stops being a hidden module.** Its content is re-homed, not deleted: the confirm/decline inbox and reconfirm queue become part of Diary and Today (§3, §4.1); the appointment workspace becomes the appointment detail view opened from either (§4.1); note templates move to Settings (and stay reachable from the workspace).
- **Customers becomes Clients.** Same route, new name: in the admin the nurse's job is "my clients", and one client record (bookings, notes, photos, plans) replaces the current split between the customer list, the booking edit form and the workspace.
- **Reports moves out of booking.** Old URL `/booking/reports` redirects to `/reports`; no other URL changes. The feature-map's rule stands: retain old URLs and relationship deep links throughout migration.
- **Clinic and Stock scope stay as the API enforces them.** The #71 gate check found `/stock/*` is Admin or owning Nurse only — Clinic gets 403. The Stock entry for a Clinic role therefore shows the clinic's own fridges and temperature (which the API allows) with an explanatory notice where lot data is out of scope, exactly as PR #85 already does; whether Clinic should see stock via a clinic-scoped endpoint is an owner/API question for ms #89, not something this rethink invents.
- **Customer sessions leave the shell.** No Customer menu, no Customer routes in the shell. A customer who lands on the admin app is sent to the booking app. This implements Dee's staff-only decision; it is not a new policy.

### 2.2 Top bar

The top bar stops being a nameplate and becomes the wayfinding + alert surface:

- **Left:** Linica mark + the current section name (so a nurse always knows where she is — the current shell has no page title outside the toolbar of each screen).
- **Centre:** global search — one box, clients / bookings / treatments / stock by batch. (Search is UI over endpoints that exist: customer lookup, booking search, treatment list, stock lots. No new backend is assumed.)
- **Right:** an alerts bell with a count (unconfirmed bookings, fridge out of range, lots expiring ≤ 7 days, pending change requests for admins) opening a single "Needs attention" list; then the user menu (name + role + clinic, Profile, Sign out). The bell replaces the scattered badges: one place where the shell says "this needs you".

### 2.3 Page pattern (applies to every screen)

Every screen follows the same shape, taken from the website design's section language rather than from Material defaults:

- A page header: section title in Figtree 700, a one-line plain-English description of what the screen is for, and the primary action on the right (e.g. "New booking"). No more accent-coloured `mat-toolbar` as a page title — the toolbar-as-heading is the single most repetitive visual tic in the current app (every list screen opens with one).
- Content in 28px-radius cards on the soft background (`bgSoft #f4f8f6`), with the pastel fills (mint/sky/sand/rose) used to separate *kinds* of content, not to decorate: e.g. mint for "today", rose for "needs attention", sky for "reference/catalogue".
- Numbers that identify things (booking references, batch/lot codes, fridge IDs) render in IBM Plex Mono, per the design system.
- Every list has a real empty state ("No appointments today — the diary is clear" rather than a blank table) and every destructive action confirms before it runs.
- Every record has a **view mode**: a read-only detail view first, with Edit as an action — not edit-as-the-only-way-to-see.

---

## 3. The redesigned dashboard — "Today"

**Landing page for every role. Answers one question: what needs me this morning, in order.**

Layout (desktop, top to bottom; single column that narrows to the same order on a small screen):

1. **Next appointment — the hero card.** The next appointment that has not finished yet, large: time range, client name, treatment, clinic/room if known, status tag (Confirmed / Waiting for confirmation / Declined). Actions on the card, not buried: **Open workspace** (the appointment detail view, §4.1), **Confirm** / **Decline** inline when pending. Today's dashboard already has this card; the change is that its actions do the work instead of opening an edit form.
2. **Needs attention — a rose-tinted strip, only when non-empty.** One row per item, each a link to where it is fixed:
   - Unconfirmed bookings (count → Diary, filtered to unconfirmed).
   - Fridges out of range, or with no reading today (count → Stock → Fridges).
   - Lots expiring within 7 days, or expired with units left (count → Stock → Lots).
   - Change requests to review (admin only, count → Review).
   - Nothing pending → the strip does not render at all. An empty "all clear" line replaces it ("Nothing needs you — the diary, fridges and stock are all clear").
3. **Today's diary — a timeline, not a list.** Appointments as a vertical timeline with time on the left (09:00–10:00, 10:30–11:30…), client + treatment + status on the card, tap to open the workspace. Gaps are visible as gaps — a nurse can see at a glance where the day has space, which a plain list never shows. Each row shows the confirm state; past appointments are dimmed, not deleted.
4. **This week — seven day-chips.** One chip per day (Mon 7 … Sun 13), each showing the appointment count; today is highlighted; tapping a chip opens Diary on that day. This replaces the dashboard's current blindness beyond today.
5. **Quick actions — a row of four buttons, always visible:** New booking · Add client · Log stock use (→ Stock → Usage) · View reports. These are the four things a nurse reaches for between appointments; today they are 2–4 clicks away in three different sections.

**What the dashboard deliberately does not show:** revenue (none is recorded — the Reports screen's honest note stays the policy: no invented figures), marketing, or AI features that do not exist. When payments land (ms #110) a "today's takings" figure can join the hero card; until then the dashboard does not pretend.

**Borrowed, with credit:** the "what needs me first" ordering is the pattern every serious competitor uses as its home screen — Pabau's "one system" dashboard that leads with the day's diary and outstanding items; Timely and Fresha lead with the calendar/day view, not with entity lists; DappleOS's LIN-style "today's priorities, unfinished work and expiring stock in view" (Rytura's LIN companion is described the same way in the re-check report). Linica's version is narrower on purpose: it surfaces only things Linica actually knows (bookings, fridges, lots, change requests).

---

## 4. The redesigned screens

### 4.1 Diary (Bookings) — calendar first, list second

**Today the bookings screen is a search form. The redesign makes it a diary.**

- **Primary view: week calendar.** A week grid (Mon–Sun, time down the side) with appointment blocks coloured by status: teal for confirmed, sand for waiting for confirmation, rose for declined, ink-outline for completed. Drag is out of scope (no backend for it); click a block to open the appointment workspace; click empty space to start a new booking at that time. Day view is the same grid for one day. This is the Timely/Fresha/Cliniko pattern: the diary *is* the bookings screen, and search is the secondary view.
- **Secondary view: list.** The current search table survives as the list view, with the columns fixed: **Time · Client · Treatment · Nurse · Status · Actions** — client name instead of booking title, nurse instead of nothing, status instead of nothing. Booking Id moves to the detail view (mono, per the design system). Filters become chips, not five mandatory dropdowns: status (All / Waiting / Confirmed / Declined / Completed), nurse, clinic, treatment; plus free-text search by client name. Date is no longer required — the list defaults to the current week.
- **Confirm / decline inline.** Each unconfirmed row and each calendar block has Confirm and Decline buttons that call the same endpoints the operations inbox already uses (ms #22). The inbox's reconfirm queue (confirmed bookings in the next 7 days) becomes a filter chip ("Due a reconfirm") on the Diary, not a separate screen.
- **Appointment workspace (the detail view).** This is the current operations workspace, promoted: header with client, treatment, time, status and Confirm/Decline; the day-of checklist (derived, as now); clinical notes + recommendations with templates; before/after photos (private, download only, as now). It is opened from Today, from the calendar, and from the list — one destination, three doors. The workspace's "Back to inbox" becomes "Back to Diary". Nothing about its content changes; only where it lives.
- **New booking flow.** The current add/edit form becomes a stepped flow with the same fields: 1 Client (search or add) → 2 Treatment → 3 Nurse & clinic → 4 Date & slot (available slots as now). Each step is one question; the summary is shown before saving. The existing form's fields and payloads do not change.

### 4.2 Stock — a first-class section (re-homing PR #85)

**Today stock does not exist in the shell; the catalogue pretends to be stock. The redesign gives stock its own section with five tabs, built on PR #85's content plus an alerts layer it does not yet have.**

- **Overview (landing tab).** The alerts, as cards: fridges out of range right now; lots expiring ≤ 7 days; expired lots with units left; low un-allocated stock. Each card links to its tab. This is the tab the Stock badge in the nav counts from. (Borrowed: AestheticsOS's per-room fridge checks with excursion alerts and audit-ready PDF; DappleOS's daily reconciliation view. Linica already logs the readings — the Overview turns the log into a glance.)
- **Lots.** Table: product, batch/lot (mono), expiry, units remaining, fridge, status — including Recalled and Quarantined where the API reports them (ms #89 recall slice, ms #90 quarantine block). Expired lots cannot be used (as the inventory app already enforces). A lot row opens the lot's usage history.
- **Usage.** The ledger, as PR #85 builds it: date, product, batch, category (patient use / self-use / breakage / loss / wastage / disposal), customer + prescriber where the use was on a patient (flowing from the consult approval, never typed in — per Dee's decision), recorded by. Default range last 30 days, type filter, load-more. This is the bookkeeping an auditor asks for; the tab's job is to make it producible in one click, not to decorate it.
- **Fridges.** One card per fridge: latest reading with in/out-of-range state, 7-day history, outside-only toggle, add-fridge form — as PR #85 builds it. The Strive for 5 wording stays verbatim ("Twice-daily checks and continuous logging follow Strive for 5 (vaccine guideline) as good practice for refrigerated injectables — not a legal requirement for these medicines").
- **Catalogue.** The current Products list (name, description, unit, temperature range, Live status) plus, for admins, the change-request review queue next to it (approve/reject with the live-vs-proposed diff, as the review screen already does). Nurses see the catalogue and their own pending requests; only admins approve. The "Requests" button on the product list becomes a tab, not a separate route.
- **Exports.** PDF / CSV / Excel export buttons on Usage and Fridges, wired when ms #91 lands. Until then the buttons are absent, not disabled with a dead click — the shell does not promise what the API cannot do. (The export format rules already decided apply: category, where used, customer name + prescriber where applicable, comment for breakage/self-use.)

### 4.3 Treatments (+ Bundles) — one catalogue, two tabs

- **Treatments tab: a card grid, not a table.** Each treatment is a card: image, name, fee, duration, and the products it uses + the clinics/nurses offering it (counts, linked). A grid is the right shape here because a nurse *browses* treatments to check what she offers and at what price; a table is the right shape for auditing, and this is not auditing. Search and a sort (name / fee / duration) sit above the grid.
- **Bundles tab: the same grid, one level down.** Each bundle card shows its title, fee, and the treatments inside it (names, not IDs). Creating a bundle is "pick treatments, set a fee" — the current bundle editor's fields, grouped, with the treatments visible on the card rather than only in the editor.
- **Detail view per treatment/bundle.** Read-only first: identity, pricing, duration, linked products (with the quantities/units the treatment uses), linked clinics and nurses — with inline Link/Unlink panels replacing the six `modify-*` routes for this entity. Edit is an action from the detail view, and the edit form is grouped into sections (Basics / Pricing & duration / Products / Clinics & nurses) instead of one long dynamic form.
- **No S4 names anywhere customer-facing.** The treatment catalogue in admin is staff-only, so product names that belong to a treatment record stay here; nothing from this screen is exposed to the booking app's customer-facing treatment information. (Unchanged rule; the rethink does not move treatment data toward customers.)

### 4.4 Reports — the business view

- **Moved out of `/booking/reports` to `/reports`,** with the old URL redirecting. The screen is split into two groups: **Bookings** (the current report: totals, booked hours, customers, rebooking rate, by treatment, by provider — kept as-is, calculations unchanged) and **Business** (new, gated): no-show rate (needs the `NO_SHOW` status, the #77 gate — until it exists the section shows "No-show tracking needs a no-show status in the API" rather than a fake zero), product cost per treatment, performance per nurse/clinic, and revenue — **only when payments exist** (ms #110; until then the honest note stays, verbatim in spirit: "No revenue figure is shown because Linica does not record payments yet").
- **Date presets instead of raw pickers only:** This week / This month / Last month / Custom range. The current From/To pickers remain as the Custom option.
- **Export per report** (CSV / Excel / PDF) once ms #126 lands; absent until then, same rule as Stock.
- **Inventory reports do not live here.** They live in Stock (§4.2). Reports is the business view; Stock is the stock view. The current confusion — "is the stock report under Reports or under Inventory?" — is resolved by never putting it under Reports.

### 4.5 Clients and People — one record per person

**Clients (`/customer`, renamed in the nav only).** The list stops being a phone/email table and becomes a client directory: name, last visit, next appointment, total bookings, rebooking state. A client row opens **the client record**: identity + contact (as now), then a timeline — bookings (with status), notes and recommendations, before/after photos, and (when Product 4 exists) consents and treatment plans. This is the "one patient record" requirement (R-13 / ms #112) at the UI level: everything about a client in one place, instead of spread across the customer editor, the booking editor and the workspace. The record shows only what Linica holds; the booking app's "no health information" rule is untouched because this record is staff-only admin.

**People (nurses + clinics, two tabs on one screen).**
- **Nurses tab:** card or row per nurse — photo, name, AHPRA number, linked clinics, treatments offered, status, fee. A nurse row opens the nurse detail: identity, licence, contact, linked clinics / treatments / products (inline link/unlink, replacing `nurse/edit/:id/clinic|treatment|product`), and — for admins — the sign-up/approval state (the ask/approve step from linica #31, once the API records it).
- **Clinics tab:** name, branches, nurses, treatments offered. A clinic row opens the clinic detail with the same inline linking (replacing `clinic/edit/:id/nurse|treatment|branch`).
- **Permissions are visible, not implied.** Each person/clinic detail shows what that role can do in the admin (per the permission matrix from ng-admin #81 / ms #128, once decided). Until the matrix is decided, the detail shows the role and the routes it can reach — no invented permissions.
- **Identity is explicit.** Following AestheticX's pattern (AHPRA & ABN on every identity, interface re-tints per identity so work is never recorded under the wrong practice): the detail view always shows *whose* record this is — nurse name + AHPRA, clinic name + ABN where applicable — and the top bar always shows *who is signed in as whom*. This is cheap in the admin and is exactly what an audit looks at.

---

## 5. What stays as-is, and why

- **The public website (`/`).** It is the reference implementation of the design system and Dee approved it. The rethink does not touch its layout, copy or structure. The only change at the boundary: a signed-in nurse visiting `/` gets a "Open admin" link in the site header (a way back into the app), and the shell's top bar links back to the public site.
- **The data model, API contracts and payloads.** Nothing in this proposal renames a field, changes an endpoint, or invents a record. The rethink is UI-only; the backend work it depends on is already tracked (ms #89/#90/#91, #104, #110, #126, #127, #128).
- **The appointment workspace's content.** Checklist, notes, photos, templates — the working parts are good and already built. They move (into Diary/Today as the detail view) but are not redesigned.
- **The Reports calculations that exist.** Bookings, booked hours, customers, rebooking rate, by-treatment and by-provider tables are correct and stay. The rethink adds sections around them; it does not redo them.
- **The login flow itself.** Email + password, forgot password, validation — all stay. Only the open-registration entry changes (§1.8, decision 3).
- **The design tokens.** Figtree, IBM Plex Mono, `#0b6e5d`, 28px radius, soft shadow, pastels — unchanged. A rethink of layout is not an excuse to re-open the colour palette.
- **Role guards as implemented.** The routes' role metadata stays; the rethink fixes the *menu* to match the routes, which is a UI fix, not a permissions change. Real least-privilege enforcement remains a backend dependency (ms #128), as the feature-map already records.

---

## 6. Open decisions for Dee

These are product choices, not design choices — the proposal takes a position on each, but Dee decides.

1. **Landing page: Today or Diary?** Proposal: Today (the dashboard, §3) stays the landing page — it is the only screen that answers "what needs me". Alternative: land directly on the Diary calendar. *Dee to confirm.*
2. **Customer sessions in the admin shell: remove entirely?** Proposal: yes — staff-only, customers go to the booking app. (This matches Dee's stated decision; the open part is whether any read-only customer view should survive, e.g. a support view for admins looking at a customer's bookings — which admins can already do via the Clients record.) *Dee to confirm there is no customer use case left in the shell.*
3. **Login registration: what replaces "New Member? Register"?** Proposal: remove open self-registration from the login card and replace it with "Ask about access" (contact / about page), implementing the decided sign-up model (nurses/clinics only after ask/approve, linica #31). *Dee to confirm the wording and where the ask goes.*
4. **Where does the cosmetic workflow launch from, when it is built?** Proposal: as an action on the appointment workspace ("Start consult") plus a disabled nav entry under Today labelled "Cosmetic workflow — in development" (mirroring how the website labels it). No standalone section until it exists. *Dee to confirm — and to confirm it stays unbuilt for now.*
5. **Revenue in Reports: placeholder or omitted?** Proposal: keep the honest note and omit the figure entirely until payments exist (ms #110). Alternative: a greyed-out "Revenue — available once payments are switched on" panel. *Dee to confirm.*
6. **Catalogue under Stock, or top-level?** Proposal: under Stock as a tab (§4.2). Alternative: keep Products top-level and rename it Catalogue. *Dee to confirm.*
7. **Build order.** Proposal: (1) nav + top bar + Today dashboard, (2) Diary (calendar + list + workspace re-homing), (3) Stock re-homing (on top of PR #85 once it merges), (4) Clients + People detail views, (5) Reports move + presets. Each step is shippable on its own; none requires the others first. *Dee to confirm the order, and whether any step waits for another decision.*
8. **Permissions matrix (#81 / ms #128) is still open.** The People detail's permission display and the exact nav visibility per role depend on it (owner vs Clinic role, reception role, the five OPEN matrix cells). The nav rebuild can ship with the current route roles; the matrix refines it later. *Dee to confirm the matrix is still the gating decision, not something this rethink should settle.*

---

## 7. What this proposal deliberately does not include

- **No payments, deposits or revenue figures** — none exist; ms #110 owns that decision.
- **No reminders / waitlist / AI receptionist / AI scribe in the admin UI** — those are tracked issues (#105, #82/#83/#84, #7) with their own gates; the admin surfaces them when they exist (e.g. the reconfirm queue becomes a Diary filter when the scheduler email exists).
- **No calendar sync, no room/device booking, no availability management** — tracked (#75 calendar Phase A/B, #86 / ms #127); the Diary is designed to take them (a room column, an availability layer) without a further rethink.
- **No mobile admin.** The admin is a desktop app by Dee's decision. The shell keeps its existing mobile fallback (overlay sidenav under 600px); this rethink does not design a phone admin.
- **No dark mode for the shell.** The design system says surfaces adopt dark mode only where they already support it; the admin does not, so this rethink does not add it.

---

## 8. Sources

- **Live code (main, read 2 Dec 2026):** `src/app/app-routing.module.ts`; `src/app/_component/home/home.component.{html,ts,css}`; `src/app/_component/dashboard/dashboard.component.{html,ts}`; `src/app/booking/{booking-routing.module,list/list.component,add-edit/add-edit.component,reports/reports.component}.html`; `src/app/operations/{operations-routing.module,inbox/inbox.component,workspace/workspace.component}.html`; `src/app/{treatment,product,clinic,nurse,customer,bundle}/list/list.component.html`; `src/app/account/login/login.component.html`; `src/app/product/review/review.component.html`; `docs/ux/feature-map.md` (route inventory, menu/route mismatch, CRUD/form defects, relationship routes, proposed IA).
- **Design system:** Linica-Co/design `DESIGN_SYSTEM.md` (+ `tokens.json`): Figtree + IBM Plex Mono, primary `#0b6e5d`, 28px card radius, soft shadow, mint/sky/sand/rose, 12px button radius.
- **Competitor research (workspace, read 2 Dec 2026):** `research_notes/linica-competitor-comparison-20261128-0707/report.md` (Pabau "one system" + injection plotting + auto-deduction; Timely/Fresha calendar-first; Cliniko patient records + body charts; Clinic App "one record per patient, nothing re-keyed" + S4 guards; Aesthetic Record lot/expiry per procedure; R-13 one patient record; R-18 calendar/availability; R-20 business reporting); `research_notes/linica-competitor-recheck-20261201-1156/report.md` (DappleOS versioned roadmaps + barcode drug book + built-in video scripting + Insights Agent plain-English Q&A; AestheticsOS S4 drug book + witnessed waste + per-room fridge logs with excursion alerts + face mapping; AestheticX shared record + AHPRA/ABN on every identity + authorisations with repeats/expiry; Consentz versioned consent + photo ghosting; Ruevii S4 register tied to treatment + AI command bar; Idle room & device booking; Rytura LIN "today's priorities, unfinished work and expiring stock in view").
- **Linica decisions (from the project record):** admin is a desktop command centre for nurses/clinics/admins, customers never see it; booking app holds no health information; subscriptions nurses/clinics only, customers free; 30-day free trial then monthly subscription (amount undecided); sign-up model per linica #31; cosmetic workflow not being built right now (planning only); prescriber comes from the video consult approval, never typed in; stock-movement categories incl. LOST; PR #85 (admin inventory reports) reviewed, unmerged draft; ms #89/#90/#91/#104/#105/#110/#126/#127/#128 as cited above.
