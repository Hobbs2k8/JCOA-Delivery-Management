# JCOA Delivery Management: Project Specification

| | |
|---|---|
| Status | Draft 0.1, design phase. No application code yet |
| Date | 2026-12-18 |
| Companion documents | [PRIVACY_POLICY.md](PRIVACY_POLICY.md) (canonical data-handling policy) · [ARCHITECTURE.md](ARCHITECTURE.md) · [MATH_SPEC.md](MATH_SPEC.md) · [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) · [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) · [TEST_CASES.md](TEST_CASES.md) · [AGENTS.md](AGENTS.md) |

---

## 1. Purpose

The Jefferson Council on Aging (JCOA) delivers about **1,100 meals a day, Monday to Friday, around midday**, on **51 established driver routes**. Drivers collect prepackaged meals at assigned neighborhood **senior centers** and take them to recipients' homes. Many seniors have a long relationship with their regular driver.

Today route addresses live in Google Sheets and routing is done by hand in MapQuest. Routes sometimes overlap. There is no central record of routes, drivers, availability or mileage. Drivers are reimbursed per mile.

This project builds a **separate, purpose-built application** that:

1. keeps one authoritative database of recipients, drivers, senior centers and routes;
2. keeps routes **stable** and improves them **carefully**, protecting driver–recipient relationships;
3. handles daily operations: absences, substitutes, new and departing recipients;
4. tracks planned and actual mileage and produces reimbursement reports;
5. gives coordinators a dashboard and drivers a mobile app.

## 2. Stakeholders and users

| Role | Who | Main needs |
|---|---|---|
| **Coordinator** | JCOA nutrition / delivery staff | Maintain recipients and routes, handle absences, approve optimizations, watch the day's progress, run reports |
| **Administrator** | JCOA IT or program lead | Users and roles, configuration (rates, capacities, windows), data retention, imports |
| **Driver** | Paid or volunteer drivers | Today's route on a phone, navigation, mark deliveries, report problems, log mileage |
| **Senior-center staff** *(optional role)* | Site managers | See which routes leave their center today and how many meals to stage |
| **Finance / auditor** *(read-only)* | JCOA finance | Mileage and reimbursement reports, audit trail |
| **Recipient** | Seniors | Not a system user. Their interest: the same friendly driver, on time, privacy respected |

## 3. Scope

### 3.1 In scope (the 15 required capabilities)

| # | Capability | Section |
|---|---|---|
| C1 | Central recipient, driver, senior-center and route database | §5.1 |
| C2 | Persistent routes with ordered stops and road-based geometry | §5.2 |
| C3 | Stop-order optimization within a route (TSP) | §5.3 |
| C4 | Controlled cross-route optimization that minimizes relationship disruption | §5.3 |
| C5 | Driver profiles and weekly availability | §5.4 |
| C6 | Temporary reassignment when a regular driver is unavailable | §5.4 |
| C7 | Incremental insertion and removal of recipients | §5.5 |
| C8 | Multi-depot routing across senior centers | §5.3 |
| C9 | Capacity, workload and delivery-time constraints | §5.3 |
| C10 | Planned and actual mileage tracking | §5.6 |
| C11 | Configurable mileage reimbursement calculations and reports | §5.6 |
| C12 | Coordinator dashboard: routes, availability, delivery progress | §5.7 |
| C13 | Mobile driver interface: navigation, confirmations, optional photos | §5.8 |
| C14 | History, audit log, access control, secure data handling | §5.9 |
| C15 | Google Sheets and spreadsheet import/export | §5.10 |

### 3.2 Out of scope (for version 1)

- Meal production, menu planning and kitchen inventory.
- Recipient eligibility assessment and case management (we store only the enrollment status the program gives us).
- Billing, donations and grant reporting beyond delivery counts and mileage.
- Real-time GPS tracking of drivers (possible later as opt-in; see §8).
- Notifications to recipients or families (possible later).
- Native iOS/Android apps (the driver interface is an installable web app).

## 4. Domain glossary

| Term | Meaning |
|---|---|
| **Recipient** | A person enrolled to receive meals. Personal data is sensitive. |
| **Delivery location** (stop) | A geocoded address where meals are left. Several recipients may share one (couples, apartment buildings). The optimizer works on **locations**, not people. |
| **Senior center** (depot) | A site where drivers pick up meals. Each route starts at exactly one center. |
| **Route** | A named, persistent sequence of stops starting at a senior center, e.g. "Center A, Route 07". Routes are versioned. |
| **Route version** | An immutable snapshot of a route's ordered stops and geometry, valid from a date. |
| **Permanent assignment** | The standing link *route → regular driver* (and *recipient → route*). Changes only by explicit, approved decision. |
| **Temporary assignment** | A date-bound override for operations, e.g. a substitute driving Route 07 on 2027-01-12. Never changes the permanent assignment. |
| **Route run** | One route on one service date: the operational instance (driver, stops, status, mileage). |
| **Delivery** | One recipient's meal(s) on one route run, with an outcome (delivered, not home, refused, skipped…). |
| **Proposal** | The output of an optimization: a set of changes to routes and assignments that a coordinator reviews, edits and approves or rejects. Optimizations never change live routes directly. |
| **Disruption** | A recipient moving to a route whose regular driver is different from their current regular driver. |
| **Locked** | A recipient (or stop position, or route) that optimization may not move. |
| **Infeasible** | A situation where no plan satisfies all hard constraints. Always reported, never hidden. |

## 5. Functional requirements

Each requirement has an ID used in [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) and [TEST_CASES.md](TEST_CASES.md). **MUST** = required for version 1; **SHOULD** = expected; **MAY** = optional.

### 5.1 Core data (C1)

- **FR-DATA-1** MUST store recipients with: identity (name, phone, emergency contact), enrollment status and dates, delivery location, meal count and meal type codes, delivery notes, access notes (gate code, pet, key safe), preferred/required time window, language, and flags (needs check-in, lives alone).
- **FR-DATA-2** MUST separate personal data (name, phone, notes) from operational data (location, meal count, window) so components that don't need personal data (optimizer, analytics, logs) run without it, while authorized users, the driver app and authorized exports can use it in full (see [DATABASE_SCHEMA.md §3](DATABASE_SCHEMA.md), [PRIVACY_POLICY.md §5](PRIVACY_POLICY.md)).
- **FR-DATA-3** MUST store senior centers with address, coordinates, pickup window (meals ready from / until), staging capacity and operating days.
- **FR-DATA-4** MUST store drivers with contact details, home area (optional, for substitute matching), vehicle capacity (meals), qualifications (e.g. can carry frozen/hot), reimbursement category, active status.
- **FR-DATA-5** MUST keep every change to these entities in history (who, when, before, after).
- **FR-DATA-6** MUST geocode addresses, show the match quality, and let a coordinator place or correct a pin by hand. A location without a confirmed point MUST NOT be routed silently; it appears on a "needs location" list.
- **FR-DATA-7** MUST detect probable duplicates (same normalized address + similar name) on entry and import.

### 5.2 Persistent routes (C2)

- **FR-ROUTE-1** MUST store each route as: home senior center, regular driver, service days, ordered stop list, road geometry (polyline), planned distance and duration, and whether the route returns to the center (configurable per route; default from global setting).
- **FR-ROUTE-2** MUST version routes: any change creates a new route version with an effective date. Past route runs keep pointing at the version they used.
- **FR-ROUTE-3** MUST compute geometry, distance and duration from a road network (OSRM or approved service), not straight lines. Straight-line estimates MAY be used only as a labeled fallback when the routing service is down.
- **FR-ROUTE-4** MUST allow manual reordering and moving of stops, with instant recalculation of distance/time and constraint checks.
- **FR-ROUTE-5** SHOULD allow different stop lists per weekday (some recipients receive meals only on certain days) by computing each day's run from the route's stop list filtered by each recipient's delivery days.

### 5.3 Optimization (C3, C4, C8, C9)

All optimization produces a **proposal** (FR-OPT-1); details in [MATH_SPEC.md](MATH_SPEC.md).

- **FR-OPT-1** No optimizer writes to live routes. Each run produces a proposal with a diff (stops moved, order changes, distance/time deltas, disruption count, constraint report) that a coordinator approves in whole or in part.
- **FR-OPT-2** *Single-route sequencing (TSP).* Reorder one route's stops to minimize the weighted distance/time cost, respecting time windows and locked positions.
- **FR-OPT-3** *Multi-route, multi-depot optimization (CVRP / VRPTW / MDVRP).* Reassign stops between selected routes (one center, several centers or all) subject to capacity, duration, time-window and center constraints.
- **FR-OPT-4** *Disruption control.* The coordinator chooses a **scope** (which routes may change), a **disruption budget** (max recipients that may change regular driver), per-recipient **locks**, and a **continuity weight**. The optimizer minimizes cost including a relationship-continuity penalty.
- **FR-OPT-5** *Invariants (hard).* Every accepted proposal and every daily plan MUST satisfy:
  - (I1) every active recipient scheduled for that day appears **exactly once**, or is listed in the infeasibility report with a reason;
  - (I2) no duplicate deliveries;
  - (I3) no route is assigned to a driver who is unavailable that day or already driving an overlapping run;
  - (I4) locked items are unchanged.
  These are checked by an **independent verifier** (not the solver) before a proposal can be shown or approved.
- **FR-OPT-6** *Infeasibility reporting.* When constraints cannot all be met, the system MUST say which recipients/routes, which constraint (capacity, duration, window, no driver), and suggest relaxations (add a route, widen a window, allow a different center). It MUST NOT drop anyone silently.
- **FR-OPT-7** *Objectives.* Minimize, with configurable weights: total distance, total travel time, workload imbalance, geographic overlap between routes, and driver–recipient reassignments. Default weights put continuity first (see [MATH_SPEC.md §3](MATH_SPEC.md)).
- **FR-OPT-8** *Determinism.* Given the same input data, configuration and random seed, the optimizer MUST produce the same output. Runs use a time limit *and* a fixed seed; the proposal records both.
- **FR-OPT-9** *Explainability.* Each proposal shows, per moved recipient, the reason class (closer route, capacity relief, overlap reduction) and the cost delta.

### 5.4 Drivers, availability and temporary reassignment (C5, C6)

- **FR-DRV-1** MUST store each driver's weekly availability pattern (by weekday) and dated exceptions (vacation, sick, one-off availability).
- **FR-DRV-2** MUST show, for any date, routes whose regular driver is unavailable ("uncovered routes").
- **FR-DRV-3** MUST suggest substitutes for uncovered routes, ranked by: has driven this route before, knows the area, is available, distance from home or center, current workload. The coordinator confirms. This creates a **temporary assignment** for that date range only.
- **FR-DRV-4** MAY, when no substitute exists, propose **splitting** an uncovered route among neighbouring routes for that day only (temporary stop reassignment), subject to capacity and duration. Recipients' permanent route is unchanged.
- **FR-DRV-5** MUST reject any assignment of an unavailable driver, or of one driver to two runs that overlap in time.
- **FR-DRV-6** Temporary assignments MUST expire automatically and MUST NOT alter permanent assignments, route versions, or continuity baselines.

### 5.5 Enrollment changes (C7)

- **FR-ENR-1** MUST support adding a recipient with a start date: the system proposes the best route(s) by **cheapest feasible insertion**, showing the top 3 options with added distance/time and constraint slack. The coordinator picks one; the route gets a new version effective on the start date.
- **FR-ENR-2** MUST support ending or pausing a recipient (hospital stay, moved away): removal from the route from the end date, with the new distance/time shown.
- **FR-ENR-3** SHOULD handle the monthly volume (~90 additions, 30–40 removals) as a batch: "insert all pending recipients" produces one proposal.
- **FR-ENR-4** MUST flag routes whose quality has drifted (e.g. distance > X% above a re-optimized order, or near capacity) so coordinators know when a wider re-optimization is worth it.

### 5.6 Mileage and reimbursement (C10, C11)

- **FR-MIL-1** MUST record **planned mileage** for each route run from the route version's road distance, plus configured legs (driver home → center, last stop → center or home) per the active reimbursement policy.
- **FR-MIL-2** MUST record **actual mileage** from driver entry (start/end odometer or trip miles), with optional photo of odometer, and MAY record GPS-derived distance if GPS tracking is later enabled.
- **FR-MIL-3** MUST flag variances where actual exceeds planned by more than a configurable threshold (default 15% or 5 miles) for coordinator review; reviewed entries record the decision and reason.
- **FR-MIL-4** MUST support configurable reimbursement policies: rate per mile with effective dates, which legs are reimbursable, basis (planned, actual, or lesser of the two), per-day and per-period caps, rounding rule, and driver category (staff vs volunteer).
- **FR-MIL-5** MUST produce reimbursement reports per driver per period (CSV/XLSX/PDF) with line items per run, totals, policy version used, and approval status. Approved periods are locked; corrections are new adjustment lines, never edits.

### 5.7 Coordinator dashboard (C12)

- **FR-DASH-1** Today view: every route run with driver, status (not started / in progress / done), delivered vs total stops, problems, last activity time; map with route lines and stop states.
- **FR-DASH-2** Availability calendar: drivers × days, uncovered routes highlighted, one-click substitute suggestion.
- **FR-DASH-3** Route editor: map + ordered list; drag to reorder or move stops; live metrics and constraint warnings.
- **FR-DASH-4** Optimization workspace: choose scope and settings, run, review proposal diff on map and table, approve all or part.
- **FR-DASH-5** Alerts: route with no activity for N minutes after expected start, problem deliveries (not home, needs welfare check), mileage variances, recipients needing a location.

### 5.8 Driver mobile interface (C13)

- **FR-MOB-1** Installable web app (PWA) usable on common Android and iPhone browsers, large text and touch targets, works with weak or no signal (offline queue).
- **FR-MOB-2** Shows today's assigned run(s): ordered stops, meal counts and types, and the recipient information needed to deliver: name or display label (configurable), address and unit, access and delivery instructions, and a contact phone if JCOA enables it (PRIVACY_POLICY P5). Nothing beyond what delivery needs.
- **FR-MOB-3** Navigation hand-off to Google Maps / Apple Maps per stop (and optionally whole-route links within those apps' waypoint limits), plus an in-app map.
- **FR-MOB-4** Delivery actions: Delivered, Not home, Refused, Problem (with reason list and note). Each action timestamps locally and syncs when online; repeated taps are idempotent.
- **FR-MOB-5** Optional photo at delivery (configurable per program), compressed on device, location metadata stripped, stored privately.
- **FR-MOB-6** Start/finish run with odometer entry (FR-MIL-2).
- **FR-MOB-7** Welfare flag: a "Not home" for a recipient marked *needs check-in* raises an immediate coordinator alert.
- **FR-MOB-8** Driver data on the phone is cleared after a configurable retention (default 7 days).

### 5.9 History, audit, access control, security (C14)

The production system processes JCOA's real recipient, driver and delivery data; that processing is required, not optional (see [PRIVACY_POLICY.md §3](PRIVACY_POLICY.md)). The requirements below are the safeguards around it; the full policy, including the difference between production and development data, is in PRIVACY_POLICY.md.

- **FR-SEC-0** MUST support authorized production processing of real data: importing JCOA's spreadsheets and records, managing real recipient and driver profiles, geocoding and routing real addresses, maintaining assignments, recording deliveries, mileage and reimbursement, and authorized reporting and exports (PRIVACY_POLICY §3).
- **FR-SEC-1** Role-based access control: Administrator, Coordinator, Center staff, Driver, Auditor (read-only). Drivers see only their own assigned runs and only on the service date (configurable look-ahead).
- **FR-SEC-2** Append-only audit log of all writes and of reads of personal data in bulk (exports), with actor, time, entity, action, before/after (high-sensitivity fields recorded as "changed" without plaintext values, PRIVACY_POLICY S7).
- **FR-SEC-3** Encryption in transit (TLS) and at rest (disk + column-level encryption for personal fields).
- **FR-SEC-4** Strong authentication: SSO (Google Workspace / Microsoft 365) or password + TOTP for staff; drivers via per-device enrollment link + PIN.
- **FR-SEC-5** Data retention policy, configurable: e.g. delivery photos 90 days, delivery records 7 years (to confirm with JCOA), departed recipients' personal data anonymized after N years.
- **FR-SEC-6** Data sent to external services is minimized and limited to approved integrations listed in the data-flow register (ARCHITECTURE.md §9), with the fields allowed per service in PRIVACY_POLICY §6 (e.g. geocoding gets addresses, routing gets coordinates; neither gets names). Coordinator-initiated Google Sheets import/export may include personal data.
- **FR-SEC-8** Exports containing personal data are limited to authorized roles and audited with row counts (PRIVACY_POLICY P7).
- **FR-SEC-9** Delivery photos and driver-device data follow PRIVACY_POLICY S12–S13.
- **FR-SEC-7** Backups: daily encrypted, tested restore monthly.

### 5.10 Import/export (C15)

- **FR-IO-1** Import JCOA's actual spreadsheets and records (all fields JCOA uses, including names, contact details and delivery instructions): recipients, routes (with stop order), drivers and centers from CSV/XLSX and from Google Sheets (OAuth, read-only scope), with a column-mapping step, validation report, dry-run preview, and idempotent re-import (matching on external IDs or normalized address).
- **FR-IO-2** Export routes, run sheets (printable PDF), recipient and driver lists, deliveries, mileage and reimbursement to CSV/XLSX and optionally push to a designated Google Sheet. Exports may include personal data for authorized roles (FR-SEC-8).
- **FR-IO-3** The initial migration from JCOA's current sheets MUST reproduce the existing 51 routes **as they are** (same stops, same order, same drivers) before any optimization, so the first day on the new system looks familiar.

## 6. Non-functional requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-1 Performance | Single-route sequencing (≤ 40 stops) | < 2 s |
| NFR-2 | Full re-optimization proposal (≈ 1,100 recipients, 51 routes, all centers) | ≤ 5 min with default time limit; best-so-far shown |
| NFR-3 | Cheapest-insertion suggestion for one recipient | < 1 s (cached matrix) |
| NFR-4 | Dashboard live-progress latency | ≤ 30 s |
| NFR-5 Availability | Service hours (Mon–Fri 08:00–15:00 local) | 99.5%; driver app keeps working offline |
| NFR-6 Cost | Monthly hosting for production | Target < US$75/month (see ARCHITECTURE.md §8) |
| NFR-7 Accessibility | Coordinator UI and driver app | WCAG 2.1 AA |
| NFR-8 Maintainability | Test coverage of domain + optimization modules | ≥ 85% lines; invariants property-tested |
| NFR-9 Portability | No lock-in for core data | All data exportable; open-source stack; self-hostable routing |
| NFR-10 Privacy | Data by environment | Production processes real data with the safeguards in PRIVACY_POLICY §5. Development, test, CI and demos use synthetic (or JCOA-approved de-identified) data by default; no real personal data in Git, fixtures, logs or issue trackers, or sent to external AI services without authorization (PRIVACY_POLICY §4, §7) |
| NFR-11 Auditability | Optimization runs | Reproducible from stored input snapshot + config + seed |

## 7. Configurable parameters (unconfirmed operational details)

These are **not known yet** and MUST be settings, never constants in code. Defaults are placeholders for synthetic testing only.

| Parameter | Scope | Placeholder default | Why it matters |
|---|---|---|---|
| Unique delivery stops per day | data | derived (≈ 900–1,100) | 1,100 meals may be fewer locations |
| Meals per recipient per day | recipient | 1 (some 2+) | Capacity |
| Vehicle capacity (meals) | driver/vehicle | 40 | CVRP constraint |
| Insulated-bag / cooler capacity | driver | = vehicle capacity | Hot/cold constraint |
| Max route duration | global, per route | 150 min | Food safety and driver time |
| Max time from pickup to delivery (food safety) | global | 120 min | Hot-hold limit |
| Center pickup window | center | 10:30–11:00 | Route start time |
| Recipient delivery window | recipient | none (center default 11:00–13:30) | VRPTW |
| Service time per stop | global, per recipient | 3 min (+1 per extra meal) | Duration |
| Return to center required | global, per route | no (open route) | Distance and mileage |
| Reimbursable legs | policy | center → stops → last stop | Mileage |
| Reimbursement rate | policy, dated | $0.70/mi (illustrative only) | Money |
| Mileage variance threshold | global | 15% or 5 mi | Review queue |
| Max routes per driver per day | global | 1 | Assignment |
| Disruption budget per optimization | run | 5% of recipients | Continuity |
| Continuity penalty weight | run | see MATH_SPEC | Continuity |
| Service area / map extract | deployment | bounding box of JCOA county | OSRM |
| Photo capture | program | off | Privacy, storage |
| Photo retention | program | 90 days | Privacy |
| Driver phone data retention | program | 7 days | Privacy |

## 8. Assumptions and open questions

Each item needs JCOA confirmation. Until confirmed, the design keeps it configurable.

| # | Question | Working assumption | Impact if wrong |
|---|---|---|---|
| Q1 | Which Jefferson County / state? | Service area is a single county-sized region; map extract chosen at deployment | OSRM extract, time zone, address formats |
| Q2 | How many **unique stops** for 1,100 meals? | Fewer stops than meals (shared addresses, multi-meal) | Sizing, capacity units |
| Q3 | Do all routes run every weekday, or do some recipients get meals only on some days / get frozen meals for weekends? | Per-recipient delivery days; frozen extras count toward capacity on their day | Daily stop lists, capacity |
| Q4 | Is each route tied to one senior center permanently? Can a driver pick up at a different center? | Route has one home center; optimizer may move recipients between centers only if enabled | MDVRP scope |
| Q5 | Vehicle capacity: limited by car space, coolers, or meal counts at the center? | Capacity in meals per driver, configurable | CVRP |
| Q6 | Hard delivery windows? Food-safety max time? | Soft recipient preferences; hard route duration and hot-hold limit | VRPTW hard vs soft |
| Q7 | Do drivers return to the center (coolers, unused meals)? | Configurable per route; default open | Distance, mileage |
| Q8 | Reimbursement: rate, which legs, planned vs actual, staff vs volunteer, IRS-rate tracking? | Policy object with all options | Money |
| Q9 | Are drivers employees, volunteers or contractors? | Mixed; category on driver | Reimbursement, availability |
| Q10 | What data protection rules apply (state aging-services confidentiality, Older Americans Act program rules, HIPAA if JCOA is a covered entity or business associate)? | No framework assumed; apply the baseline safeguards in PRIVACY_POLICY §5 until JCOA confirms. Further privacy questions: PRIVACY_POLICY §11 (P1–P12) | Hosting, provider contracts, logging, retention |
| Q11 | Does JCOA use Google Workspace or Microsoft 365? | Google (they use Sheets) | SSO, Sheets integration |
| Q12 | Which phones do drivers have; is mobile data reimbursed? | Mixed Android/iPhone, intermittent data | Offline design |
| Q13 | Who may approve route changes and reimbursements? | Coordinators approve routes; finance approves reimbursement | Roles |
| Q14 | How is a "relationship" valued? Do some recipients need the same driver (dementia, language)? | Per-recipient continuity weight + lock flag | Objective |
| Q15 | Commercial routing service approved/budgeted? | No; self-hosted OSRM on OpenStreetMap | Cost, data quality |
| Q16 | Ownership and license of TABLE-Delivery code (and its ported solver) | Reuse ideas; copy code only after written permission and license | Legal |
| Q17 | Weather/closure days, holiday schedules | Program calendar with closure dates | Scheduling |

## 9. Reuse from the TABLE-Delivery reference project

Reviewed: `github.com/Hobbs2k8/TABLE-Delivery` (latest commit 2026-12-10). It is a browser-only Vite/JavaScript app for a weekly food-box program: routes built from an uploaded workbook, printable sheets, a driver PWA with offline check-in, and a Google Apps Script backend.

**Licensing.** The repository has **no license file**, so by default no rights to copy are granted beyond the owner's. The routing solver (`src/lib/routing.js`) says it was *"Ported from monocoder77/table-route-packets"*, a third party's repository. **Before any code is copied:** (a) the TABLE-Delivery owner must confirm in writing that JCOA may reuse it and add a license; (b) the license of `monocoder77/table-route-packets` must be checked, or that file must not be copied. Until then we reuse **ideas and test scenarios only**, and write new code.

| TABLE-Delivery part | What it does | JCOA reuse |
|---|---|---|
| `lib/stableRoutes.js` | Keeps last week's routes; drops departed households; inserts new ones where they add the least time; flags over-limit routes rather than reshuffling | **Adapt the concept**: this is exactly JCOA's "stability first" policy (FR-ENR-*). Re-implement in Python on a database, not weekly memory |
| `lib/routing.js` | SISR ruin-and-recreate + simulated annealing CVRP with duration limits, seeded PRNG, iteration (not clock) budget | **Benchmark only**. JCOA uses OR-Tools; the SISR approach is a fallback option (ARCHITECTURE.md §4.3). Determinism-by-seed idea adopted |
| `routing.js: bestInsertion`, `improveOrder` | Cheapest insertion, 2-opt-style polishing | **Concept** for FR-ENR-1; formulas in MATH_SPEC.md §6 |
| `lib/drivers.js` | Usual routes, "this week only" vs "make usual", prefill by stop overlap (≥ 50% shared doors), double-booking detection | **Adapt**: maps directly onto permanent vs temporary assignment and substitute ranking (FR-DRV-3) |
| `driver/outbox.js`, `driver/sync.js`, `public/driver-sw.js` | IndexedDB outbox, retries, idempotent event IDs, service-worker tile cache, auto-forget after 2 weeks | **Adapt the design** for the driver PWA (FR-MOB-1/4/8) |
| `driver/photo.js` | On-device JPEG compression, EXIF stripped | **Adapt** (FR-MOB-5) |
| `lib/mapsLinks.js` | Splits long routes into Google Maps links within waypoint limits | **Adapt** (FR-MOB-3) |
| `lib/live.js`, `ui/liveView.js` | Live progress map, "no tap for 30 min" flag | **Concept** for FR-DASH-1/5 |
| `lib/address.js`, `addressBook.js`, `unitRules.js` | Address normalization, unit parsing, door keys | **Concept** for FR-DATA-6/7; JCOA uses PostGIS + a geocoder |
| `lib/columns.js`, `tableWorkbook.js`, `scripts/reconcile.mjs` | Column detection and reconciliation of a spreadsheet | **Concept** for import mapping and validation (FR-IO-1) |
| `apps-script/Code.gs` | Google Sheet as backend, keyed web app | **Not reused**: JCOA needs a real database, RBAC and audit. Noted as Alternative A in ARCHITECTURE.md |
| Test suite (Vitest, fake Google helpers, synthetic sample generators) | | **Concept**: synthetic-data generators and fake external services are adopted as policy |
| Privacy table in README | Lists every outbound data flow | **Adopted** as the data-flow register (ARCHITECTURE.md §9) |

Key differences that justify a separate application: TABLE is weekly, single-depot, browser-only, has no accounts or server, and stores state in localStorage; JCOA is daily, multi-depot, multi-user, needs RBAC, audit, history, mileage money flows and central persistence.

## 10. Success measures

| Measure | Baseline (to measure in Phase 0) | Target after 6 months |
|---|---|---|
| Total planned route miles per day | from imported routes | −10% or better with ≤ 5% recipients changing driver |
| Coordinator time to add a recipient | measure | < 5 minutes |
| Uncovered routes resolved before 10:00 | measure | 100% with substitute or explicit split |
| Recipients silently missed | unknown | 0 (by invariant I1) |
| Mileage claims processed per period | manual | Generated report, < 1 h review |
| Recipients changing regular driver per month (excluding new/departed) | — | ≤ 2% |
