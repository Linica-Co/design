# Booking app UI rethink — full proposal

**Scope:** the entire customer booking app (`Linica-Co/fe-fltr-linica`, Flutter, mobile).
**Status:** design proposal only. No code changes, no PR, no GitHub issue. For Dee to react to.
**Date:** 2 Dec 2026. Audited against `main` as it stands after the PR #97 token restyle.
**Companion:** an admin UI rethink is being written in parallel
(`~/workspace/linica-issues/admin-ui-rethink.md` — not landed yet at the time of
writing). The two should be read together; where they touch the same concepts
(treatments, nurses, clinics, bookings) they use the same language. This proposal
uses the shared design system throughout and does not re-decide the tokens.

**Visual language (kept, not rethought):** `Linica-Co/design` `DESIGN_SYSTEM.md` +
`tokens.json` — Figtree + IBM Plex Mono, primary teal `#0b6e5d`, 28px card radius,
soft shadow, mint/sky/sand/rose section fills. The restyle (PR #97) already applied
these tokens. This rethink is layout, navigation, information architecture and
flow — what is on each screen, in what order, and how the customer gets from
"find a nurse" to "booked and coming back".

**Ground rules carried from the product decisions:** customers pay nothing;
subscriptions are nurses/clinics only; the booking app holds no health information
(name/address/phone only); no Schedule 4 product names on customer-facing screens;
the cosmetic workflow is not being built right now; portfolio and aftercare render
nothing until the API serves them. Nothing in this proposal contradicts those.

---

## 1. What is wrong with the current UI, screen by screen

Evidence is from the code on `main` (file paths below are `lib/...` in
`fe-fltr-linica`). The app works — the funnel completes — but it reads as a
database browser with a booking flow bolted on, not as a storefront.

### 1.1 Home / dashboard — three flat lists and no hierarchy

`lib/screens/dashboard/dashboard_body.dart`, `dashboard_screen.dart`,
`dashboard_search.dart`, `dashboard_controller.dart`.

- The home is **three parallel lists with no visual distinction**: clinics near
  you, then nurses near you, then treatments near you, all as identical
  `Card` + `ListTile` rows with a 60px photo (square for clinics, round for
  nurses) and a grey fallback icon when there is no image. The only heading is
  "Popular near you", shown only when the customer is *not* searching — so
  while searching, three unlabelled lists just stack. A customer cannot tell
  at a glance whether they are looking at a clinic, a nurse or a treatment
  without reading each row.
- **Search is substring-only and the category chips cheat.** Typing filters all
  three lists by whether the name contains the text (`dashboard_controller.dart`,
  `onTextChange`). The three chips — Facials, Injectables, Peels — do not filter
  by category at all: tapping one writes the category word into the search box
  (`dashboard_search.dart`, `_onChipSelected`), so it only matches treatments
  whose *name* happens to contain the word. There is no category field on the
  treatment model being filtered, no price filter, no distance filter, no
  availability filter, no "next available" — the one filter a booking customer
  actually wants.
- **The appointments section is embedded in the middle of the home page.**
  Signed-in customers get `NextAppointmentCard` + `HomeAppointments`
  (Upcoming/Completed tabs) at the top of the dashboard, inside a `Card` with a
  **fixed 360px height** (`home_appointments.dart`). The full appointment lists
  are squeezed into a scrolling box inside a scrolling page, and the same two
  tabs exist again on the Appointments tab. Home is doing two jobs — storefront
  and "my bookings" — and does neither cleanly.
- **The primary action is a floating `+`.** `DashboardFooter` is a bare
  `FloatingActionButton` with an add icon. Nothing on the screen says "Book" or
  "New booking"; a first-time customer has to discover that `+` starts the
  funnel. The FAB also floats over the bottom navigation bar's territory.
- The AppBar greeting ("Welcome!" / "Welcome {firstName}!") is the only
  header. There is no statement of what Linica is, no "how it works", no
  reason to trust the nurse in front of you — for a marketplace whose whole
  pitch is "book the nurse, not the clinic", the home page does not make that
  pitch.

### 1.2 Bottom navigation — present where it should not be

`lib/components/bottom_navbar_component.dart`.

- Three tabs: **Search, Appointments (badged with the upcoming count), Profile.**
  The labels are right, but the bar is mounted on **every screen, including
  mid-funnel** (treatment select, booking, confirmation, payment all set
  `bottomNavigationBar: BottomNavbar()`). Tapping any tab mid-booking calls
  `Get.offAllNamed(...)`, which **abandons the funnel** — the booking draft is
  only saved for guests at the booking → confirmation step
  (`booking_controller.dart`, `_saveDraftForGuest`). A guest who taps
  "Appointments" halfway through choosing treatments loses the cart.
- The badge count is computed by **fetching all of the customer's bookings on
  every build** (`getCount()` calls `findAllBookings`), which is also why the
  dashboard is slow to settle (the #98 spinner investigation found the
  sequential loads; the badge is part of that load path).

### 1.3 The funnel is three funnels, not one

There are at least three ways into a booking, and they do not converge:

1. **Treatment-first** (`#69` funnel): dashboard `+` → Treatment Select
   (step 1) → Booking, person + time (step 2) → Confirmation (step 3, the
   sign-in point for guests) → Payment. This is the current intended funnel.
2. **Nurse-first:** nurse profile → radio-select one treatment and one clinic
   → FAB arrow → Treatment Select *or* Clinic Select *or* Booking, depending on
   what is missing (`nurse_details_controller.dart`, `onNextClicked`). The
   standalone Clinic Select and Nurse Select screens still exist as routes and
   are still reachable from this path.
3. **Clinic-first:** clinic details → branch → onward (`clinic_details_screen.dart`).

On top of that, the **same choice is presented three different ways**: radio
lists on the nurse profile (`nurse_details_body.dart`, `_buildTreatments` /
`_buildClinics`), radio lists again on the treatment details screen
(`treatment_details_body.dart`, `_buildNurses` / `_buildClinics`), and picker
lists again on the booking screen (`booking_body.dart`, `_buildPersonPicker` /
`_buildClinicPicker`). The customer picks a nurse and a clinic up to three
times in one journey, in three different visual idioms, and the radio lists
are **single-select** — a leftover from when the app was single-treatment —
while the cart (which is multi-treatment) is only reachable from the
treatment-first path.

### 1.4 Nurse profile — a record page, not a storefront page

`lib/screens/nurse/details/nurse_details_body.dart`,
`nurse_details_screen.dart`, `lib/controllers/nurse_details_controller.dart`.

- The order is: rating summary → details card → About → treatments → clinics.
  The customer sees an aggregate rating first and the thing they came for (what
  this nurse does, and how to book her) last.
- The **rating summary shows only an aggregate** (`AppRatingSummary`:
  average + count). The controller *fetches the individual ratings*
  (`loadNurse` calls `RatingProvider.findAllByNurse`) and uses them to compute
  the average — but the individual reviews are **never rendered anywhere**.
  The data is paid for and then thrown away on screen.
- Treatments are a **single-select radio list**. There is no way to add a
  treatment to a cart from the profile; the profile does not know the cart
  exists. The "book" action is a floating arrow that only appears once a radio
  is picked, and its destination depends on what else is picked — the customer
  cannot predict where it goes.
- The portfolio section (PR #90) exists but renders nothing until the API
  serves consented items — correct, but it means the profile currently has **no
  photos of the nurse's work at all**. For a visual, trust-led purchase, the
  profile is text-only: a 60px round photo on the list row is the only image.
- The details card leads with a flag icon and "Single Clinic" / "Multiple
  Clinics" — an admin fact, not a customer fact. Opening hours are a single
  summary string ("Hours not listed" when absent). The website link is a bare
  word "Website" that opens the nurse's external site.
- Contact details are correctly hidden before booking (`#59`); phone/email
  appear only on the booking detail. Keep that.

### 1.5 Treatment select + cart — good cart, hidden continuation

`lib/screens/treatment/select/treatment_select_body.dart`,
`treatment_select_screen.dart`, `lib/models/treatment_cart.dart`.

- The cart itself is well built: quantities per treatment, display-only sums,
  server-computed totals, "Most Popular" / "Under 30 Minutes" / "All" groups
  from server flags. But the grouping axis is odd: "Under 30 Minutes" is a
  duration slice, not a category, and the same treatment can appear in two
  groups. There is no browse-by-category, and no way to see what a treatment
  *is* without tapping into its details screen (which then drops you into the
  radio-picker pattern again).
- The sticky cart footer shows clinic • nurse, line count, total minutes and
  total price — but it is **text only, with no button**. The way forward is a
  floating arrow that appears only when the cart is non-empty. The most
  important action on the screen ("Review" / "Choose a time") has no label and
  no fixed place.
- Tapping a treatment opens its details screen, which has no "Add" action —
  you go there to read, then come back to add via the stepper. Reading and
  adding are two separate trips.

### 1.6 Availability / calendar — a week, five days, no overview

`lib/screens/booking/booking_body.dart`, `booking_calendar.dart`,
`lib/controllers/booking_controller.dart`.

- The calendar is a **week-format carousel, 280px tall, capped at 5 days ahead**
  (`maxSelectedDate: now + 5 days`), with a 5 PM cutoff that moves the first
  bookable day to the next business day. There is no month view, so a customer
  who wants next week cannot see it.
- **Weekends are rejected with an error dialog *after* the customer taps the
  day** (`onDayPressed` shows "Please select a weekday"). The calendar shows
  weekend days as tappable and then scolds the customer for tapping them.
  Days before the first bookable day are likewise tappable-then-rejected.
- **The availability markers are backwards.** `markedDatesMap` marks the days
  the nurse *already has bookings* — i.e. the busy days are dotted, and the
  free days are blank. A customer scanning for "when can I go?" gets the
  inverse of the useful signal.
- Slots are a flat `Wrap` of `ChoiceChip`s with no grouping (morning /
  afternoon / evening), no "earliest available" shortcut, and no indication of
  how long the appointment will run (the cart's total duration is known to the
  server but never shown on this screen).
- The AppBar shows the selected date/time as a subtitle and the title is
  "Choose person & time" — but on this screen the person picker, the clinic
  picker, the calendar and the slots are stacked in one scrolling column, so
  the customer scrolls past pickers they have already settled to reach the
  slots.

### 1.7 Confirmation — a card stack, not a summary

`lib/screens/confirmation/confirmation_body.dart`,
`confirmation_screen.dart`, `lib/components/reminder_followup_cards.dart`.

- The booking detail is **nine or more identical `Card` + `ListTile` rows**:
  booking id (the title *is* the id), nurse name, nurse contact, clinic name +
  address line 1, one card per treatment line, date/time + change-window label,
  nurse-confirmation status, reminder schedule, day-of checklist, payments
  total, notes, photos. The facts that matter — when, where, who, how much,
  reference — are spread across the stack in no hierarchy, and the booking
  reference (the one thing the customer will be asked for at the clinic) is
  buried as the title of the first card.
- The confirm action is a **floating action button with a ticket icon**
  (`Icons.confirmation_num_sharp`) — no label, no fixed position, and it sits
  next to a red floating cancel button once confirmed. The most consequential
  tap in the app ("Confirm booking") is an unlabelled icon.
- The reminder schedule, day-of checklist and follow-up schedule cards are
  genuinely useful and well sourced (server schedule, treatment instructions
  with generic fallback, +14d/+3mo/+6mo follow-ups) — but they sit *inside*
  the same undifferentiated stack, so they read as more admin rows instead of
  "here is what happens next".
- Notes are a 10-line text field pre-confirmation and an append-only composer
  after — fine — but the notes card is given the same weight as the total.
- Photos ("Photos can be added once your booking is confirmed") is a
  placeholder card that will stay a placeholder until the customer has a
  confirmed booking, i.e. it is dead space on the screen where it matters
  most.

### 1.8 Payment — the most polished screen, and a dead end

`lib/screens/payment/payment_body.dart`.

- This is the best-built screen in the app: max-width 640, summary cards for
  nurse / clinic / appointment, per-line quantity steppers on a multi-line
  cart, fee rows, total (AUD), hold status and reference, "Cancel hold". It is
  the only screen with a proper summary layout — which makes the rest of the
  app look worse by comparison.
- And it is a dead end today: **"Payment is not available yet"** with Pay Now
  disabled. Every booking funnels into a screen that says the appointment is
  *not confirmed* and no payment has been taken. The current reality is
  "pay the nurse at the clinic", but no screen says that — the customer is
  left with "awaiting payment, not confirmed" and no next step. (The payment
  integration itself is a product decision, ms-linica-api #110, not a UI
  decision — but the *screen* must be honest about the current model.)

### 1.9 Appointments — two good lists, one clipped box

`lib/screens/appointments/appointment_body.dart`,
`upcoming_appointments.dart`, `completed_appointments.dart`,
`lib/screens/dashboard/home_appointments.dart`.

- The two tabs (Upcoming / Completed) are the same widget used in two places:
  the Appointments screen, and the fixed 360px card embedded on Home. On Home
  the lists are clipped inside a scrolling box; on the Appointments screen they
  are fine.
- Upcoming cards lead with `"Clinic | Nurse | $fee"` as the title and the date
  in the subtitle — the *when* is subordinate to the *where*. There is no
  status chip; "Awaiting payment" vs "Upcoming" is a word inside the subtitle.
  Reschedule / Cancel are the only actions, and Reschedule is disabled with no
  explanation once the change window closes (the label says the window, but the
  disabled button does not say why).
- Completed cards lead with the reference in mono, then clinic | nurse | fee,
  then the date. "Book Again" and "Rate" are the actions. The before/after
  media and the follow-up schedule card are in there and are good. But there
  is no way to rebook from an *upcoming* appointment, no search or filter, and
  no "your usual" — a returning customer who sees the same nurse every 12
  weeks has to start from search every time.

### 1.10 Profile — a dead end with a Flutter logo

`lib/screens/profile/profile_body.dart`.

- Display-only cards for name, date of birth, email and phone, each with a
  50px icon, a giant avatar area (50px padding) that shows the **Flutter logo**
  when the customer has no photo, a reminders-info card that states preferences
  *cannot* be saved from here, and a red Logout button. Nothing is editable,
  there are no saved nurses, no payment methods, no notification settings, no
  link to bookings (the tab bar is the only way out). For the one screen that
  is supposed to be "yours", it is a read-only record with a framework logo
  as your face.
- The reminders card is honest — preferences genuinely cannot be saved without
  a customer session — but presenting that as a dead card is worse than not
  presenting it.

### 1.11 Auth — a logo that eats half the screen

`lib/screens/signin/signin_body.dart`, `lib/screens/signup/signup_body.dart`.

- Sign-in: the logo image is sized to **half the screen height**
  (`MediaQuery.of(context).size.height / 2`), then email, password, "Forgot
  Password?" and Login / Register side by side. Sign-up: title dropdown, first
  name, last name, date of birth, phone, email, password, Save / Cancel. Both
  are plain forms with no statement of what Linica is and no Google/Apple
  sign-in yet (coming, linica #31).
- **"Forgot Password?" is a dead end that points the wrong way.** There is no
  reset endpoint in the stack, so the dialog tells the customer to "ask your
  clinic admin" — but a *customer* has no clinic admin. That copy was written
  for staff and leaked into the customer app. (The real reset flow is gated on
  ms-linica-api #26.)

---

## 2. Proposed information architecture and navigation

### 2.1 One funnel, not three

**Treatment-first is the funnel.** It is the `#69` funnel, it matches how a
marketplace customer thinks ("I want anti-wrinkle" before "I want Nurse X"),
and it is the only path where the multi-treatment cart works. The other
entries become **shortcuts that pre-fill the same funnel**, not separate
funnels:

- Nurse profile → "Book" with that nurse pre-selected → Treatment Select
  (scoped to her treatments) → Time → Review.
- Clinic page → "Book at this clinic" with the clinic pre-selected → Treatment
  Select (scoped to the clinic) → Time → Review.
- Treatment page → "Book this treatment" → Time (person picker inside the
  time step, as today) → Review.

**Retire as funnel steps:** the standalone Nurse Select and Clinic Select
screens (`/nurse/select`, `/clinic/select`). Their job — picking a person and
a place — moves inside the Time step, where it already exists
(`booking_body.dart` person/clinic pickers). **Retire the radio-picker pattern**
on nurse details, treatment details and clinic details: detail screens stop
being selection screens and go back to being *detail* screens. The single
"Next" FAB whose destination depends on hidden state goes with them.

### 2.2 Bottom navigation: three tabs, and the funnel opts out

Keep three tabs — the count is right — but rename and re-scope:

| Tab | Destination | Notes |
| --- | --- | --- |
| **Discover** (search icon) | Home / discovery | Replaces "Search". It is the storefront, not a search box. |
| **My visits** (calendar icon, badged) | Appointments | Replaces "Appointments". "Visits" is what the customer calls them. |
| **Profile** (person icon) | Profile | Unchanged. |

**The funnel screens (Treatment Select, Time, Review, Payment) do not show the
bottom navigation at all.** They get their own chrome instead: a stepper header
(1 Treatments · 2 Time · 3 Review) and a sticky bottom action bar (see §4).
Tapping away mid-booking stops being a one-tap accident; leaving the funnel is
an explicit back action, and the draft (cart + selections) is kept so coming
back resumes it. The badge count on My visits is computed once from the cached
booking list, not re-fetched on every build.

### 2.3 Screen map (proposed)

```
Discover (home)
  ├─ Search + categories
  ├─ Nurses near you (photo-led cards)
  ├─ Treatments by category
  └─ (signed-in) Next visit hero + Book again
Nurse profile ──► Book ──►
Treatment page ──► Book ──►
Clinic page ──► Book at this clinic ──►
        Funnel: ① Treatments (+ cart) → ② Time (person · clinic · slots)
                → ③ Review & confirm → Payment (Review & pay)
My visits (Upcoming / Completed) ──► Visit detail (confirmation screen, reworked)
Profile (editable) · Saved nurses · Settings (reminders, when available)
Sign in / Sign up (guest → sign-in stays at the Review step)
```

Routes removed as user-facing steps: `/nurse/select`, `/clinic/select`.
Routes kept: dashboard, nurse details, clinic details, treatment details,
treatment select, booking, confirmation, payment, appointments, profile,
sign-in, sign-up. No new top-level route is needed; the funnel is the same
three screens with new chrome.

---

## 3. Redesigned home / discovery

**Principle:** the home page is a storefront, not a directory. A first-time
guest should understand in one screen what Linica is and how to book; a
returning customer should reach their nurse in one tap.

**For a guest (not signed in):**

- **Hero strip, not an AppBar greeting.** A compact hero in the design-system
  idiom (teal-deep panel, Figtree headline, one line of sub-copy) that says
  what Linica is — book a nurse directly into her own clinic — with a single
  primary action, "Find a nurse". (Exact copy is Dee's call; the website's
  headline "The software built for the nurse, not the clinic chain" is the
  brand line to echo, not to repeat verbatim.)
- **Search first, and honest.** The search field stays at the top, but the
  category chips become real category filters (backed by a category on the
  treatment, not by stuffing the word into the search box), and a second row
  adds the filters that matter: *next available*, *near me* (postcode when
  location is off — the postcode fallback already exists on the clinic-select
  screen and should live here instead), and price range. The three-chip set
  (Facials / Injectables / Peels) is the seed of the taxonomy, not the whole
  of it — see open decision (f).
- **Nurses near you as photo-led cards.** One card per nurse, not a ListTile:
  a real photo (or a teal monogram with initials when there is none — never a
  grey icon), name, verified badge, aggregate rating + count, suburb, "from"
  price, and a **"Next available: Tue 10:30"** line. The card's job is to make
  the customer tap through; the list row's job today is to save space.
  Borrowed from Fresha/Booksy, whose marketplace cards lead with the photo,
  the rating and the next availability — the three facts that decide a tap
  (comparison report §2.4, R-17).
- **Treatments by category.** A browsable catalogue grouped by category with
  duration and "from" price per treatment — the same data, grouped by what the
  customer is shopping for instead of by the arbitrary "Most Popular / Under
  30 Minutes / All" slices. Tapping a treatment opens its page with a "Book
  this treatment" action.
- **No embedded appointments card.** Guests have no appointments; the section
  is already hidden for them. Signed-in customers get the next-visit hero
  instead (below).

**For a signed-in customer:**

- **Next visit hero** at the top — the existing `NextAppointmentCard` content
  (date/time big, nurse, clinic, total, change-window, Reschedule / Cancel),
  promoted from "one card among lists" to the page's lead element. One
  upcoming visit dominates; if there are several, the hero is the earliest and
  the rest live under My visits.
- **"Book again" row:** the nurses and treatments from the customer's recent
  completed bookings as horizontal chips/cards — one tap re-opens the funnel
  with that nurse (and treatment) pre-filled. This is the cheapest retention
  mechanic in the app and today it is buried at the bottom of the Completed
  tab.
- Then discovery, as for guests.

**What goes away:** the three stacked unlabelled lists; the fixed 360px
appointments box on Home; the floating `+` (replaced by the hero action and by
"Book" actions where the customer already is); the "Popular near you" heading
as the only section label — every section gets a real heading and a "See all".

---

## 4. Redesigned key screens and flows

### 4.1 Nurse profile — a page that sells the nurse

Layout, top to bottom:

1. **Photo header:** cover area with the nurse's photo (or teal monogram),
   name, verified badge, aggregate rating + count, suburb, qualification line.
   The rating summary stays an aggregate — no individual review text is shown
   (AHPRA: no testimonials; see open decision (d)).
2. **About** — as today, but capped with a "read more" instead of a wall of
   text.
3. **What they offer:** the treatment list, each row with name, duration,
   price and an **Add** control that puts it in the cart inline (stepper once
   added). This is the cart reaching the profile — the profile stops being a
   dead end and becomes the second entry to the funnel.
4. **Portfolio** — the consented before/after section, in place, rendering
   when the API serves it (unchanged behaviour, better frame: a proper gallery
   grid with the generic category caption, prescription-only items omitted —
   as PR #90 already specifies).
5. **Reviews** — the individual ratings the app already fetches, rendered as
   a simple list (stars + date + short text *only if* the review model carries
   text the AHPRA guards allow; if it carries stars only, show stars + date).
   Today this data is fetched and discarded; showing it is the single cheapest
   trust improvement in the app. Gated on the AHPRA call in open decision (d).
6. **Clinics** — the map stays, but as a compact map with the clinic cards
   beneath it (name, suburb, distance), each with a "Book here" action that
   pre-fills the clinic. The "Single / Multiple Clinics" flag line goes away.
7. **Sticky bottom bar:** "from $X · Book" — one labelled button, always
   visible, opening the funnel with this nurse pre-selected. The floating
   arrow and its state-dependent destination go away.

### 4.2 Treatment selection + cart — a catalogue with a cart, not a list with a footer

- **Group by category** (the real taxonomy — see open decision (f)), with
  "Most popular" as a *row within* the catalogue, not a group that duplicates
  treatments. "Under 30 Minutes" goes away as a group; duration is a fact on
  every row and a filter, not a section.
- **Every row is self-describing and actionable:** name, one-line description,
  duration, price, and an Add / stepper control on the row itself. Tapping the
  row (not the stepper) opens the treatment page, which now has the same Add
  control — reading and adding stop being two trips.
- **The cart becomes a real bar:** sticky bottom bar with line count, total
  time, total price and a labelled **"Review"** button. Tapping Review opens a
  cart sheet (lines with quantities, remove, totals) and from there "Choose a
  time". The footer stops being a text summary with a hidden floating arrow.
- **Cart persistence:** the cart survives leaving the funnel (it is kept on
  the booking draft, the same draft that is already saved for guests at the
  confirmation step). Coming back resumes it — today a guest who taps away
  loses it.

### 4.3 Availability / calendar — show when she is free

- **Month view with availability dots.** The calendar becomes a month grid;
  days with free slots are dotted, days without are plain, days before the
  first bookable day and weekends are visibly disabled (greyed, not
  tappable-then-rejected). The marker sense is inverted from today: **dots
  mean free**, because that is the question the customer is asking.
  Borrowed from Fresha/Timely, whose calendars show availability, not
  busyness (comparison report §2.4).
- **"Next available" chip** above the calendar: the earliest free slot for
  this nurse/treatment, one tap to take it. This is the single most valuable
  addition for a marketplace — most customers will take the first opening.
- **Slots grouped by part of day** (Morning / Afternoon / Evening) instead of
  one flat wrap of chips, with the appointment's total duration shown
  ("3 treatments · 2 h 15 min" — the cart total the server already computes).
- **The person and clinic pickers leave the scrolling column.** In the
  treatment-first funnel the Time step opens with a compact summary line
  ("Anti-wrinkle ×1 · Nurse to choose") and the person picker appears only
  when the nurse is not already set; once set, it collapses to a changeable
  summary row. Same for clinic. The calendar and slots are the screen's job;
  the pickers stop competing with them for space.
- **Rules kept as-is:** the 5 PM cutoff moving the first bookable day, the
  server-sized slot from the cart's total duration, the change window. The
  5-day browsing cap is a client rule and is the subject of open decision (c).

### 4.4 Booking + confirmation — one guided flow with a real summary

The three steps get a **stepper header (1 Treatments · 2 Time · 3 Review)**
and a **sticky bottom action bar** on every step: a summary line
("Nurse · 2 treatments · Tue 10:30 · $X") and one labelled primary button
("Choose a time" → "Review" → "Confirm booking"). The floating arrow, the
floating ticket and the floating red X all go away.

**Step 3, Review (the reworked confirmation screen), layout:**

1. **Hero:** date and time large, then nurse, clinic, suburb. The reference
   in IBM Plex Mono, labelled "Booking reference" — not as the title of a card.
2. **Treatments:** one line per cart line (name, duration × quantity, price).
3. **Total** — one row, not a card.
4. **What happens next:** nurse-confirmation status, reminder schedule and
   day-of checklist as a single "What happens next" section (the same cards,
   re-framed — their content is good, their presentation as admin rows is not).
5. **Your nurse:** contact card (call / email) once the booking allows it, as
   today.
6. **Notes** — as today.
7. **Photos** — dropped from this screen; photo upload lives on the visit
   detail after the visit, where it is actually usable.
8. **Primary button: "Confirm booking".** Secondary: "Back to time".

**Payment (Review & pay)** keeps its layout — it is already the best summary
in the app — but its copy must be honest about the current model: while there
is no payment integration, the screen should say the appointment is confirmed
and payment is made to the nurse at the clinic, instead of "Payment is not
available yet / appointment is not confirmed". What "confirmed" means before
payments exist is open decision (b); the screen must not contradict it.

### 4.5 Appointments / aftercare — your visits, led by when

- **Upcoming:** cards led by **date and time** (large), then nurse, clinic,
  total; a status chip (Confirmed / Awaiting payment / Awaiting nurse
  confirmation) instead of a word buried in the subtitle; Reschedule / Cancel
  with the change-window rule stated on the card, and a disabled Reschedule
  that says *why* ("Change window closed 24 h before"). Add a **"Book again"**
  action here too, not only on completed visits.
- **Completed:** keep Book Again and Rate, keep the before/after media and the
  follow-up schedule — and surface **aftercare** on the visit detail when the
  API serves reviewed content (the aftercare model is fail-closed and renders
  nothing until then; when it renders, it belongs here, on the visit it
  relates to, not on the dashboard). The follow-up dates (+14 days, +3 months,
  +6 months) become tappable "Book your review" actions at each date, not just
  an information card — that is the recall loop (Pabau's "12-week recall goes
  out automatically", comparison report R-16; Linica's version is the customer
  tapping, not the nurse chasing).
- **Home stops embedding these lists.** The 360px tab card on Home goes away;
  My visits is the one place for visits.

### 4.6 Profile + auth (supporting, not the headline)

- **Profile becomes editable:** name, phone, email, date of birth as editable
  fields (the API already holds them; the screen just never offered editing).
  Avatar is the customer's initials in a teal circle — never the Flutter logo.
  Sections: **Your details** (editable), **Saved nurses** (new — the nurses
  the customer has booked or saved, one tap to rebook), **Reminders** (the
  information card stays, but as "what to expect"; toggles appear only when
  the customer-session work lands — gated, see (e)), **Sign out** as a quiet
  text action at the bottom, not a red button.
- **Auth becomes one flow:** sign-in and sign-up as two tabs of one screen,
  small logo, Google and Apple buttons on top when linica #31 lands, email +
  password below, one primary button. "Forgot password" becomes the real reset
  flow when ms-linica-api #26 lands; until then the screen says plainly that
  resets are coming, instead of sending a customer to a "clinic admin" they
  do not have.

---

## 5. What stays as-is, and why

- **Guest browsing without sign-in.** The storefront is public; the sign-in
  point stays at the Review step (confirmation), where the draft is already
  saved for guests. Moving sign-in earlier would cost the funnel its top.
- **No health information in the booking app.** Nothing in this proposal adds
  a health field, a medical question or a clinical note to the customer app.
  Consent, photography and prescriber approval live in the cosmetic workflow
  (Product 4), not here.
- **Server-computed prices and slot sizing.** Cart totals stay display-only;
  the server hold is the amount. The slot search keeps using the cart's total
  duration.
- **Change window, 5 PM cutoff, verification badges, contact gating.**
  The server's `changeableUntil`, the first-bookable-day rule, the verified
  badge and the rule that nurse phone/email appear only on a booking detail
  are all kept — they are correct, they just need better presentation.
- **Reminder / follow-up content.** The schedule, day-of checklist and
  follow-up dates are good content from the server; only their framing
  changes (into "What happens next").
- **Design tokens.** Figtree, teal `#0b6e5d`, 28px cards, soft shadow, mono
  references. The rethink is layout and flow, not a new look.
- **The payment screen's structure.** Summary cards, fee rows, per-line
  steppers, total, hold status — kept; only the copy about the current
  payment model changes.

---

## 6. Open decisions for Dee

These are product choices, not design choices. Nothing in §2–§4 should be
built until the ones marked ★ are recorded.

1. ★ **One funnel, or keep nurse-first as an equal path?** The proposal makes
   treatment-first *the* funnel and nurse-first a pre-filled shortcut. If
   nurses expect customers to start from *them* (their profile is their
   shopfront), the profile's "Book" may need to carry the customer straight
   to Time with the nurse's most popular treatment pre-selected, skipping the
   catalogue. Which entry do you want to be primary?

   **DECIDED 2 Dec 2026 (Dee) — the nurse-first-as-equal-path option is closed:**
   > "Usually first time customer search for a treatment first, then select a nurse based on our recommendation. However if they are repeat they may choose the previous nurse for a similar treatment."
   One funnel, treatment-first. First-time customers search for a treatment first, then select a nurse based on Linica's recommendation. Repeat customers may choose their previous nurse for a similar treatment — the "Book again" / saved-nurse path is the repeat entry point, not an equal nurse-first funnel. Still open: what "our recommendation" ranks on (availability, rating, distance, etc.) — recorded as an open question in the funnel story; no ranking rule is invented.
2. ★ **What does "confirmed" mean while there is no payment integration?**
   Today the payment screen says the appointment is *not confirmed* until paid
   — which means, today, no booking is ever confirmed. Is the model "confirmed
   on booking, pay the nurse at the clinic" (and the screen should say so), or
   "held until paid" (and bookings genuinely stay unconfirmed)? This decides
   the copy on the payment screen, the Upcoming status chips, and the
   nurse-confirmation card.

   **DECIDED 2 Dec 2026 (Dee):**
   > "We will take a booking fee which will go straight to nurses account. And non refundable"
   A booking fee is taken at booking, goes straight to the nurse's account, and is non-refundable. The booking is confirmed once the fee is paid. Still open (not decided): the fee amount, the payment provider, and whether the balance (if any) is paid at the clinic. This supersedes the earlier deposit model recorded on ms-linica-api #110 (refund requestable up to about a week before, then no refund) — recorded as a comment on #110; #110 stays open. Until fee collection is built (#110: provider + amount), the payment screen states the decided model and that fee collection is coming; what status/copy a booking shows in the meantime is an open question in the confirmation story, not something to invent.
3. **Calendar window: keep 5 days, or extend it?** The 5-day cap is a client
   rule (`booking_calendar.dart`, `maxSelectedDate`). Extending it (say, 4–6
   weeks with a month view) needs the slot search to answer for a longer
   window — a question for the API, not just the UI. Keep 5 days until
   decided; the month view in §4.3 shows the window that exists.
4. **Individual reviews on nurse profiles — show them or not?** The data is
   already fetched and discarded. Showing review text is the cheapest trust
   win, but AHPRA prohibits testimonials and the TGA restricts prescription
   advertising — the R-17 guards (aggregate rating + count only, never a
   reward for a review, no Schedule 4 names) are the boundary. Needs the
   adviser call recorded on linica #23 before any review text ships. If the
   answer is no, the profile keeps the aggregate only and §4.1 item 5 drops.
5. **Saved nurses / favourites?** The proposal adds a Saved nurses section to
   Profile and a "Book again" row to Home. Both are cheap (they are the
   customer's own bookings). Say yes or no; if yes, is saving explicit (a
   heart) or automatic (derived from past bookings)?
6. **Treatment taxonomy — who owns it?** The chips (Facials / Injectables /
   Peels) are hardcoded in the app today. A real category filter needs a
   category on the treatment record (API) and an owner for the list. Until
   that exists, the chips stay as they are and §3's "real category filters"
   waits.
7. **Home hero copy and "how it works".** The proposal adds a hero strip to
   Home. The line is yours — the website's "The software built for the nurse,
   not the clinic chain" is the brand line; the app's line should be the
   customer-facing version of it ("Book your nurse directly" or similar).
   Also: does Home get a short "how it works" (find → book → visit), or is
   that clutter for a returning customer?
8. **Reminder preferences in the app?** The Profile proposal holds toggles
   until the customer-session work lands (ms-linica-api #22/#23 note there is
   no customer session to save preferences against). Is that work wanted, or
   do reminders stay email-only with no in-app controls?
9. **"Next available" — how is it computed?** The chip needs the earliest free
   slot per nurse/treatment. That is a slot-search question (one call per
   nurse on the list would be expensive); the API may need a lightweight
   "next available" field. A product/API decision, not just a UI one.

---

## 7. Sources

- **Code on `main`** (`Linica-Co/fe-fltr-linica`, read 2 Dec 2026): routing,
  dashboard, nurse/treatment/clinic details and select screens, booking
  calendar and controller, confirmation, payment, appointments, profile,
  sign-in/sign-up, cart model, reminder/follow-up cards. File references are
  in §1.
- **Design system:** `Linica-Co/design` `DESIGN_SYSTEM.md` + `tokens.json`
  (Figtree/IBM Plex Mono, `#0b6e5d`, 28px radius, soft shadow).
- **Competitor research:**
  `~/workspace/research_notes/linica-competitor-comparison-20261128-0707/report.md`
  (Fresha/Booksy marketplace cards and fees, Timely reminders, Cliniko
  records, Pabau recall/aftercare, Aesthetic Record SmartMatch, R-07/R-08/
  R-16/R-17/R-29) and
  `~/workspace/research_notes/linica-competitor-recheck-20261201-1156/report.md`
  (DappleOS branded patient app + versioned roadmaps, Consentz ghosting +
  versioned consent, Idle room/device booking + WhatsApp agent, GlossGenius
  Reception, Fresha 1 Jan 2027 fee rule). Competitor facts are cited from
  those reports; nothing new was invented about competitors for this proposal.
- **Known product decisions** (from the project record): customers pay
  nothing; subscriptions nurses/clinics only; booking app holds no health
  information; sign-up always as a Customer; Google/Apple sign-in coming
  (linica #31); portfolio and aftercare render nothing until the API serves
  them; cosmetic workflow not being built right now.
- **Admin rethink:** `~/workspace/linica-issues/admin-ui-rethink.md` was
  still being written when this was finished, so the shared-language points
  in §2 are intent, not alignment to its text — reconcile the two documents
  once both have landed.
