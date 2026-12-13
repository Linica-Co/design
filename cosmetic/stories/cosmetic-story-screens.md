# Cosmetic story screens — Linica cosmetic workflow app (linica-cosmetic)

**Date:** 13 Dec 2026
**Status: Confirmed by Dheeraj, 13 Dec 2026 (designs only; product decisions 1–12 still open).** Previous status: design proposal for review (story screens; the confirmed shell lives on its own branch, see §0). No code. It covers every open story in Linica-Co/linica-cosmetic. Clickable prototype: [`cosmetic-story-screens.html`](cosmetic-story-screens.html). Open it in a browser. Use **View as** in the top bar to switch between Nurse, Clinic admin, Prescriber and Linica admin, and **Theme** to switch between System (the default), Light and Dark.
**Scope:** the whole cosmetic workflow app: the shell, navigation, every workflow step, the prescriber view, authorisations, plans, audit and settings. Desktop and tablet (landscape and portrait). Not a phone app.
**Visual language:** the Linica design system, unchanged: [`DESIGN_SYSTEM.md`](../../DESIGN_SYSTEM.md) and [`tokens.json`](../../tokens.json). That means Figtree + IBM Plex Mono, primary teal `#0b6e5d`, 28px card radius, 12px buttons, soft shadow and mint / sky / sand / rose fills. The prototype reuses the admin rethink's stylesheet verbatim and adds only the workflow pieces listed in §6. The app should feel like a room inside the admin app, not a new product.

**Ground rules for this proposal**

- **Example data only.** Every person, identifier (AHPRA, ABN, lot, reference) and product in the prototype is fictional and labelled "(example)". There is no real patient data and there are no real images.
- **No S4 product names** appear anywhere in this public repo or on any consumer-facing surface (TGA s42DL / Advertising Code). The clinician UI shows the product name from the nurse's own inventory record. The prototype uses "Toxin product A (example)" as a stand-in.
- **Gates are visible.** The photo, marking and prescribing screens carry a rose **"Build-gated — design only"** banner. They need lawyer + TGA adviser sign-off before any build (linica-cosmetic #1), and prescribing is also vendor-gated (#2, #4, #38). Concept-only stories (#6, #7, #14, #30) get no screens; §5 says why.
- **Owner decisions this follows (Dee, 13 Dec 2026):** the frontend is **Flutter** 3.47.8, like fe-fltr-linica and fe-fltr-inventory. The backend is **inside ms-linica-api**, on the same database and the main Flyway sequence ("Ms-linica-api is the center point for all the API calls"). The login policy is unchanged: customers register; nurses and clinics join through admin approval. Cosmetic is future scope; the closed beta is booking + inventory only.


## 0. Confirmed screens and how this file relates to them

On 13 Dec 2026 Dee confirmed the current cosmetic app shell screens as the design: the **Episodes list**, the **Episode detail with its 7-step workflow**, **Clients**, and **signed-out**. He also asked for a **dark theme with a toggle that defaults to the device theme**. Those confirmed screens and the dark theme are recorded on a separate design branch (`linica/cosmetic-confirmed-design-dark`). That branch is their source of truth, and this file does not redefine them.

This file covers the **story screens**: everything a story needs beyond the confirmed shell. That means the panels inside the seven workflow steps, the prescriber views, authorisations, plans, audit, funnel, settings and launch states. Where §2, §4.1 and §4.2 below describe the shell, list and detail, read them as context for how the story screens plug in. If they ever disagree with the confirmed design, the confirmed design wins.

---

## 1. Who uses it and how they get in

| Role | What they do here | How they arrive |
|---|---|---|
| **Nurse** | Runs each episode end to end: consents → photos → marking → suitability → prescriber → treat → finalise. | "Open cosmetic workflow" in the admin app (linica-cosmetic #32). |
| **Clinic admin** | Sees everything a nurse sees for the clinic's nurses, plus Audit and Funnel. Confirms retention destruction. | Same. |
| **Prescriber** (doctor / NP) | Uses the consult queue and consult room, approves / amends / declines each line, and pastes the prescription reference. | Same launch, once ms-linica-api has a Prescriber role (open decision D-PR). |
| **Linica admin** | Sees no clinical content by default. Uses Audit and break-glass (reason required, time-boxed, logged). | Same. |
| **Customer** | Never enters this app. Sees only a plain-language plan in the booking app (§4.12), with no product names. | — |

Launch states (prototype: **Launch states**):
- *Opening…* while the 60-second single-use token from the URL fragment is exchanged with ms-linica-api. The fragment is cleared at once.
- *Link expired*.
- *Link already used*. The attempt is logged and no detail is shown.

Signing out ends the session everywhere.

## 2. Information architecture and navigation

The shell matches the admin rethink. The left rail is open by default on desktop and collapses to icons; on tablet portrait it becomes a drawer. The top bar shows the section name. The rail is generated from the server-side role, so it never offers a route the API will refuse.

| Group | Entry | Route (Flutter, go_router) | Roles | Badge |
|---|---|---|---|---|
| Work | Episodes | `/episodes`, `/episodes/:id/:step` | Nurse, Clinic admin | Episodes needing action |
| Work | Authorisations | `/authorisations` | Nurse, Clinic admin, Prescriber | Expiring ≤ 14 days |
| Work | Treatment plans | `/plans`, `/plans/:id` | Nurse, Clinic admin | — |
| Prescribing | Consult queue | `/consults`, `/consults/:id` | Prescriber | Waiting consults |
| Oversight | Audit | `/audit/:tab` | Clinic admin, Linica admin | — |
| Oversight | Funnel | `/funnel` | Clinic admin, Linica admin | — |
| Setup | Settings | `/settings` | All | — |
| — | Launch | `/launch` (token exchange; not in the rail) | All | — |

**Identity strip (linica-cosmetic #13).** The top bar always shows who you are charting as: *Independent nurse* (mint tint) or *Clinic: name* (sky tint), with the AHPRA number and ABN in Plex Mono. Switching identity in the rail footer re-tints the strip and the top-bar underline, so a treatment is never recorded under the wrong practice. Every record stores the identity it was made under.

## 3. Page pattern

The page pattern is exactly the admin rethink's §2.3:
- A page header: Figtree 800 title, a one-line purpose, and the primary action on the right.
- Content in 28px cards on `bgSoft`.
- Pastel fills by *kind* of content: mint = done/ok, sand = waiting, rose = gate or attention, sky = reference.
- Identifiers in IBM Plex Mono.
- Real empty states.
- Destructive or irreversible actions confirm first.
- A read-only view before edit.

**Workflow stepper.** The episode detail shows seven step cards in one row, which scrolls horizontally on tablet portrait. Each card has a number disc, a label, its issue refs in mono, and a rose ◆ if the step is build-gated. Done is mint with a teal check, current has a teal outline, and selected has a teal focus ring. A step's card can be reached only when its prerequisites are met: consent 2 for photos, consent 3 + suitability for the prescriber step, and a valid authorisation for treat.

## 4. Screens

Each entry gives the screen's story, what it shows, its states and the rules it enforces. The API shapes are in each issue's plan; all endpoints are under ms-linica-api `/cosmetic/**`.

### 4.1 Episodes (list) — #33
From top to bottom:
- Stat cards: In progress, Awaiting consult, To finalise, Authorisations expiring ≤ 14 days.
- Status chips: All, Draft, Awaiting consult, Approved, Treated, Closed.
- A table with Episode (mono), Client, When, Area, Current step and a Status tag. A row opens the episode at its current step.

**New episode** picks a client (own clients only) and links a booking. Clients under 18 cannot start an episode at launch (D-U18). States:
- Empty: "No episodes with this status."
- Loading: skeleton rows.
- Error: an inline card with Retry.

### 4.2 Episode detail + stepper — #33
The header card shows the episode id and time (mono), client name, area, adult check and allergies, with the status tag on the right. Below it come the stepper (§3) and the selected step's panel (4.3–4.9).

### 4.3 Consents — #34, #13
Five cards in a two-column grid:
- **Treatment**: required before Treat. Includes the off-label clause, locked.
- **Clinical photography**: required before Photos.
- **Prescriber telehealth**: required before the consult.
- **AI training**: opt-in, off by default, never a condition of treatment. Training itself is concept-only (#6).
- **Marketing images**: opt-in, recommended off at launch (D-MKT).

Each card shows a status tag, the text version (mono), signer, witness and method. Its actions are *Capture consent*, *Send copy* and *Revoke…*; a revocation is timestamped and never deletes the signed record. The capture modal holds a verbal-discussion reminder, the pinned text version (wording supplied by the lawyer; placeholder for now), a signature pad and a witness tick. A sand card explains the under-18 rule.

### 4.4 Photos (design only, gated) — #35, #10
A rose gate banner sits at the top.
- Left: the live in-app camera with a centre guide and an optional **ghost overlay** (#10) of the last visit's photo for the same area at about 40%.
- Right: view tiles for Front, Left 45°, Right 45° and Oblique/other. Captured tiles turn teal.

A note states the rules: photos are never saved to the gallery; EXIF/GPS is stripped on the device and verified on the server; storage is private; URLs are short-lived; every view is logged; originals are immutable.

### 4.5 Marking → line items (design only, gated) — #36, #15
A rose gate banner sits at the top.
- Left: the photo with numbered pins (teal = proposed/approved, amber = amended, deep rose = declined), plus *Add mark → line item* and *Undo*, which restores the previous annotation version.
- Right: the line-item table (#, zone, product + batch in mono, amount, technique) and the active note template (#15).

The **product picker** modal lists the nurse's stock from ms-linica-api inventory. Expired, recalled and out-of-stock batches appear disabled, each with a rose reason tag. In the build, the canvas is a placeholder face chart until images are unlocked: marking can work against a chart diagram without storing a photo (see D-CHART).

### 4.6 Suitability (incl. BDD screen) — #37
- Left: four sections, each marked Done or To do: Motivation, Expectations, History, and Psychological screen (incl. BDD). The clinical adviser chooses the screening instrument and wording; the design reserves the slot and does not invent questions.
- Right: an outcome choice of Suitable / Concern raised → refer and pause / Not suitable → close. A concern stores the BDD flag and the referral.

This is not a diagnosis.

### 4.7 Prescriber handoff (design only, gated) — #38, #8, #9, #2, #4
A rose gate banner (adviser + vendor) sits at the top, then three cards:
1. **Submit plan**: line items, suitability, photos, consent 3.
2. **Real-time consult**: mode, start/end in mono, prescriber + AHPRA verified. This is a manual handoff to the prescriber's platform.
3. **Prescription reference**: external system, reference, valid until, repeats.

Below the cards is the per-line decisions table (approved / amended / declined, plus the final amount). There is **no "approve all"**. When the administration address is in NSW, an NSW card (#8) shows the written-direction fields.

### 4.8 Treat — #39, #9, #15
- A sand note gives the authorisation reference, its validity, and the repeats left now and after this treatment.
- The line-item table shows the approved amount, the actual amount given (input), batch + expiry, and an adverse-event action. Declined lines are greyed out with "Declined — cannot be treated".
- The follow-up date is **set by the nurse**. The app reminds; it never recommends when to repeat.
- A note-template card is prefilled from the marks.

### 4.9 Finalise + payment — #39
- Left: a stock deduction preview per batch (approved / used / deduct) and the mismatch rule: a mismatch is flagged for admin review and the episode still finalises.
- Right: the booking reference, the 10% booking fee paid at booking (it is the deposit, under the 48h cancel rule from ms #67), and the balance. The balance is requested in the client's booking app once the nurse confirms the client is present, and is paid in the app (Dheeraj, 13 Dec 2026, linica #3 row 2).

The **Finalise episode** confirm modal spells out everything that happens in the one transaction, and that corrections are new entries.

### 4.10 Prescriber: consult queue + consult room — #38
The queue lists episode, nurse, client, lines and suitability, with *Start consult*. The room has two sides:
- Left: the partner platform's video (handoff window) with a timer, and the prescriber's own assessment (required).
- Right: one card per line with Approve / Amend… / Decline.

Ending the consult records start, end and mode. The prescriber issues the script in their own e-prescribing system and pastes the reference.

### 4.11 Authorisations — #9
A table with client, reference (mono), prescriber, substances, repeats (as dots plus a count), expiry, and status (Valid / Expires in N days / Expired — new consult). An expiry never silently extends.

### 4.12 Treatment plans — #11
A plan card shows the versions (with a current tag) and steps marked Done / Booked / Recommended, with *Share with client* and *See earlier versions*. A sky card shows the client's booking-app copy in plain language, with no product names.

### 4.13 Audit — #40
Four tabs, plus Export CSV:
- **Audit log**: time, actor, action (mono), detail, episode, device.
- **Image access**: viewer, role, image, reason. Break-glass rows are rose.
- **Retention**: episodes past their retain-until date, with *Confirm* per batch. The job destroys them and logs a certificate.
- **Break-glass**: a request with a written reason, a 30-minute window, and a notification to the record holder.

### 4.14 Funnel — #5
Horizontal bars per step, from Started to Finalised, showing counts only. No images, no treatment details and no patient data.

### 4.15 Settings — #34, #15, #13
- Consent texts: five, versioned. Publishing a new version never changes signed records.
- Note templates: anti-wrinkle and filler, in draft until clinical review.
- Identities: independent, or clinic with ABN.

## 5. Concept-only stories — deliberately no screens

- **#6 Phase-2 AI image processing** and **#7 AI scribe** are concept only. Neither is built without TGA classification, clinical governance and legal review. The only UI hook designed now is consent 4 (AI training opt-in) in §4.3, which records consent and revocation and nothing else.
- **#14 Plain-English insights agent** is concept only. If it is ever built, it lives in the admin app's reporting (with linica #26), not in this clinical app, and answers from business data only.
- **#30 MCP server** has no UI. It exposes the same ms-linica-api endpoints as tools for the nurse's own AI, never exposes photo bytes, and never approves anything.

## 6. Components added for this app

All are built from existing tokens; nothing new goes into `tokens.json`.

| Component | Built from | Notes |
|---|---|---|
| Workflow stepper card | card + status chip + teal-soft disc | done / current / selected / gated ◆ |
| Gate banner | rose fill + `rose-deep` text + alert icon | Also a sand variant for warnings |
| Identity strip | pill on mint or sky + Plex Mono ids | Re-tints the top-bar underline |
| Consent card | card + status chip + kv list | Locked-clause note box |
| Marking pin | 28px disc, teal / amber / rose-deep | Static 24px variant in tables |
| Batch picker row | pick row + rose reason tag | Disabled when blocked |
| Repeat dots | teal dots, Plex Mono count | Always paired with the number (not colour alone) |
| Camera / video frame | dark ink panel `#1d2b27` | Ghost overlay in dashed mint |

In Flutter these become widgets under `lib/widgets/` that read `LinicaTokens`, the ThemeExtension the other Flutter apps hand-port from `tokens.json` into their theme file. Dark mode follows design #15's dark tokens (§6a).

## 6a. Dark theme for every story screen

The theme toggle offers **System** (the default; it follows `prefers-color-scheme` and updates live when the device changes), **Light** and **Dark**. It matches the confirmed shell's toggle. The choice is stored per user. Dark values come only from the design #15 dark tokens in `tokens.json` / `DESIGN_SYSTEM.md`; nothing new is invented. The prototype implements every screen in both themes.

| Element | Light | Dark |
|---|---|---|
| Page / app / card | `bgSoft` / `surface` | `page #070c0a` / `bg #0d1512` / `surface #16211b`; table headers and subtle fills `surface-2 #1c2a22` |
| Text | `ink` / `ink2` / `ink3` | `#edf4f0` / `#b7c8c0` / `#8ba398` |
| Primary button, active tab/chip, done step disc | white on `#0b6e5d` | **dark ink `#12211d` on `#2ea98d`** (5.69:1; white on dark teal fails and must not ship) |
| Stepper: done / current | mint / teal outline | `mint #173528` / `#2ea98d` outline |
| Gate banner (rose) | rose fill + `rose-deep` text | `#3c2721` fill + `error #f0938c` text (6.15:1) |
| Sand warnings, amended pins | sand + amber | `#3a3018` + `warning #e0aa4e` |
| Declined pins / tags | `rose-deep` | `#f0938c` with dark-ink number |
| Identity strip | mint / sky pill | `#173528` / `#17293c` pill; top-bar underline in the same colour |
| Camera, video and face-chart canvas | ink panel `#1d2b27` | `page #070c0a`; chart outline `line #27382f` |
| Shadows | card shadow | `darkShadow` / `darkShadowSm` |

In Flutter, every widget reads `LinicaTokens` through `Theme.of(context).extension`. `ThemeMode.system` is the default, and the toggle sets `light`/`dark`. Each story's golden tests run in **both** themes at desktop (1366×1000) and tablet (1024×1366).

## 7. Accessibility

The app follows [`accessibility.md`](../../accessibility.md):
- Status is never shown by colour alone: every tag has text, pins have numbers, and gate banners have an icon and words.
- Touch targets are at least 44px on tablet.
- Focus is visible.
- Plex Mono identifiers are at least 13px.
- The stepper is a list of buttons, with `aria-current` on the current step.

## 8. Open decisions this design depends on

These are tracked with recommendations in the linica-cosmetic #1 plan comment (13 Dec 2026) and the vault owner-decision queue:
- D-PR: prescriber model + Prescriber role.
- D-VID: video.
- D-U18: under-18s.
- D-MKT: marketing images.
- D-CUST: data custodian.
- D-AI: AI scope.
- D-ADV: adviser budget.
- D-IMG: image storage.
- D-HOST: Flutter web hosting.
- D-CHART: face chart before images unlock.

## 9. Sources read for this design (13 Dec 2026)

- Aesthetic Record: injection markings on a face chart (product, units, drag, orientation). https://learn.aestheticrecord.com/en/articles/9274968-add-edit-or-move-injection-markings
- Pabau GO: drawing and injection plotting on a treatment-form face chart, with ML/SU/U units, areas and batch/lot entry. https://support.pabau.com/en/pabau2/how-to-draw-and-plot-on-a-treatment-form-in-the-pabau-go-app
- Pabau: before/after photos saved to the client card, with prompts in the patient journey. https://pabau.com/features/before-and-after-photo-software/
- Consentz: drawing tools, ghosting to line up photos, and treatment plans with intervals. https://www.consentz.com/photos-records/
- Zenoti: product, units per zone, lot and expiry per injectable; guided capture and overlays. https://www.zenoti.com/medical-spa-software/injectables-and-filler-clinics
- AestheticX: AHPRA & ABN on every identity, an off-label clause on every consent, the nurse raises an authorisation and the doctor approves or sends it back, repeats on the patient file, Australian data residency. https://www.aestheticxgroup.com/
- Cliniko: built-in telehealth, joined from the appointment, with picture-in-picture beside the record. https://help.cliniko.com/en/articles/3821110-an-overview-of-how-telehealth-works-with-cliniko
- Ahpra: Guidelines for registered health practitioners who perform non-surgical cosmetic procedures (BDD assessment, under-18 cooling-off, image consent). https://www.ahpra.gov.au/Resources/Cosmetic-surgery-hub/Cosmetic-procedure-guidelines
