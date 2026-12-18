# JCOA Delivery Management: Development Plan

Status: Draft 0.1 · Requirements: [PROJECT_SPEC.md](PROJECT_SPEC.md) · Data policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md) · Tests referenced as `T-…`: [TEST_CASES.md](TEST_CASES.md)

---

## 1. Principles

1. **Ship value early, change routes late.** The first production use is *keeping today's routes as they are* in a better tool (import, view, print, absences, mileage). Optimization goes live only after staff trust the data.
2. **Correctness before cleverness.** The verifier and database invariants come before any optimizer.
3. **Build for real data, develop with synthetic data** ([PRIVACY_POLICY.md](PRIVACY_POLICY.md)). Production features that handle JCOA's real data (import of the actual sheets, profiles, addresses, exports) are built from Phase 3 onward and tested with synthetic values in JCOA's real layouts. Development, CI and demos use synthetic (or JCOA-approved de-identified) data. Real data is loaded into production after the security review (M10.1), or earlier into a JCOA-authorized restricted environment with production-level safeguards (e.g. an import rehearsal).
4. **Every module ships with its tests and its acceptance criteria met.** A phase is done when all its criteria pass in CI and in a demo to a JCOA coordinator.
5. **Small vertical slices.** Each phase ends with something a coordinator can click.

Assumed team: 2–3 developers (one with optimization background), part-time product owner at JCOA, part-time designer. Durations are estimates for that team; adjust after Phase 0.

## 2. Phase overview

| Phase | Name | Weeks (est.) | Delivers | Depends on |
|---|---|---|---|---|
| 0 | Discovery and foundations | 3 | Answers to open questions, baseline metrics, repo, CI, synthetic data | — |
| 1 | Domain core, database, verifier | 3 | Schema, domain model, invariants, availability logic | 0 |
| 2 | Maps: geocoding, OSRM, matrices, geometry | 2 | Routing/geocoding adapters, OSRM infra, matrix cache | 0 |
| 3 | Data in/out and route migration | 3 | Import wizard, exports, reproduce the 51 routes, basic coordinator UI | 1, 2 |
| 4 | Optimization I: sequencing and enrollment | 3 | TSP re-sequencing, cheapest insertion/removal, proposals | 1, 2, 3 |
| 5 | Optimization II: multi-route, multi-depot, continuity | 4 | Controlled cross-route optimization with budgets/locks, infeasibility reports | 4 |
| 6 | Drivers, availability, daily operations | 3 | Availability calendar, run materialization, substitutes, splits | 1, 3, (5 for splits) |
| 7 | Driver mobile app | 4 | PWA with offline outbox, navigation, confirmations, photos, odometer | 6 |
| 8 | Dashboard and alerts | 2 | Live progress, alerts, route quality view | 6, 7 |
| 9 | Mileage and reimbursement | 3 | Planned/actual mileage, policies, reports, approvals | 6, 7 |
| 10 | Security hardening, pilot, go-live | 4 | Security review, pilot at one center, rollout | all |

Total ≈ 34 weeks sequential; with 2–3 developers phases 2∥1, 6∥5 and 9∥8 overlap → roughly **24–28 weeks**.

```mermaid
gantt
  dateFormat YYYY-MM-DD
  title Indicative schedule (start date is a placeholder)
  section Foundations
  P0 Discovery        :p0, 2027-01-04, 3w
  P1 Domain + DB      :p1, after p0, 3w
  P2 Maps             :p2, after p0, 2w
  section Core
  P3 Import/Migration :p3, after p1, 3w
  P4 Opt I            :p4, after p3, 3w
  P5 Opt II           :p5, after p4, 4w
  P6 Daily ops        :p6, after p3, 3w
  section Field
  P7 Driver app       :p7, after p6, 4w
  P8 Dashboard        :p8, after p7, 2w
  P9 Mileage          :p9, after p7, 3w
  P10 Pilot + go-live :p10, after p5, 4w
```

## 3. Phases, modules and acceptance criteria

Format per module: **Scope** → **Acceptance criteria (AC)** → **Tests**.

### Phase 0: Discovery and foundations

**M0.1 Discovery with JCOA**
- Scope: workshops answering PROJECT_SPEC §8 Q1–Q17; shadow a coordinator for a day; ride along on 2 routes; collect the real spreadsheet **layouts** (tabs, column headers, formats, quirks) plus a de-identified sample (PRIVACY_POLICY §4); privacy questions P1–P12 (PRIVACY_POLICY §11).
- AC: every Q and P has an answer or an owner and a date; configurable-parameter table (PROJECT_SPEC §7) filled with JCOA values or marked "unknown"; JCOA's data-protection obligations (Q10/P2) written and signed off by JCOA; real sheet layouts documented for the import mapping.

**M0.2 Baseline measurement**
- Scope: from JCOA's current sheets: stops per route, estimated miles per route, meals per route. Before the platform exists, the computation runs in JCOA's environment (JCOA staff run our script) or in an authorized restricted environment; the outputs are aggregate numbers, which is all this step needs.
- AC: baseline table for PROJECT_SPEC §10 metrics exists.

**M0.3 Commercial comparison**
- Scope: price and feature check of 2–3 SaaS options (ARCHITECTURE §2.1 D) against requirements.
- AC: one-page comparison; JCOA confirms build vs buy.

**M0.4 TABLE-Delivery reuse decision**
- Scope: written permission/license from the TABLE-Delivery owner; license check of `monocoder77/table-route-packets`.
- AC: decision recorded in ADR; until then no code is copied (concept reuse only).

**M0.5 Repository and CI**
- Scope: monorepo layout (ARCHITECTURE §4), Python (uv, ruff, mypy --strict on domain/optimization), TypeScript (pnpm, eslint, tsc), pre-commit, GitHub Actions (lint, type check, tests, `import-linter`, `gitleaks`, `pip-audit`), Docker Compose dev stack, ADR template, AGENTS.md.
- AC: `make check` green on clean clone in < 10 min; a failing test or a forbidden import fails CI; secret scanning and personal-information pattern checks on (T-PRIV-08).

**M0.6 Synthetic data generator**
- Scope: seeded generator (DATABASE_SCHEMA §9) with presets `tiny` (1 center, 3 routes, 30 stops), `center` (1 center, 10 routes, 250 stops), `full` (6 centers, 51 routes, ~1,000 locations, ~1,100 recipients), `churn` (8 weeks history with +90/−35 monthly).
- AC: same seed ⇒ byte-identical output (T-SYN-01); statistical shape matches configured targets within 5% (T-SYN-02); no field resembles real data sources (T-SYN-03); can emit spreadsheets in JCOA's real layouts with synthetic values once M0.1 documents them (T-SYN-04).

### Phase 1: Domain core, database, verifier

**M1.1 Schema and migrations**
- Scope: all tables of DATABASE_SCHEMA §4 relevant to Phases 1–6; enums; exclusion constraints; triggers for I3.
- AC: `alembic upgrade head` and `downgrade base` both succeed; constraint tests T-DB-01…08 pass.

**M1.2 Domain model**
- Scope: entities/value objects, pure functions: effective-date resolution, availability, delivery-day filtering, continuity definition (MATH_SPEC §5.3).
- AC: no I/O imports in `domain/` (import-linter); ≥ 95% branch coverage; property tests T-AV-* pass.

**M1.3 Independent verifier**
- Scope: `verify_plan` (MATH_SPEC §11) with structured violations.
- AC: detects every seeded violation in mutation suite T-VER-01…10; zero false positives on 1,000 generated valid plans (T-VER-11); runs on `full` preset in < 1 s.

**M1.4 Audit and RBAC skeleton**
- Scope: audit writer in the same transaction; role model; policy decorator for services.
- AC: every write service has an audit test (generated check T-AUD-01); unauthorized role gets 403 on every endpoint (T-SEC-01 matrix).

### Phase 2: Maps

**M2.1 OSRM infrastructure**
- Scope: scripts to download a regional OSM extract, clip to service area + margin, build MLD car profile, version the dataset; container in Compose.
- AC: build reproducible from a script; `table` for 1,000×1,000 in < 10 s on target VM; dataset version exposed via health endpoint.

**M2.2 RoutingProvider**
- Scope: interface + OSRM adapter (blocked matrices, retries, timeouts) + Haversine fake + recorded-fixture adapter for tests.
- AC: contract tests pass against all adapters (T-RT-01…05); provider swappable by config; no PII in requests (T-PRIV-01).

**M2.3 Geocoding**
- Scope: Geocoder interface; US Census adapter (free, if US address), self-hosted/hosted Nominatim adapter; quality scoring; manual pin.
- AC: low-quality matches land on "needs location" list, never routed (T-GEO-02); requests contain only address fields (T-PRIV-02).

**M2.4 Matrix cache and geometry**
- Scope: fingerprinting, int32 storage, invalidation on dataset change; route geometry and leg metrics.
- AC: cache hit for identical location set (T-RT-06); invalidated on dataset version change (T-RT-07); geometry length within 1% of leg sum (T-RT-08).

### Phase 3: Data in/out and route migration

**M3.1 Import wizard**
- Scope: CSV/XLSX upload and Google Sheets (read-only OAuth) → column mapping (auto-suggest) → validation → dry-run diff → commit; idempotent re-import. Supports JCOA's actual sheet layouts (from M0.1) and every field JCOA uses, including names, contact details and delivery instructions, written to the encrypted PII tables.
- AC: T-IO-01…09 pass (bad rows reported with row numbers, duplicates detected, re-import creates no duplicates, dry run writes nothing); a sheet in JCOA's real layout (synthetic values) imports completely, personal fields are encrypted at rest and visible to authorized roles only (T-IO-12, T-SEC-07).

**M3.2 Route migration**
- Scope: import existing routes with their order and drivers as route version 1; geocode; compute geometry.
- AC: on synthetic "legacy sheet" fixtures, 100% of stops land on the same route in the same order with the same driver (T-IO-10); any stop that cannot be located is listed, and the route is marked incomplete rather than silently shortened.

**M3.3 Exports**
- Scope: route lists, printable run sheets (PDF), recipient and driver lists, deliveries, CSV/XLSX; optional push to a designated Google Sheet. Exports may include personal data for authorized roles.
- AC: export → import round trip is lossless, including personal fields for authorized roles (T-IO-11); exports with personal data allowed only for authorized roles and audited (T-IO-13, T-AUD-02); printable sheet contains the same recipient fields as the driver app, no more (T-PRIV-03).

**M3.4 Coordinator UI v1**
- Scope: login, recipients list/detail (full profile including contact details and instructions for authorized roles), centers, drivers (full profiles), route list, route map view (read-only), manual reorder/move with live metrics.
- AC: coordinator usability test: add/edit recipient, move a stop, print a route in < 5 min each without help; WCAG AA automated checks pass (axe).

### Phase 4: Optimization I: sequencing and enrollment

**M4.1 OptimizationProblem / Solution / Proposal model**
- Scope: dataclasses, JSON snapshot, fingerprint/staleness, proposal diff generation, partial approval with dependency rules.
- AC: snapshot round trip exact (T-OPT-01); stale proposals cannot be approved (T-OPT-02); partial approval re-verified (T-OPT-03).

**M4.2 Single-route sequencing (TSP)**
- Scope: OR-Tools TSP with open/closed end, windows, locked positions; 2-opt/Or-opt in pure Python for interactive use.
- AC: equals Held–Karp optimum on 200 random instances with n ≤ 10 (T-TSP-01); never worse than input order (T-TSP-02); respects locks (T-TSP-03); deterministic (T-DET-01); < 2 s for n = 40 (T-PERF-01).

**M4.3 Insertion and removal**
- Scope: cheapest feasible insertion with time-slack checks, top-3 options; regret-2 batch insertion; removal with delta and optional re-sequence.
- AC: T-INS-01…08 (hand-computed examples, feasibility edge cases, matches brute force on small routes); T-REM-01…03; < 1 s per insertion on `full` (T-PERF-02).

**M4.4 Job queue and worker**
- Scope: Postgres queue, leases, retries, cancellation, progress.
- AC: a killed worker's job is retried by another (T-JOB-01); two workers never run the same job (T-JOB-02).

**M4.5 Proposal review UI**
- Scope: map diff (before/after), table of changes, metrics, approve all/part.
- AC: coordinator can approve a partial proposal and the resulting routes pass the verifier; audit shows who approved what.

### Phase 5: Optimization II: multi-route, multi-depot, continuity

**M5.1 VRP model builder**
- Scope: CVRP/VRPTW/MDVRP in OR-Tools per MATH_SPEC §4 including food safety, eligibility, open routes via sink.
- AC: each constraint isolated test T-VRP-01…10 passes; MDVRP never starts a route at a foreign center (T-VRP-07).

**M5.2 Continuity, locks, budget**
- Scope: per-driver-class arc costs, allowed-vehicle locks, Moves dimension + budget constraint, warm start from current routes.
- AC: T-CONT-01…07 (exchange-rate behaviour, budget never exceeded, locks never moved, new recipients not counted, substitute days not counted); with Λ → ∞ the solution equals the current assignment (T-CONT-05).

**M5.3 Imbalance and overlap metrics**
- Scope: workload measures (MATH_SPEC §5.2), hull overlap index and foreign-neighbour share (§5.5); optional overlap polish.
- AC: metric unit tests on geometric fixtures with known answers (T-MET-01…05); metrics shown before/after on every proposal.

**M5.4 Infeasibility reporting**
- Scope: drop penalties, diagnosis, relaxation suggestions.
- AC: T-INF-01…07: every infeasible scenario produces a report naming the right constraint; no drop is ever silent; proposals with drops cannot be approved without explicit acknowledgment per item.

**M5.5 Quality benchmarking**
- Scope: benchmark harness on synthetic presets + public CVRP/VRPTW benchmark instances (e.g. Solomon) for sanity.
- AC: on `full`, with Λ = 5 mi and B = 5%, total distance reduced vs synthetic "messy" baseline by a reported amount, with disruptions ≤ B (T-BENCH-01); gaps vs best-known on Solomon C1/R1 sets ≤ 5% (T-BENCH-02, informational).

### Phase 6: Drivers, availability, daily operations

**M6.1 Availability management**
- Scope: weekly patterns, exceptions, calendar UI (drivers × days), conflict warnings.
- AC: T-AV-01…08 (edge cases: overlapping exceptions, partial-day, available-exception overriding pattern, DST boundary).

**M6.2 Run materialization and publishing**
- Scope: nightly job creating runs/run_stops/deliveries for D; delivery-day filtering; closures; planned times; verifier gate before publish.
- AC: T-RUN-01…06 (recipient paused → no delivery; closure day → no runs; verifier failure blocks publish; re-materialization is idempotent).

**M6.3 Substitute suggestion and temporary assignment**
- Scope: familiarity from history, ranking, Hungarian assignment, temporary assignment creation/expiry.
- AC: T-SUB-01…07 (hand-checked 3×3 example, unavailable never suggested, double-booking rejected by DB trigger, permanent tables unchanged, expiry automatic).

**M6.4 Route split fallback**
- Scope: daily-mode insertion of an uncovered run's stops into neighbouring runs.
- AC: T-SPLIT-01…04 (all orphaned stops placed or reported; other recipients unmoved; permanent assignment unchanged next day).

### Phase 7: Driver mobile app (PWA)

**M7.1 Enrollment and auth**: device enrollment link + PIN; revoke.
- AC: revoked device gets 401 and wipes local data (T-MOB-01); a driver cannot see another driver's run (T-SEC-05).

**M7.2 Today's run, navigation, offline**: run list, stop cards, Google/Apple Maps hand-off, in-app map, service worker caching.
- AC: full route usable in airplane mode after first load (T-MOB-02, Playwright offline); links respect waypoint limits (T-MOB-03); each stop shows the recipient's name or label, address, unit and delivery/access instructions, and a phone only when JCOA enables it (T-MOB-09).

**M7.3 Delivery actions and outbox**: Delivered / Not home / Refused / Problem, undo within 2 min, UUIDv7 events, retry with backoff.
- AC: 100 taps offline then reconnect → server has exactly 100 events (T-MOB-04); duplicate submits create no duplicates (T-MOB-05); welfare alert within 30 s of sync (T-MOB-06).

**M7.4 Photos**: optional capture, on-device compression, EXIF strip, upload via outbox.
- AC: uploaded photo has no EXIF GPS (T-MOB-07); size ≤ 300 KB; disabled program setting hides the button.

**M7.5 Odometer entry and local retention**.
- AC: start/end odometer validated (end ≥ start); local data older than retention deleted on open (T-MOB-08).

**M7.6 Field usability test**: 3 drivers (synthetic route in a parking lot / test neighbourhood).
- AC: each completes a 10-stop synthetic route without help; SUS score ≥ 75.

### Phase 8: Dashboard and alerts

**M8.1 Today view** (progress table + map, ≤ 30 s latency via SSE/polling).
- AC: T-DASH-01…03.

**M8.2 Alerts**: no-activity, welfare, uncovered, variance, needs-location.
- AC: each alert rule tested with a clock-controlled scenario (T-ALERT-01…05).

**M8.3 Route quality view** (FR-ENR-4).
- AC: drift flag raised when distance exceeds re-sequenced distance by configured %, verified on fixture (T-QUAL-01).

### Phase 9: Mileage and reimbursement

**M9.1 Planned and actual mileage**: per-policy legs; variance flags; review workflow.
- AC: T-MIL-01…05.

**M9.2 Policies and periods**: versioned rates, caps, rounding, approval locking, adjustments.
- AC: T-MIL-06…10 (rate change mid-period, caps, rounding, locked period immutability, corrections as new lines).

**M9.3 Reports**: per driver/period CSV/XLSX/PDF with policy version.
- AC: report totals equal sum of lines to the cent (T-MIL-11); finance sign-off on a sample report.

### Phase 10: Security hardening, pilot, go-live

**M10.1 Security review**: threat model (STRIDE), dependency audit, pen-test (internal or volunteer professional), backup restore drill, review against PRIVACY_POLICY §5 safeguards and JCOA's confirmed obligations (Q10/P2), integration approvals (PRIVACY_POLICY §6), incident procedure (§8).
- AC: no open high/critical findings; restore drill succeeds within 2 h RTO / 24 h RPO; data-flow register matches code (T-PRIV-04 static check); every external integration approved by JCOA; key rotation and retention/anonymization jobs verified (T-SEC-08, T-RET-01).

**M10.2 Real data migration**: optional import rehearsal with JCOA's real sheets in a JCOA-authorized restricted environment (ARCHITECTURE §8), then the production import, run by authorized JCOA staff or by developers with JCOA's authorization; reconciliation report.
- AC: counts, personal fields and route compositions match the source sheets 100% (reconcile report signed by coordinator, T-ACC-01, T-ACC-02); authorized exports work on real data (T-ACC-04); the rehearsal environment, if used, is deleted at its agreed end date.

**M10.3 Pilot**: one senior center for 4 weeks, routes **unchanged** (no optimization), parallel with the old process for week 1.
- AC: day 1 routes identical to JCOA's sheets (T-ACC-03); zero missed recipients attributable to the system; coordinators' daily setup time measured; driver feedback collected.

**M10.4 Controlled optimization pilot**: for the pilot center, one proposal with budget ≤ 5%, reviewed with drivers before approval.
- AC: miles reduced as predicted ±10% (planned vs actual); no complaints about unexpected driver changes.

**M10.5 Rollout**: remaining centers in waves of 1–2 per week; runbook, training, support channel.
- AC: all centers live; old process retired with JCOA sign-off.

## 4. Definition of done (every module)

- Acceptance criteria met; tests listed in TEST_CASES.md implemented and green in CI.
- Types checked; lint clean; coverage targets met (NFR-8).
- Follows [PRIVACY_POLICY.md](PRIVACY_POLICY.md): no personal data in logs (log-scrubbing test) or in committed files; new outbound calls approved and listed in the data-flow register; features handling real data have role checks and audit.
- Docs updated (API schema, user help for new screens, ADR if a decision was made).
- Demo to JCOA product owner using synthetic data.

## 5. Risk-driven ordering notes

- The verifier (M1.3) precedes all optimizers so that every optimizer is tested against it from day one.
- Route migration (M3.2) precedes optimization so the first production win is not dependent on optimization quality.
- OSRM (Phase 2) is early because OSM data quality in JCOA's area is an unknown that could change the provider decision.
- The driver app (Phase 7) is the highest field risk; the paper run sheet export (M3.3) is the fallback from day one.

## 6. Out-of-plan follow-ups (post v1)

Opt-in GPS breadcrumbs for actual mileage; recipient/family notifications; two-way Sheets sync; native driver app; time-dependent travel times; volunteer self-scheduling of availability.
