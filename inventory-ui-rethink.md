# Inventory app UI rethink

**Repo:** `Linica-Co/fe-fltr-inventory` (Flutter, mobile, nurses only)
**Date:** 2 Dec 2026
**Status:** Design proposal only — no code changes, no PR, no GitHub issue.
**Scope:** the whole app, not a recolour. The token restyle (PR #43, merged) already applied the design system; this rethinks layout, navigation, information architecture and flows, keeping the tokens.
**Companion:** the admin UI rethink (`admin-ui-rethink.md`, running in parallel). Shared contract: same tokens (Figtree + IBM Plex Mono, teal `#0b6e5d`, 28px cards, soft shadow), same stock language (see §6), same numbers from the same endpoints — this app is the capture device, the admin is the review desk.

## How this was done

Every claim below is from the code on `main` (read 2 Dec 2026): `lib/main.dart`,
`lib/screens/overview_screen.dart` (1,122 lines), `lib/screens/reports_screen.dart`,
`lib/screens/lot_detail_screen.dart`, `lib/screens/stock_detail_screen.dart`,
`lib/screens/profile_screen.dart`, `lib/screens/signin_screen.dart`,
`lib/widgets/*`, `lib/services/inventory_service.dart`, `lib/theme/inventory_theme.dart`,
`lib/models/*`, `docs/inventory-mvp.md`, `docs/design-parity.md`.
Competitor patterns are from the research in
`~/workspace/research_notes/linica-competitor-comparison-20261128-0707/report.md` and
`~/workspace/research_notes/linica-competitor-recheck-20261201-1156/report.md`,
cited where borrowed. Nothing is invented: no user data, no stock figures, no
prices, no legal claims beyond what is already established (see the notes on
temperature routine and retention in §5).

## 1. What is wrong with the current UI, screen by screen

### 1.1 Overview — one endless scroll is the whole app

`OverviewScreen` is a single `SingleChildScrollView` holding roughly seven
concerns in one column: a "Needs attention" triage header, section jump chips,
an "Inventory Levels" summary card, a low-stock badge, an allocation donut, a
full month appointments calendar, a searchable stock list, lot group cards, an
"Individual vials" list, a reorder card, and a "Take Temperature" card at the
very bottom. The jump chips (Stock / Lots / Reorder / Appointments) exist
because the page is too long to navigate by scrolling — the navigation is a
workaround for the structure. Sections load independently and *appear or
disappear* (Lots and Reorder only render when their endpoints succeed), so the
page's shape changes between loads and a section a nurse saw yesterday can be
silently absent today, with no explanation.

There is no home. The app opens on this scroll, and the nurse's actual jobs —
log a use, check a fridge, see what is urgent, prove the record — have no
top-level home anywhere. Everything is buried inside this one scroll or under
Reports.

### 1.2 Two stock lists, two "Use" buttons, and no way to know which one is the record

The same stock is shown twice at different grains:

- **"Stock by product and nurse"** — product rows from `GET /product/stock`,
  each with a **Use** button that posts one unit to
  `POST /product/{id}/nurse/{id}/use` with no quantity, no booking, no
  category, no note.
- **"Lots by product" + "Individual vials"** — lot cards from
  `GET /stock/lots`, each with a **Use** button that posts to
  `POST /stock/lot/{id}/use`, and a **Manage** button opening the lot detail
  where units, booking and injection site can be entered.

A nurse has to know which button writes the auditable record. The lot-level
one is the one that carries batch and expiry; the product-level one is the
legacy path (ms #25 PR 1) and writes a bare deduction. Two paths to the same
ledger, one of them unlabelled, is how a bookkeeping app loses the thread.
Both lists also show people as raw ids — "Nurse 4", "Nurse unavailable" —
because the API returns ids, not names.

### 1.3 The Use flow is the app's core job and its weakest part

Logging a use is the thing a nurse does most, at the fridge or the treatment
chair, often one-handed. Today:

- The one-tap **Use** on a product row or a lot card deducts a single unit
  with no quantity, no reason and no category. The ledger gets a bare
  deduction. There is no way in the app to record **self-use, breakage or
  loss** — the movement categories are ms-linica-api #104, unbuilt, and the
  API's movement types today are only RECEIVE / USE / RECONCILE_ADJUST. The
  only place a reason can be written is the Reconcile form, which is the
  wrong tool for the job (it corrects a count, it does not log a use).
- The proper flow (lot detail: units + booking + injection site) is two taps
  away behind **Manage**, on a screen whose heading is "Use" but which also
  carries the Reconcile form — two different jobs sharing one scroll.
- There is no confirmation and no undo. A mis-tap deducts a unit and the
  only feedback is the row's counter changing. A failed post surfaces the raw
  exception in a SnackBar ("Unable to record use (404)").
- The booking picker shows booking references, never a person name, which is
  correct — but it is a full dropdown of all the nurse's bookings with no
  filtering to today, so finding today's appointment means scrolling a list
  that has nothing to do with stock.

### 1.4 The ledger has an "out" but no "in"

There is no receive-stock flow anywhere in the app. Lots carry an `INCOMING`
status in the model, the donut has an "Incoming" segment, but there is no UI
to receive a delivery, confirm an incoming lot, or add a new lot. Stock can
only decrease (Use) or be corrected (Reconcile). A drug book that cannot
record arrivals cannot reconcile: DappleOS does daily reconciliation as
opening / incoming / outgoing / closing, and AestheticsOS has an explicit
receive/open-vial step. Linica's app has the closing half of that sentence
and not the opening half. There is also no barcode or scan step anywhere —
lot codes are typed, never scanned.

### 1.5 No movement history on main

There is no ledger view. The only history in the app is the 7-day temperature
readings on Reports and the weekly usage bars. A nurse cannot answer "what
happened to this vial?" — the lot detail shows the lot's *current* state
only, no per-lot movement list. (PR #38, the #25 history/breach UI, is an
unmerged draft; until it lands, this gap stands.)

### 1.6 No alerts surface

There is no alerts list on main (PR #39, the #32 fridge/expiry alerts work,
is an unmerged draft). The only urgency signals are the "Needs attention"
counts in the triage header and status badges scattered through the scroll.
Nothing in the app says, as a task, "this fridge is out of range — act now",
and there is no breach concept in the API yet (ms #90 slices 2–4, unmerged),
so there is nowhere for a breach to live. Alerts are in-app polling only, no
push — that constraint stands; the point here is that even the in-app
surfacing has no home.

### 1.7 Temperature is recorded in three places and reviewed in a fourth

Take Temperature appears as an app-bar thermostat icon, as a card at the
very bottom of the overview scroll, and as the bottom sheet itself; the
history lives on Reports, in per-fridge cards with a fixed 7-day window and a
100-reading cap. The sheet itself is good — fridge picker with the range
label, a live out-of-range warning *before* submitting, validation mirroring
the server — but:

- There is no way to see at a glance whether today's check has been done
  for each fridge. AestheticsOS does this as shift checklists; Linica has a
  list of readings and leaves the nurse to work out what is missing.
- A reading has no comment/note field (ms #90 PR #125 adds `comment` /
  `device_id` / `reading_source` — unmerged), and who recorded a reading is
  stored server-side but never returned, so the history cannot show it.
- The 7-day window is fixed. An auditor asking about last month gets
  nothing from this screen.

### 1.8 Appointments don't earn their place

A full month calendar with dots, day selection and a read-only appointment
detail sits in the middle of the inventory overview. It answers "what
treatments are coming", which matters to stock only as "what will today
need" — and the app never makes that link: no appointment is connected to
the stock it will consume, and tapping one opens a read-only detail with no
action. It is a second calendar app inside a stock app, and the triage
header counts "appointments today" as if it were an inventory signal. The
calendar is also the reason the overview is as long as it is.

### 1.9 The donut answers a question nobody asks

Incoming / un-allocated / allocated shares as percentages, with the centre
number flipping between "Un-Allocated" and "Incoming" depending on the
low-stock flag. The caption has to explain "Allocated means used;
unallocated means remaining" because the word means the opposite of what a
nurse expects — allocated sounds like reserved. Percentages of what, for
what decision? A nurse needs counts: how many vials on hand, how many expire
this week, how many are below threshold. The donut is decoration carried
over from the mockup (`design/decommissioned/inventory-app/overview.png`); the design-parity
audit itself records that the allocation meaning was never resolved with the
design owner.

### 1.10 Reports is a report, not an audit tool

Temperature report + weekly usage chart, fixed 7-day window, no date-range
control, no export. Exports (PDF/CSV/Excel) depend on ms-linica-api #91,
unbuilt, so there is no way to hand anything to an auditor from this screen.
The usage chart's "% increase in usage this week" is a business metric in a
bookkeeping app — the auditor cares about completeness, not trends. There is
no breach/excursion section, no per-lot or per-movement detail, and no
"complete record" view.

### 1.11 Reorder is a dead end

"Recommended Reorder" lists quantities with a detail dialog, then admits
"Ordering is not integrated — review only." No supplier, no purchase order,
no way to act. Ruevii and DappleOS both close this loop with supplier
purchase orders; Linica shows a suggestion the nurse cannot do anything
with inside the app. It is the only forward-looking section in the app, and
it goes nowhere.

### 1.12 Profile is a placeholder occupying a third of the navigation

`ProfileScreen` is 31 lines: an email address and a Sign out button. The
README itself says "do not treat it as complete profile functionality."
Sign-out is also duplicated in the overview app bar. A third of the bottom
navigation is spent on a screen with one action.

### 1.13 The language leaks the API

"Unallocated", "Allocated means used", "Nurse {id}", raw lot statuses
(INCOMING / IN_STOCK / DEPLETED) shown on lot cards, "Reconcile" as a
heading with no explanation of what it means. A nurse should see "On hand",
"Used", "Counted" — words from the clinic, not the database. The same
applies to error states: failures surface raw exception text ("Unable to
load inventory. …"), and when a section's endpoint fails the section is
silently omitted rather than explained.

## 2. Proposed information architecture and navigation

Four bottom tabs, in the order of a nurse's day. The current three
(Inventory / Reports / Profile) are replaced, not rearranged.

| Tab | Job | What lives there |
| --- | --- | --- |
| **Today** (home) | What is urgent, and the four things a nurse does constantly | Status strip, needs-attention task list, today's checklist, four quick-action cards |
| **Stock** | The vials themselves — the auditable unit is the lot | Lots first (FEFO), grouped by product; product summaries secondary; Receive delivery |
| **Fridges** | Cold chain | Per-fridge status, today's readings, history, breach/excursion handling when the API lands |
| **Record** | The complete record — what an auditor asks for | Movement ledger, temperature log, reports, export |

**Profile goes away as a tab.** Account and sign-out move to a single row at
the bottom of Record (the least-used place) and the nurse's name/email in the
Today header. One action does not get a tab.

**One Use path.** The product-row "Use" (legacy `POST /product/…/use`) is
removed from the UI. Every use goes through the lot-level flow (§3.1). The
product rows become summaries that expand to their lots; they never deduct
stock themselves. This is the single most important structural decision in
this rethink: one way to log a use, and it is the auditable one.

**Shared language** (same words in this app, the admin app and the ledger —
agree this with the admin rethink rather than letting each surface coin its
own): lot, vial, on hand, used, counted, received, expiring soon (7 days, as
today), out of range, breach (only once ms #90 gives it meaning). "Allocated"
and "unallocated" are retired from the UI; the API fields stay as they are.

## 3. The redesigned overview — Today

What a nurse sees first, in order, on opening the app in the morning:

1. **Status strip, one line per fact, no percentages.** "Fridges: all in
   range" (or "1 fridge out of range"). "Expiring: 3 lots this week."
   "Low stock: 2 items." Each is a fact with a count, and each taps through
   to the screen that explains it. The donut is gone — replaced by counts
   that name a decision.
2. **Needs attention, as tasks, not counts.** Today's triage header shows
   three numbers; the rethink shows a short task list, ordered by urgency,
   each with its action attached:
   - "Fridge 2 is 9.1 °C — outside 2–8 °C. Record a follow-up reading."
     (taps into the fridge, reading sheet open)
   - "Lot ABC123 expires in 3 days, 4 units left. Use first or remove."
     (taps into the lot)
   - "Botulinum vial LOT-… has 1 unit left. Reorder." (taps into reorder)
   - An empty state that says so plainly: "Nothing needs attention."
   Nothing here is a number without a verb.
3. **Today's checklist.** Per fridge: "Morning check — done 8:12 am" or
   "Morning check — not done". This is the shift-checklist pattern from
   AestheticsOS. It is a clinic routine the app supports, not a legal
   statement: the twice-daily cadence is good practice (the *Strive for 5*
   cadence is a vaccine guideline, not law for injectables), and the app
   should never label it legally required. The checklist shows what has been
   done and what has not; it does not invent a duty.
4. **Today's appointments, compact.** Not a month calendar — a strip: "3
   appointments today", the next two or three by time with customer
   reference and treatment, and a link into the booking app for the rest.
   Appointments earn their place here only as "what stock will today need".
   Linking an appointment to the stock it will consume needs a
   treatment→product mapping that does not exist; until it does, the strip
   is a heads-up, not a plan. The month calendar is removed from this app —
   the booking app is where calendars live.
5. **Four quick-action cards, big enough to hit one-handed at the fridge:**
   **Log use**, **Take temperature**, **Count stock**, **Receive delivery**.
   These are the same four actions a nurse repeats all day; they sit on the
   home tab instead of at the bottom of a scroll or behind an icon.

## 4. The key screens and flows, redesigned

### 4.1 Log use — the flow the whole app is for

One flow, lot-first, designed to be done one-handed at the fridge, with the
phone in one hand and the vial in the other:

1. **Pick the product.** Search by product name, or (later) scan the vial.
   The list shows on-hand counts, not percentages.
2. **Pick the lot — pre-selected.** The soonest-expiring lot with units
   left is already chosen (FEFO: first expiry, first out). The nurse only
   changes it if there is a reason to — e.g. the vial in hand is a different
   lot. Each lot row shows lot code (mono), units left, expiry chip.
3. **Units — stepper first, keyboard second.** Big − / + steppers, default
   1. The keyboard is available, not required.
4. **What it was for — category chips.** Patient use (booking picker,
   optional, filtered to today first), Self-use, Breakage, Loss, Wastage,
   Disposal. The category list is ms-linica-api #104; the UI is designed
   now and the chips light up when the API can store them — until then the
   flow records what the current API accepts and the non-patient categories
   are visibly marked as coming, not silently absent. A short note is
   required for self-use, breakage, loss and disposal (Dee's standing
   decision), optional for patient use.
5. **Confirm — one screen that says exactly what will be written:**
   product, lot code, units, remaining after, category, booking if any.
   Then **Record**. The confirmation shows the new remaining count and a
   "View record" link into the ledger. A mis-tap is corrected through
   Reconcile with a reason (see open decision 7 — whether a short undo
   window is acceptable for a ledger is Dee's call, not a design default).

What this fixes: the bare one-tap deduction (§1.3) is gone; the two Use
buttons collapse into one; the category the auditor will ask for is captured
at the moment of use, not reconstructed later from a free-text reconcile
reason; the booking picker stops being a scroll through every booking the
nurse has ever had.

### 4.2 Stock — lots first

- **Order is the message.** Lots are listed soonest-expiring first, with
  units left, across all products — the "use first" list. Expired lots with
  units left are a separate "needs action" group at the top, not mixed into
  the list: expired stock with units in it is a task (quarantine / remove /
  reconcile), not a row.
- **Group by product, but the lot is the row.** Product group header: name,
  total on hand, next expiry. Tap expands to its lots. Each lot row: lot
  code in mono, units left, expiry chip, state. Tap a lot → lot detail.
- **Lot detail** keeps what is good (details card, Use form, Reconcile
  form) and separates the two jobs into two sections with plain headings:
  "Use from this lot" and "Count this lot". It gains a third section, the
  lot's **movement history** (once PR #38 lands): every movement for this
  lot, newest first, with the remaining-after figure — the answer to "what
  happened to this vial?".
- **Receive delivery** (new flow, gated on the API — see §5): product, lot
  code, units, expiry date, fridge. One screen, big fields, confirm. This
  closes the ledger's "in" side and makes daily reconciliation possible:
  opening + received − used − wasted = counted. Until the API side is
  confirmed, the quick-action card is present but honestly disabled with
  the reason, not hidden.
- **Product detail** (today's StockDetailScreen) stops being a second
  temperature screen. It keeps product totals and threshold, and links to
  its lots; the temperature card moves to Fridges where it belongs.

### 4.3 Fridges — cold chain as its own place

- **Fridge list as the tab.** Each fridge card: name, current temperature
  in large type, in-range / out-of-range state, last reading time, and
  today's check state (done / not done). The worst fridge is first.
- **Fridge detail.** Today's readings as a timeline (time, value, who
  recorded it — once the API returns it), the 7-day history with the range
  bar as today, and a date-range control for longer windows. The
  out-of-range warning and the "product could be severely damaged" notice
  stay, but they sit on the fridge they belong to, not on a generic report.
- **Breach / excursion handling** (gated on ms #90): an out-of-range reading
  opens a visible excursion on the fridge — status, what was done, resolve
  or discard-on-advice — instead of today's silent badge. The app never
  invents a duration outside range; it shows what was recorded and when.
- **Take temperature** keeps the current sheet (fridge picker with range,
  live out-of-range warning before submit) and gains a comment field when
  the API supports it (ms #90 PR #125). It is reachable from the fridge,
  from Today, and nowhere else — one entry point, not three.

### 4.4 Alerts — a list of things to do, not a count

No new tab: alerts live at the top of **Today** as the needs-attention task
list (§3) and in full on **Fridges** (temperature) and **Stock** (expiry /
low stock). The rule: an alert is a task with an action attached, and it
disappears only when the action is done — not when the nurse has seen it.
Polling-only stays (no push): the list refreshes on open and on pull, and
says when it was last checked, so a nurse never mistakes a stale list for
an all-clear. (The full alerts screen from PR #39 is the same idea in a
different shape; whichever lands first, the task-list rule is what matters.)

### 4.5 Record — the complete record

- **Ledger first.** A chronological movement list — every receipt, use,
  reconciliation, breakage, loss and self-use, newest first, with product,
  lot code, units, category, remaining-after, and who recorded it. Filter
  by product, lot, category and date range. This is the screen an auditor
  is shown. (Gated on PR #38 / the movements endpoint; until it lands, this
  tab holds the reports below and says plainly that the ledger is coming.)
- **Reports, kept and reframed.** Temperature summary and usage chart as
  today, with a date-range control instead of a fixed 7 days, and without
  the business-trend framing: the usage section answers "how much was used,
  of what, in this period", not "usage is up 5%".
- **Export, honest about its state.** PDF / CSV / Excel buttons are shown
  disabled with the reason ("exports arrive with the next release — the
  report endpoints are not built yet", ms #91) rather than hidden, so a
  nurse who needs them knows they are coming and does not assume the app
  cannot do them. (Whether to show-disabled or hide is open decision 6.)
- **Audit view.** One summary for handover: the period, movements,
  temperature log, breaches, reconciliations — the complete record in one
  place, printable once exports land. AestheticsOS's audit-ready PDF is the
  reference point here, not a feature to copy blindly: the content is
  Linica's own ledger, the shape is theirs.

## 5. What stays as-is, and why

- **The design system.** Tokens, Figtree + IBM Plex Mono, 28px cards, soft
  shadow, status badges, expiry chips, mono lot codes — PR #43 settled the
  look. This rethink changes structure, not style. The one exception is the
  donut, which is removed for the reasons in §1.9, not restyled.
- **Sign-in.** Sign-in only, "Ask your clinic admin for an account" —
  decided (linica #3 row 4, linica #31). Out of scope.
- **Defensive loading.** Sections degrading independently (a failed
  endpoint omits only its section) is the right pattern; the rethink keeps
  it and fixes the presentation — a missing section is explained ("Lots
  could not be loaded — retry"), not silently omitted.
- **The lot detail's Use form structure** (units + booking + site) — it
  becomes the core of the new Log use flow, with category and note added.
- **The Take Temperature sheet's live out-of-range warning** — good as it
  is; it gains a comment field when the API supports one.
- **The 7-day temperature history and range bar** — kept, with a range
  control added.
- **Temperature thresholds** — the app never compares a value against a
  range itself; it shows the server's `outsideRange` flag. That rule stays.
  The 2–8 °C figure is a per-product label range, not a universal rule, and
  the app shows each fridge's own range.
- **No S4 product names on customer-facing screens** — this app is
  nurse-only, so the rule does not bind here, but nothing in this rethink
  puts product names anywhere a customer could see them.

## 6. Open decisions for Dee

Product choices, not design choices — the rethink does not assume them:

1. **Appointments:** remove the month calendar from this app and keep only
   the compact Today strip, or remove appointments from the inventory app
   entirely? The calendar belongs in the booking app; the strip is a
   heads-up for stock. Either way the month view goes.
2. **Donut:** remove it (recommended) or keep it somewhere in Record as a
   summary visual? It answers no stock decision as built.
3. **Receive delivery:** how high a priority, and is `POST /stock/lot` the
   endpoint the app should use? The UI is designed; the API side needs
   confirming before it is built.
4. **Offline logging:** fridge rooms often have poor signal. Should a use
   or a temperature reading be recordable offline and synced later, or is
   "no signal, no record" acceptable? This is an engineering decision with
   audit consequences (a queued record needs a recorded-at time, not a
   synced-at time).
5. **Barcode scanning:** scan a vial to pick the lot — now, later, or
   never? No scanning exists in the app today.
6. **Exports:** show the PDF/CSV/Excel buttons disabled with an
   explanation until ms #91 lands, or hide them until they work?
7. **Undo:** a use logged in error is corrected today through Reconcile
   with a reason. Is a short undo window (void the entry) acceptable for a
   ledger, or is reconcile-only the rule? The ledger is append-only by
   design; an undo would need to be a voiding entry, not a delete.
8. **Temperature routine:** should the app prompt a morning and an
   afternoon check per fridge, or just show done/not-done and leave the
   prompting to the clinic? A routine, not a legal duty — the app must
   never present it as one.
9. **Names, not ids:** the app shows "Nurse 4" everywhere because the API
   returns ids. Is showing nurse names in this app acceptable (it is a
   private bookkeeping app for the clinic's own staff), and does the API
   need to return them?
10. **Categories:** confirm the movement category list for the Log use
    flow (patient use, self-use, breakage, loss, wastage, disposal) — this
    is ms #104's list, and the UI waits on it.
11. **Reorder:** keep the "Recommended Reorder" section as review-only,
    remove it, or close the loop (supplier purchase orders, as Ruevii and
    DappleOS do)? As built it suggests an order nobody can place.
12. **Shared vocabulary with the admin rethink:** the terms in §2 (lot,
    vial, on hand, used, counted, received, expiring soon, out of range)
    are proposed as the cross-app language. If the admin rethink coins
    different words, the two need reconciling before either is built.
