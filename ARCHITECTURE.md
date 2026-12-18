# JCOA Delivery Management: Architecture

Status: Draft 0.1 · Requirements: [PROJECT_SPEC.md](PROJECT_SPEC.md) · Data policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md) · Math: [MATH_SPEC.md](MATH_SPEC.md) · Data: [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)

---

## 1. Architectural drivers

Ranked. When two conflict, the higher one wins.

1. **Correctness of operations.** Nobody is missed, nobody gets two deliveries, no unavailable driver is assigned (invariants I1–I4). This must be enforced *outside* the solver, so a solver bug cannot reach a driver.
2. **Stability.** Routes are long-lived assets; change is a deliberate, reviewed act.
3. **Privacy and security** of recipients' and drivers' personal data, **while fully supporting production use of that real data** (import, profiles, geocoding, routing, navigation, records, exports). Canonical rules: [PRIVACY_POLICY.md](PRIVACY_POLICY.md).
4. **Low operating cost and low operational burden** for a non-profit with little IT staff.
5. **Testability and maintainability**: pure, deterministic domain and optimization code; thin adapters.
6. **Performance**: modest scale (≈ 1,100 recipients, 51 routes, ~60 drivers, ~10 users at once). We do not design for internet scale.

## 2. Options considered

### 2.1 Overall shape

| | **A. Spreadsheet-centric** (Google Sheets + Apps Script, like TABLE) | **B. Modular monolith** + optimization worker *(recommended)* | **C. Microservices** | **D. Buy a SaaS** (Routific, OptimoRoute, Onfleet, Circuit for Teams) |
|---|---|---|---|---|
| Description | Sheets as database, Apps Script as API, static web app | One backend codebase with strict internal modules, one Postgres, one separate worker process for optimization, two web front-ends | Separate services for routing, drivers, mileage, auth… | Configure a commercial delivery-routing product |
| Cost | ~$0 | ~$25–75 / month | $150+ / month, more ops | Typically $30–60 per driver or vehicle per month → for ~60 drivers well above the others |
| Correctness / invariants | Weak: no transactions, concurrent edits clash | Strong: DB constraints + transactions + verifier | Strong but distributed transactions are hard | Depends on product; continuity-aware optimization rarely available |
| Relationship continuity, locked assignments, permanent vs temporary | Hand-built in script, fragile | Native in our model | Native | Usually limited to "preferred driver" flags |
| Audit / RBAC | Sheet revision history only; sharing = all-or-nothing | Full | Full | Varies |
| Mileage reimbursement rules | Formula sheets | Native | Native | Usually mileage reports, not JCOA's policy |
| Ops burden | Very low | Low (one VM or PaaS, Docker Compose) | High | Very low |
| Lock-in | Google | None | None | High; data export varies |
| Verdict | Good for a pilot of the *import/export* only | **Chosen** | Over-engineered at this scale | Viable fallback if JCOA prefers no custom software; we should price it in Phase 0 for comparison |

**Decision: B.** A modular monolith gets microservice-style separation (module boundaries enforced by import rules and tests) without distributed-system cost. The optimizer runs as a separate worker process because it is CPU-heavy and long-running, and must never slow the API.

### 2.2 Backend language

| Option | For | Against |
|---|---|---|
| **Python 3.12 + FastAPI** *(chosen)* | OR-Tools' best-documented API; NumPy/SciPy for matrices; pandas/openpyxl for spreadsheets; easy for undergrads to read and validate math | Slower raw loops (irrelevant: heavy work is inside OR-Tools' C++) |
| TypeScript (Node) | One language front and back; TABLE code is JS | OR-Tools has no official Node binding; would need a Python sidecar anyway |
| Java/Kotlin, C# | OR-Tools bindings exist, strong typing | Heavier for a small team; fewer people in a university pipeline |

### 2.3 Road-network data

| Option | Cost | Notes |
|---|---|---|
| **OSRM self-hosted** on an OpenStreetMap extract *(chosen)* | VM RAM only | Fast `table` (matrix) and `route` (geometry) APIs. Car profile. Clip the extract to the service area (with ~20 km margin) so it needs < 1–2 GB RAM. Rebuild monthly. No per-request fees, addresses never leave our server |
| Valhalla self-hosted | VM | Better turn costs and time-dependent options; more complex config. Good alternative |
| GraphHopper (self-hosted open-source) | VM | Similar to OSRM; Java |
| Google Routes API / Distance Matrix | Per element billing; a full 1,100² matrix is ~1.2M elements per run | Best traffic data; cost and data-sharing review needed |
| Mapbox / HERE / TomTom | Per request | Similar trade-offs |

The routing service sits behind a `RoutingProvider` interface (`matrix(points) → (distance, duration)`, `route(points) → geometry`) so a commercial provider can replace OSRM by configuration. A `HaversineProvider` (straight line × detour factor) exists **only** for tests and as a labeled emergency fallback.

### 2.4 Optimization engine

| Option | Strengths | Weaknesses |
|---|---|---|
| **Google OR-Tools routing library** *(primary)* | Capacities, time windows, multiple depots (per-vehicle start/end), open routes, allowed-vehicle sets (locks), per-vehicle arc costs (continuity penalties), disjunctions (explicit dropping → infeasibility reports), guided local search, deterministic with fixed parameters | Learning curve; soft "assignment preference" must be encoded via per-vehicle costs (MATH_SPEC §5.3) |
| VROOM | Very fast, uses OSRM directly, JSON API | Fewer modeling hooks for continuity penalties and budgets |
| PyVRP (HGS) | State-of-the-art CVRP/VRPTW quality | Multi-depot and custom penalties less mature; fewer hooks |
| Custom LNS (like TABLE's SISR) | Full control | We'd own all correctness and tuning |
| MILP (HiGHS / CBC) | Proven optimality | Only for tiny instances; used **in tests** to validate heuristics on ≤ 10 stops |

**Decision:** OR-Tools behind a `Solver` interface. Our own small, readable **cheapest-insertion** and **2-opt/Or-opt** code is used for instant interactive feedback (insert one recipient, drag a stop) and as a cross-check. A Held–Karp exact TSP and a small MILP are test oracles.

### 2.5 Front-ends

| Option | Notes |
|---|---|
| **React + TypeScript + Vite**, MapLibre GL for maps *(chosen)* | Large talent pool, MapLibre is free and open, vector or raster tiles |
| Server-rendered (HTMX + Jinja) | Simpler, but the route editor (drag on map) and offline driver app need rich client code |
| Native mobile driver app (React Native / Flutter) | Better background GPS and camera; app-store overhead. Deferred: PWA first, as TABLE proved workable |

Two front-end entry points in one repo: `coordinator` (desktop-first SPA) and `driver` (mobile PWA with service worker + IndexedDB outbox).

### 2.6 Jobs

Optimization, geocoding batches, imports and report generation run as **jobs in a PostgreSQL-backed queue** (`SELECT … FOR UPDATE SKIP LOCKED`). No Redis or broker to run and pay for. Alternative if load grows: Celery/RQ + Redis.

## 3. System context

```mermaid
flowchart LR
  coord[Coordinator browser] -- HTTPS --> api
  driver[Driver phone PWA] -- HTTPS, offline queue --> api
  subgraph JCOA hosting
    api[API server<br/>FastAPI modular monolith]
    worker[Optimization & jobs worker<br/>OR-Tools]
    db[(PostgreSQL 16<br/>+ PostGIS)]
    osrm[OSRM<br/>OSM extract]
    files[(Object storage<br/>photos, exports)]
    api <--> db
    worker <--> db
    api --> osrm
    worker --> osrm
    api --> files
  end
  api -- addresses only --> geocoder[Geocoder<br/>e.g. US Census / Nominatim self-host / commercial]
  api -- OAuth, read/write sheets --> gsheets[Google Sheets API]
  api -- SSO --> idp[Google Workspace / Microsoft Entra]
  coord -. map tiles .-> tiles[Tile provider]
  driver -. hand-off: address or lat/lng .-> nav[Google / Apple Maps]
```

## 4. Module structure (backend)

```
backend/
  jcoa/
    domain/            # pure: entities, value objects, invariants, policies. No I/O.
      model.py           Recipient, Location, Center, Driver, Route, RouteVersion, RouteRun, Assignment...
      invariants.py      verify_plan(plan, context) -> list[Violation]  (I1–I4 and more)
      availability.py    is_available(driver, date, window)
      mileage.py         planned_miles(run, policy), reimbursement(lines, policy)
      continuity.py      disruption(baseline, plan)
    optimization/      # pure: no DB, no HTTP. Input = OptimizationProblem dataclass.
      problem.py         OptimizationProblem, Solution, Proposal, InfeasibilityReport
      matrix.py          DistanceMatrix (cached, symmetric-check, units)
      insertion.py       cheapest_feasible_insertion, removal_delta
      local_search.py    two_opt, or_opt, relocate (for interactive use and tests)
      ortools_solver.py  solve_tsp, solve_vrp (CVRP/VRPTW/MDVRP + continuity)
      substitutes.py     rank_substitutes, assign_substitutes (min-cost assignment)
      overlap.py         route hull overlap metrics
      exact.py           held_karp, small MILP (tests and validation only)
    routing/           # adapters: RoutingProvider (OSRM, Google, Haversine-fake)
    geocoding/         # adapters: Geocoder (Census, Nominatim, fake)
    persistence/       # SQLAlchemy models, repositories, Alembic migrations
    services/          # application use cases; transactions; call domain + optimization
      recipients.py, routes.py, enrollment.py, scheduling.py, substitutes.py,
      optimization_jobs.py, mileage.py, reimbursement.py, imports.py, exports.py
    api/               # FastAPI routers, schemas (Pydantic), auth dependencies
    jobs/              # queue, worker loop, job handlers
    security/          # authn, RBAC policies, field encryption, audit writer
    synthetic/         # synthetic data generator (seeded) — dev/test only
  tests/ (unit, property, integration, e2e)
frontend/
  coordinator/  driver/  shared/
infra/
  docker-compose.yml, osrm/ (extract + build scripts), backups/, Caddyfile
```

**Dependency rule** (checked by `import-linter` in CI):
`api → services → (domain, optimization, persistence, routing, geocoding, security)`; `optimization → domain` only; `domain →` nothing. `optimization` never imports `persistence` or `api`. This keeps the math testable with plain data.

## 5. Key flows

### 5.1 Optimization proposal lifecycle

```mermaid
sequenceDiagram
  participant C as Coordinator
  participant API
  participant DB
  participant W as Worker
  participant O as OSRM
  C->>API: POST /optimizations {scope, budget, weights, seed, time_limit}
  API->>DB: snapshot inputs (route versions, recipients, drivers, config) → job row
  W->>DB: claim job (SKIP LOCKED)
  W->>O: matrix for scope (cache by location set hash)
  W->>W: build OptimizationProblem → OR-Tools → Solution
  W->>W: verify_plan (I1–I4, capacities, windows) — independent of solver
  W->>DB: store Proposal + diff + metrics + InfeasibilityReport
  C->>API: review diff on map, deselect some changes
  API->>API: re-verify the edited subset (partial approval must still satisfy invariants)
  API->>DB: one transaction: new RouteVersions (effective date), recipient assignments, audit
```

A proposal is **stale** if any input it was built from changed after its snapshot (checked by version numbers); stale proposals cannot be approved and must be re-run.

### 5.2 Daily operations (service date D)

1. **Night before (scheduled job)**: materialize `route_runs` for D from active route versions, filter recipients by delivery days and enrollment, apply temporary stop moves, compute planned mileage, flag uncovered routes.
2. **Morning**: coordinator resolves uncovered routes (substitute suggestion → temporary assignment, or a split proposal). Verifier runs on the whole day: invariant failures block publishing.
3. **Publish**: runs become visible to assigned drivers. Center staff see meal counts per route.
4. **During delivery**: driver events flow through the offline outbox → API (idempotent by event UUID). Dashboard polls (or SSE).
5. **After**: runs closed, actual mileage entered, variances flagged, history immutable.

### 5.3 Absence handling

`driver_unavailability` inserted → affected future runs recomputed → "uncovered" alert → `rank_substitutes` (MATH_SPEC §7) → coordinator picks → `temporary_assignment` row with date range → runs updated. Permanent assignment rows are untouched.

## 6. Data and state

- **Source of truth:** PostgreSQL. Spreadsheets are import/export only, never synchronized two-way in version 1 (two-way sync creates conflicting truths; revisit after go-live).
- **Temporal modeling:** assignments and route versions use `valid_from/valid_to` date ranges with exclusion constraints preventing overlaps (DATABASE_SCHEMA §4).
- **Immutable history:** route versions, completed runs, deliveries, approved reimbursement lines are append-only; corrections are new rows.
- **Matrix cache:** distance/duration matrices keyed by (sorted location IDs hash, OSRM data version). Invalidated when the OSM extract is rebuilt.
- **Optimization snapshots:** each job stores its full input JSON (pseudonymous: location IDs, coordinates, demands, windows; no names) for reproducibility.

## 7. Security architecture

| Concern | Control |
|---|---|
| Authentication | OIDC SSO for staff (Google Workspace or Microsoft Entra), fallback local accounts with Argon2id + TOTP. Drivers: device enrollment link issued by coordinator → long-lived refresh token bound to device + 4–6 digit PIN; revocable |
| Authorization | RBAC roles + row-level rules in the service layer (driver sees runs where `driver_id = me AND service_date ∈ window`). Policy tests for every endpoint |
| Personal data | `recipient_pii` table, separate from operational tables; sensitive columns encrypted with envelope encryption (data key encrypted by a key in the host's KMS or a file-based key outside the DB). The optimizer and analytics don't need personal data and don't read it (minimization); the coordinator UI, driver app and authorized exports read and decrypt it for users whose role allows it |
| Exports | Role-restricted; exports containing personal data are audited with row counts; downloads over TLS; files generated on demand, not kept on the server beyond a short expiry |
| Transport | TLS everywhere (Caddy auto-certificates), HSTS |
| At rest | Encrypted disk; encrypted backups (restic/pgBackRest to object storage) |
| Audit | `audit_log` written in the same transaction as the change; append-only (DB role without UPDATE/DELETE) |
| Photos | Private bucket, short-lived signed URLs, EXIF stripped on device and again server-side, retention job |
| Secrets | Environment / secret manager; never in repo; `gitleaks` in CI |
| Dependencies | Renovate/Dependabot, `pip-audit`, `npm audit`; pinned versions |
| Development data | Synthetic (or JCOA-approved de-identified) data by default, per PRIVACY_POLICY §4 and §7; CI runs secret scanning and personal-information pattern checks on committed files (T-PRIV-08). Synthetic fixtures copy the *layout* of JCOA's real sheets so real imports are exercised without real values |

## 8. Deployment and cost

**Recommended production (low cost):** one VM (4 vCPU, 8 GB RAM, 80 GB SSD) running Docker Compose: Caddy, API, worker, PostgreSQL+PostGIS, OSRM. Daily encrypted off-site backups to object storage. Approx. **$40–60/month** on mainstream clouds; less on smaller providers. A second small VM or managed Postgres can be added if uptime requirements rise.

| Item | Approx. monthly |
|---|---|
| VM 4 vCPU / 8 GB | $25–50 |
| Object storage (photos, backups, < 50 GB) | $1–5 |
| Domain + TLS | ~$1 (Let's Encrypt free) |
| Geocoding | $0 (US Census geocoder or self-hosted) to low; commercial only for poor matches |
| Map tiles | $0–10 (OSM-based provider free tier, or self-hosted PMTiles on object storage) |
| **Total** | **≈ $30–70** |

Alternative: managed PaaS (Render/Fly/Railway + managed Postgres) ≈ $60–120/month with less ops; OSRM still needs a container with enough RAM.

Environments (data rules in [PRIVACY_POLICY.md §4](PRIVACY_POLICY.md)):

| Environment | Data | Notes |
|---|---|---|
| `dev` | Synthetic | Laptop, Docker Compose, small OSRM extract |
| `staging` | Synthetic or JCOA-approved de-identified | Same images and config as production |
| `restricted` *(optional)* | Real, with JCOA's written authorization | For import rehearsal, user acceptance testing or incident diagnosis. Production-level controls (SSO, RBAC, encryption, audit), named users, deleted at the agreed end date. Can be a temporary copy of the production stack in the same hosting account |
| `production` | Real | Full safeguards |

The production stack is designed for real data from the start (import of JCOA's actual sheets, encrypted PII, role-based views, authorized exports); nothing in the architecture assumes data is synthetic.

## 9. Data-flow register (what leaves our servers)

Every outbound call must be listed here and implemented only in an adapter module (`routing/`, `geocoding/`, `integrations/`). CI checks that HTTP clients are imported only in those packages. Allowed fields per service type and the approval process for new integrations: [PRIVACY_POLICY.md §6](PRIVACY_POLICY.md).

| Data | Destination | When | Personal data? |
|---|---|---|---|
| Street address, city, state, ZIP (no name; unit only if needed for a match) | Geocoder (approved provider) | New/changed address | Address only |
| Coordinates | OSRM (self-hosted, inside our network) | Matrix/route | No (stays internal) |
| Coordinates or address | Google/Apple Maps on driver's phone | Driver taps Navigate | Address only, driver-initiated |
| Spreadsheet rows | Google Sheets | Coordinator-initiated import/export | Yes; coordinator's OAuth, scoped |
| Map tile coordinates | Tile provider | Map display | No |
| Email (SSO identity) | IdP | Login | Staff identity only |
| Encrypted backups, delivery photos | Object storage provider | Nightly / on upload | Yes, encrypted; provider terms reviewed |
| Real personal or sensitive operational data | External AI services | **Not allowed** unless JCOA authorizes a specific use with safeguards (PRIVACY_POLICY §6) | — |

## 10. Observability

Structured JSON logs without PII (IDs only); request IDs; metrics (job durations, solver objective, verifier failures, sync backlog per device); uptime check; error tracking (self-hosted GlitchTip or Sentry with PII scrubbing). Alert on: verifier failure on a published day, job stuck > 15 min, OSRM down, backup failure.

## 11. Architecture decision records to write

ADR-001 modular monolith · ADR-002 Python/FastAPI · ADR-003 OSRM self-hosted · ADR-004 OR-Tools + independent verifier · ADR-005 proposals instead of direct writes · ADR-006 Postgres job queue · ADR-007 PWA driver app · ADR-008 no two-way Sheets sync in v1 · ADR-009 PII separation and field encryption · ADR-010 environments and data handling (production real data, synthetic development data, authorized restricted environment). Each in `docs/adr/` using the Nygard template.

## 12. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| OSM data errors (gated roads, wrong one-ways) | Medium | Coordinator can pin locations and set per-location "approach point"; report road issues; optional commercial provider |
| Optimizer moves too many people → staff lose trust | Medium | Proposals only, disruption budget, locks, continuity first by default |
| Drivers' phones / connectivity | High | Offline-first PWA, printable run sheets as backup |
| Real data leaks into dev, Git or AI tools | Medium | PRIVACY_POLICY §7–§8, synthetic generator, CI pattern and secret scanning, separate environments |
| Privacy controls so tight that staff work around them (e.g. exporting to personal spreadsheets) | Medium | Real data fully supported in production (PRIVACY_POLICY §3); role-based exports instead of blanket bans; usability tests with coordinators |
| Real JCOA sheets differ from assumed layout | High | Get real column layouts early (M0.1); import rehearsal in a restricted environment (M10.2) |
| Unclear reimbursement rules | High | Policy objects with versions; nothing hard-coded; finance sign-off before go-live |
| Key person dependency | Medium | Docs, ADRs, tests, plain stack |
