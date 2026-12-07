# Linica route specs

Each booking and inventory route below is listed once, with the PNG it must match or `missing`. States of the same route point at additional artboards but do not add a second route row.

A **design-oriented PR is not done** until a screenshot of the implementation is compared with the named PNG for that route (or with each named state PNG, when several exist). Do not add that check to `fe-fltr-linica` or `fe-fltr-inventory` from this issue.

PNG names are paths in this repository. The typo in `decommissioned/booking-app/nurse-page-seletced.png` is the existing filename. Prototype labels in `decommissioned/prototype/index.html` are not used when the pixels show a different screen.

Implementation notes in italics are the current Flutter route names, observed read-only in `fe-fltr-linica` (`lib/routing.dart`) and `fe-fltr-inventory` (`lib/main.dart`). They are not design requirements.

## Booking

| Route | PNG | Notes |
| --- | --- | --- |
| Sign in | [`decommissioned/booking-app/signin.png`](decommissioned/booking-app/signin.png) | *App: `/signin`.* |
| Sign up | [`decommissioned/booking-app/signup.png`](decommissioned/booking-app/signup.png) | *App: `/signup`.* |
| Dashboard | [`decommissioned/booking-app/current-services-name-4.png`](decommissioned/booking-app/current-services-name-4.png) | Upcoming tab. Completed tab of the same route: [`decommissioned/booking-app/current-services-name-6.png`](decommissioned/booking-app/current-services-name-6.png). *App: `/dashboard`.* |
| Clinic select | [`decommissioned/booking-app/treatment-location.png`](decommissioned/booking-app/treatment-location.png) | Selected state: [`decommissioned/booking-app/treatment-location-selected.png`](decommissioned/booking-app/treatment-location-selected.png). *App: `/clinic/select`.* |
| Clinic details | missing | *The app has `/clinic/details`. No artboard in `decommissioned/booking-app/` shows a dedicated clinic details screen.* |
| Nurse select | [`decommissioned/booking-app/select-nurse.png`](decommissioned/booking-app/select-nurse.png) | Selected state: [`decommissioned/booking-app/nurse-selected.png`](decommissioned/booking-app/nurse-selected.png). *App: `/nurse/select`.* |
| Nurse details | [`decommissioned/booking-app/nurse-page.png`](decommissioned/booking-app/nurse-page.png) | Selected treatment and location: [`decommissioned/booking-app/nurse-page-seletced.png`](decommissioned/booking-app/nurse-page-seletced.png). *App: `/nurse/details`.* |
| Treatment select | [`decommissioned/booking-app/treatments.png`](decommissioned/booking-app/treatments.png) | Selected items in the cart: [`decommissioned/booking-app/treatment-selected.png`](decommissioned/booking-app/treatment-selected.png). *App: `/treatment/select`.* |
| Treatment details | missing | *The app has `/treatment/details`. `treatment-selected.png` is the treatment list with a cart footer, not a single-treatment details screen. `treatment-selected-5.png` is a Book a Time / reschedule calendar and is listed under Booking slot.* |
| Booking slot | [`decommissioned/booking-app/treatment-time-selected-1.png`](decommissioned/booking-app/treatment-time-selected-1.png) | Further states: [`treatment-time-selected-2.png`](decommissioned/booking-app/treatment-time-selected-2.png) (second date outlined, slots still off), [`treatment-time-selected-3.png`](decommissioned/booking-app/treatment-time-selected-3.png) (slot selected). Reschedule journey: [`decommissioned/booking-app/treatment-selected-5.png`](decommissioned/booking-app/treatment-selected-5.png). *App: `/booking`.* |
| Review and pay | [`decommissioned/booking-app/review-pay.png`](decommissioned/booking-app/review-pay.png) | *App: `/payment`.* |
| Confirmation | [`decommissioned/booking-app/review-pay-done.png`](decommissioned/booking-app/review-pay-done.png) | Still uses Review & Pay chrome, plus “Thank you! Payment will be onsite”. *App: `/confirmation`.* |
| Appointments | [`decommissioned/booking-app/booking-pre-appointment.png`](decommissioned/booking-app/booking-pre-appointment.png) | Pre-visit appointment details. *App: `/appointments`.* |
| Profile | missing | *The app has `/profile`. No profile artboard is in `decommissioned/booking-app/`.* |

## Inventory

| Route | PNG | Notes |
| --- | --- | --- |
| Sign in | [`decommissioned/inventory-app/signin.png`](decommissioned/inventory-app/signin.png) | Same layout family as the booking sign-in artboard, but the files are not identical. *App: `SignInScreen` (no named path).* |
| Sign up | [`decommissioned/inventory-app/signup.png`](decommissioned/inventory-app/signup.png) | *App: `SignUpScreen`, pushed from sign-in.* |
| Overview | [`decommissioned/inventory-app/overview.png`](decommissioned/inventory-app/overview.png) | Warning state: [`decommissioned/inventory-app/overview-low-un-allocated-stock.png`](decommissioned/inventory-app/overview-low-un-allocated-stock.png). *App: `OverviewScreen`, first tab, labelled “Inventory” in the current three-tab shell.* |
| Stock detail | [`decommissioned/inventory-app/details.png`](decommissioned/inventory-app/details.png) | *App: pushed from overview or list; no named path.* |
| Reports | [`decommissioned/inventory-app/reports.png`](decommissioned/inventory-app/reports.png) | Warning state: [`decommissioned/inventory-app/report-outside-temps.png`](decommissioned/inventory-app/report-outside-temps.png). *App: `ReportsScreen`.* |
| Profile | missing | *The app has `ProfileScreen` as the third tab. No profile artboard is in `decommissioned/inventory-app/`.* |

## Additional artboards (not in the required route list)

These files exist in the repository and must not be used to invent a new required route.

| Artboard | What the pixels show |
| --- | --- |
| [`decommissioned/inventory-app/inventory.png`](decommissioned/inventory-app/inventory.png) | Inventory list (Group Based / Individual, with a “Recommended Reorder” block). The mockup bottom navigation has four destinations — Overview, Inventory, Reporting, Profile — so this is a separate list screen from Overview. The current Flutter shell does not expose this as its own tab. |
| [`decommissioned/inventory-app/home.png`](decommissioned/inventory-app/home.png) | An icon-cloud placeholder with a three-item bar (Overview, Wallet, Profile). It is not an operations overview. Where this should sit in the product is an existing open question, not something to invent here. |

Building the missing clinic details, treatment details, and profile screens, and deciding the inventory home / list information architecture, belongs to the app issues already filed. This document only records the gaps.
