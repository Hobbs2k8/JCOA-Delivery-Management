# JCOA Delivery Management: Test Cases

Status: Draft 0.1 · Requirements: [PROJECT_SPEC.md](PROJECT_SPEC.md) · Math: [MATH_SPEC.md](MATH_SPEC.md) · Plan: [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md)

---

## 1. Strategy

| Level | Tool | What | Data |
|---|---|---|---|
| Unit | pytest, Vitest | Pure domain and optimization functions | Hand-built fixtures (this document) |
| Property-based | Hypothesis, fast-check | Invariants over random instances | Generated, seeded |
| Oracle | pytest + Held–Karp / HiGHS MILP / brute force | Heuristics vs exact on small instances | Random small instances |
| Integration | pytest + Testcontainers (Postgres/PostGIS), recorded OSRM fixtures | Services, DB constraints, jobs | `tiny`, `center` presets |
| Contract | pytest | RoutingProvider / Geocoder adapters behave identically | Recorded responses |
| End-to-end | Playwright | Coordinator and driver flows, offline mode | `center` preset |
| Performance | pytest-benchmark | NFR-1…3 timings | `full` preset |
| Security | pytest policy matrix, ZAP baseline, static checks | RBAC, PII flows | synthetic |
| Acceptance | Demo scripts | Phase AC with JCOA | synthetic |
| Production acceptance | Reconciliation scripts, coordinator sign-off | Real import, real routes, pilot (DEVELOPMENT_PLAN M10.2–M10.4) | Real data, **in production or an authorized restricted environment only** |

Conventions:
- **Test data follows [PRIVACY_POLICY.md §4, §7](PRIVACY_POLICY.md).** Automated tests and fixtures in `tests/fixtures/` use synthetic (or JCOA-approved de-identified) data and are never derived from real records. Tests of features that handle real data (imports of JCOA's layouts, personal fields, exports, driver instructions) use **synthetic values in realistic formats**: the features are tested in full, only the values are fake. Checks against real data happen only in production acceptance.
- Determinism: tests that run a solver use iteration/solution limits and a fixed seed, never wall-clock limits.
- Units in hand examples: unless stated, distances = travel times = abstract units, service time 0, open routes (end at sink), and $c_{ij} = d_{ij}$. "Line" instances place points on a number line with $d(x,y) = \lvert x - y \rvert$.
- Every test ID below must exist in code as a test whose name or marker includes the ID (e.g. `@pytest.mark.tid("T-INS-03")`). CI fails if an ID listed here has no test (traceability check).

## 2. Data generation and database

| ID | Scenario | Expected |
|---|---|---|
| T-SYN-01 | Generate `full` twice with seed 42 | Byte-identical output |
| T-SYN-02 | Generate `full` | Locations within 5% of target count; 51 routes; mean meals/route within 5% of target |
| T-SYN-03 | Scan generated data | Values come only from the generator's fake lists and random draws (no copied real records, real email domains or real phone ranges, e.g. phones use the reserved 555-01xx range); every row flagged synthetic. Column headers may match JCOA's real layouts |
| T-SYN-04 | Generate a workbook in JCOA's real layout (from M0.1) | Same tabs, headers and formats as the real layout; all values synthetic; imports cleanly via M3.1 |
| T-DB-01 | Insert two overlapping `recipient_route_assignment` rows for one recipient | Exclusion violation |
| T-DB-02 | Two regular drivers for one route, overlapping dates | Exclusion violation |
| T-DB-03 | Two route versions with overlapping validity | Exclusion violation |
| T-DB-04 | Same location twice in one route version | Unique violation |
| T-DB-05 | Two deliveries for one recipient on one date | Unique violation |
| T-DB-06 | Route run assigned to a driver with an `unavailable` exception that day | Trigger rejects |
| T-DB-07 | Driver assigned to two runs with overlapping planned times | Trigger rejects |
| T-DB-08 | UPDATE a reimbursement line in an approved period | Trigger rejects |

## 3. Optimization and mathematics

### 3.1 Verifier (MATH_SPEC §11)

| ID | Mutation applied to a valid plan | Expected violation |
|---|---|---|
| T-VER-01 | Remove one scheduled recipient | I1 coverage, recipient id |
| T-VER-02 | Duplicate one recipient on a second run | I2 uniqueness |
| T-VER-03 | Assign a driver with an exception that day | I3 availability |
| T-VER-04 | Same driver on two time-overlapping runs | I3 double-booking |
| T-VER-05 | Move a locked recipient | I4 lock |
| T-VER-06 | Exceed capacity by 1 meal | capacity, route, by 1 |
| T-VER-07 | Push one arrival 1 s past a hard window | time window, by 1 s |
| T-VER-08 | Exceed max duration | duration |
| T-VER-09 | Disruptions = B + 1 | budget |
| T-VER-10 | Run starting at another route's center | depot |
| T-VER-11 | 1,000 random valid plans (Hypothesis) | Zero violations (no false positives) |

### 3.2 Single-route TSP (MATH_SPEC §2)

| ID | Instance | Expected |
|---|---|---|
| T-TSP-01 | 200 random instances, n ≤ 10, asymmetric costs | OR-Tools cost = Held–Karp optimum (tolerance 0) |
| T-TSP-02 | Any route, solver run | Cost after ≤ cost before (warm start never worsens) |
| T-TSP-03 | Line: depot 0, stops {3, 1, 2}, stop 3 locked in position 1 | Stop 3 stays first; best order (3, 2, 1), cost 3 + 1 + 1 = **5** (unlocked optimum would be 1, 2, 3 with cost 3) |
| T-TSP-04 | Time recurrence: A = 0; $t_{o1}=10, t_{12}=5, t_{23}=7$; $s=3$; windows 1:[0,60], 2:[20,60], 3:[0,30]; order 1,2,3 | $T_1 = 10$, $T_2 = \max(20, 18) = 20$ (2 min wait), $T_3 = \max(0, 30) = 30$ ✔ feasible; route end 33. With $H = 32$: infeasible (duration) |
| T-TSP-05 | Line, open route: depot 0, stops {2, 1, 3} | Optimal order 1, 2, 3; cost 3 |
| T-TSP-06 | Same, closed route | Optimal cost 6 (any order going out and back monotonically) |
| T-TSP-07 | Asymmetric 3-stop: $c_{o1}=1, c_{12}=1, c_{23}=1$, all reverse arcs 10, other arcs 5 | Order 1,2,3; cost 3 |
| T-DET-01 | Same instance, same seed, 5 runs | Identical orders |
| T-PERF-01 | n = 40, realistic matrix | < 2 s |

**Worked check for T-TSP-03.** With stop 3 fixed first, remaining {1, 2} from position 3: order (3, 2, 1) costs $|0-3| + |3-2| + |2-1| = 5$; (3, 1, 2) costs $3 + 2 + 1 = 6$. Expected 5.

### 3.3 Insertion and removal (MATH_SPEC §7)

| ID | Instance | Expected |
|---|---|---|
| T-INS-01 | Line, depot 0, route (1, 2, 3); insert u = 2.5 | Gap (2,3): Δ = 0.5 + 0.5 − 1 = **0** (best) |
| T-INS-02 | Same route; insert u = −1 | Gap (depot,1): Δ = 1 + 2 − 1 = **2**; end gap: 4. Best: before stop 1 |
| T-INS-03 | Time slack, see below | Original windows: best gap (1,2), Δ = 2. Tightened: only end gap feasible, Δ = 8 |
| T-INS-04 | Route full ($\text{load} = Q$), insert $q_u = 1$ | No feasible gap on that route; next route suggested |
| T-INS-05 | New recipient with no confirmed location | Not inserted; on "needs location" list |
| T-INS-06 | Random routes n ≤ 8, 100 cases | Fast slack-based feasibility = brute-force full recomputation for every gap |
| T-INS-07 | Batch of 3 with regret-2 where greedy order strands the third | Regret inserts all three; greedy-in-order would not |
| T-INS-08 | Top-3 options | Three distinct routes, sorted by Δ, each feasible |
| T-REM-01 | Line, route (1, 2, 3), remove 2 | Δ⁻ = 1 − 1 − 1 = −1 |
| T-REM-02 | Matrix violating triangle inequality ($c_{13}=5$, $c_{12}=c_{23}=1$) | Δ⁻ = +3 computed and shown (not assumed ≤ 0) |
| T-REM-03 | Remove and re-verify | Verifier passes; later arrivals not later than before (when triangle inequality holds) |
| T-PERF-02 | Insert one into `full` | < 1 s with cached matrix |

**Worked check for T-INS-03.** Open route o → 1 → 2. $A = 0$, $H = 60$, no $B$. Times (= costs): $t_{o1} = 10$, $t_{12} = 10$, $t_{ou} = 12$, $t_{u1} = t_{1u} = 4$, $t_{u2} = t_{2u} = 8$; $s_1 = s_2 = s_u = 5$; windows 1: [0, 30], 2: [0, 40], u: [0, 60].

- Forward: $E_1 = 10$, $E_2 = \max(0, 10 + 5 + 10) = 25$.
- Backward: $Z_{\text{end}} = 60$; $Z_2 = \min(40, 60 - 5 - 0) = 40$; $Z_1 = \min(30, 40 - 5 - 10) = 25$.
- Gap (o,1): $E_u = 12$, $E'_1 = 12 + 5 + 4 = 21 \le 25$ ✔, Δ = 12 + 4 − 10 = 6.
- Gap (1,2): $E_u = 10 + 5 + 4 = 19$, $E'_2 = 19 + 5 + 8 = 32 \le 40$ ✔, Δ = 4 + 8 − 10 = **2**.
- Gap (2,end): $E_u = 25 + 5 + 8 = 38 \le 60$, end $= 43 \le 60$ ✔, Δ = 8.

Tighten stop 2's window to [0, 30]: $Z_2 = 30$, $Z_1 = \min(30, 30 - 15) = 15$. Gap (o,1): $21 > 15$ ✘. Gap (1,2): $32 > 30$ ✘. Gap (2,end) ✔ with Δ = **8**.

### 3.4 Multi-route / multi-depot (MATH_SPEC §4)

Each test isolates one constraint on a 3–6 stop instance with a known unique optimum.

| ID | Constraint | Instance sketch | Expected |
|---|---|---|---|
| T-VRP-01 | Capacity | 2 vehicles Q = 2, 4 stops q = 1 on a line both sides of depot (−2, −1, 1, 2) | Routes {−1, −2} and {1, 2}; cost 4 |
| T-VRP-02 | Capacity forces split | 1 cluster of 3 stops q = 1, Q = 2, 2 vehicles | One route has 2, the other 1 |
| T-VRP-03 | Hard time window | Stop whose window forces it first | Served first even if longer |
| T-VRP-04 | Soft window | Same with soft window, small π | Served late with lateness cost reported |
| T-VRP-05 | Duration $H_k$ | Stops spread so one route would exceed H | Two routes used |
| T-VRP-06 | Food safety F | Last stop at 130 min with F = 120 | Re-ordered or moved so all ≤ 120 |
| T-VRP-07 | Multi-depot | Centers at 0 and 10; stops at 1, 2, 8, 9 | Center 0 serves {1, 2}; center 10 serves {8, 9}; no vehicle starts at a foreign center |
| T-VRP-08 | Open vs closed | Same as 07, closed | Cost 8 (0→1→2→0 = 4, 10→9→8→10 = 4) vs open cost 4 |
| T-VRP-09 | Eligibility | Stop allowed only on vehicle 2 | Served by vehicle 2 |
| T-VRP-10 | Unavailable driver | Vehicle whose driver unavailable | Vehicle unused; all stops on others or reported |

### 3.5 Continuity, locks, budget (MATH_SPEC §5.3–5.4)

Base instance **CONT**: line; route A (driver Ann) from center 0 with stops 1, 2, u = 8; route B (driver Bob) from center 10 with stop 9; open routes. Before: A = 0→1→2→8 = 8, B = 10→9 = 1, total **9**. If u moves to B: A = 2, B = 10→9→8 = 2, total **4**. Saving = 5.

| ID | Setting | Expected |
|---|---|---|
| T-CONT-01 | Λ = 7 | u stays (cost change −5 + 7 = +2) |
| T-CONT-02 | Λ = 3 | u moves (−5 + 3 = −2); disruption count 1 |
| T-CONT-03 | Λ = 5 (tie) | u stays: a move requires strict improvement; warm start keeps baseline |
| T-CONT-04 | Λ = 3, u locked | u stays; locked items untouched |
| T-CONT-05 | Λ → ∞ (10⁹) on `center` preset | Solution = current assignment (orders may change, drivers do not) |
| T-CONT-06 | Budget B = 2 on `center` with Λ = 0 | Exactly ≤ 2 disruptions; verifier confirms |
| T-CONT-07 | u new (no baseline) | No penalty: u goes to cheapest route (B) for any Λ; disruption count 0 |
| T-CONT-08 | Routes A and B both driven by Ann, Λ = 7 | u moves (δ = 0, same driver) |
| T-CONT-09 | Encoding claim | For 500 random solutions: Σ per-vehicle arc costs = base cost + Σ λδ (MATH_SPEC §5.3 claim) |

### 3.6 Metrics (MATH_SPEC §5.2, §5.5)

| ID | Fixture | Expected |
|---|---|---|
| T-MET-01 | Hulls A = [0,1]², B = [0.5,1.5]×[0,1] | Intersection 0.5, union 1.5, OI = **1/3** |
| T-MET-02 | Disjoint hulls | OI = 0 |
| T-MET-03 | Line: A stops {0, 2.1}, B stops {1, 3} | Every stop's nearest neighbour is foreign: FNS = **1** |
| T-MET-04 | A {0, 1}, B {5, 6} | FNS = 0 |
| T-MET-05 | Durations 100, 100, 130 | mean 110, population sd √200 ≈ 14.142, CV ≈ **0.1286**; range 30; max/mean ≈ 1.182 |

### 3.7 Infeasibility (MATH_SPEC §6)

| ID | Scenario | Expected report |
|---|---|---|
| T-INF-01 | $q_u = 50$, all $Q_k = 40$ | u: `capacity`, alone-infeasible |
| T-INF-02 | $t_{ou} = 40$, $A = 0$, hard $b_u = 30$ | u: `window`, alone-infeasible, needs window ≥ 40 |
| T-INF-03 | 3 routes Q = 10, total demand 35 | `capacity` aggregate shortage of 5; suggestion "add route / raise capacity" |
| T-INF-04 | Stop with no confirmed location | `no_location` |
| T-INF-05 | All drivers of a center unavailable | `no_driver` for those runs |
| T-INF-06 | Drop penalty claim | On 100 small instances: the number of dropped stops equals the minimum found by MILP |
| T-INF-07 | Any proposal with drops | Status `needs_attention`; approve endpoint refuses until each item acknowledged |

### 3.8 Substitutes and splits (MATH_SPEC §9)

**T-SUB-01** (hand check by enumeration). Costs:

| | X | Y | Z |
|---|---|---|---|
| R1 | 4 | 1 | 3 |
| R2 | 2 | 0 | 5 |
| R3 | 3 | 2 | 2 |

The 6 assignments cost: XYZ 6, XZY 11, YXZ **5**, YZX 9, ZXY 7, ZYX 6. Expected: R1→Y, R2→X, R3→Z, total 5.

| ID | Scenario | Expected |
|---|---|---|
| T-SUB-02 | Unavailable driver | Never in suggestions (cost ∞) |
| T-SUB-03 | 2 uncovered runs, 1 available driver | One assigned, one reported uncovered with split option |
| T-SUB-04 | Familiarity: driver delivered 12 of 20 stops in 8 weeks | fam = 0.6 |
| T-SUB-05 | Create temporary assignment for 3 days | Runs for those days use substitute; `route_driver_assignment` unchanged; day 4 back to regular |
| T-SUB-06 | Substitute already on overlapping run | Rejected (service + DB trigger) |
| T-SUB-07 | Temporary assignment and continuity | Next planning optimization uses permanent driver as baseline (δ unchanged) |
| T-SPLIT-01 | Uncovered run of 10 stops, 3 neighbours with slack | All 10 placed; other stops unmoved |
| T-SPLIT-02 | Not enough slack | Placed ones + infeasibility items for the rest |
| T-SPLIT-03 | Next day | Recipients back on their permanent route |
| T-SPLIT-04 | Verifier on split day | Passes I1–I3 |

### 3.9 Benchmarks

| ID | Scenario | Expected |
|---|---|---|
| T-BENCH-01 | `full` preset with "messy" baseline (stops randomly swapped between neighbouring routes), Λ = 5 mi, B = 5% | Reports distance reduction; disruptions ≤ B; verifier passes; runtime ≤ 5 min |
| T-BENCH-02 | Solomon VRPTW C101, R101 (public) | Gap to best-known reported (informational; target ≤ 5%) |
| T-BENCH-03 | Medium instances (n = 50) | Gap to LP-relaxation lower bound reported |

## 4. Maps, geocoding, import/export

| ID | Scenario | Expected |
|---|---|---|
| T-RT-01 | Matrix 3×3 from each adapter | Square, non-negative, zero diagonal, integer meters/seconds |
| T-RT-02 | Matrix > 500 points | Blocked requests stitched correctly (compare to unblocked on recorded fixture) |
| T-RT-03 | OSRM timeout | Retries then raises typed error; no silent Haversine fallback unless configured, and then labeled |
| T-RT-04 | Unroutable point (island) | Reported as `no_route` for that location |
| T-RT-05 | Asymmetry preserved | $d_{ij} \ne d_{ji}$ fixture survives round trip |
| T-RT-06 | Same location set twice | Second call is cache hit |
| T-RT-07 | Dataset version changes | Cache miss |
| T-RT-08 | Route geometry | Length within 1% of leg sums |
| T-GEO-01 | Exact address | Quality ≥ threshold, confirmed |
| T-GEO-02 | Ambiguous address | Not confirmed; on needs-location list; never routed |
| T-IO-01 | CSV with mapped columns | Rows imported; summary counts |
| T-IO-02 | Missing required column | Validation error before any write |
| T-IO-03 | Bad row (invalid ZIP) | Reported with row number; other rows OK in dry run |
| T-IO-04 | Duplicate recipient (same address + similar name) | Flagged for review |
| T-IO-05 | Re-import same file | No new rows; "unchanged" counts |
| T-IO-06 | Dry run | Zero DB writes (row counts unchanged) |
| T-IO-07 | XLSX with merged header cells | Parsed or clear error |
| T-IO-08 | Google Sheet (fake API) | Same result as equivalent CSV |
| T-IO-09 | Formula injection (`=HYPERLINK(...)`) in a cell | Stored as text; exports escape leading `= + - @` |
| T-IO-10 | Legacy route sheet fixture | 100% same stops, order, driver |
| T-IO-11 | Export → import round trip (authorized role) | Operational and personal fields identical |
| T-IO-12 | Workbook in JCOA's real layout with synthetic values for every field (names, phones, emergency contacts, addresses, units, access and delivery instructions, drivers' contacts) | All rows and fields imported; personal fields stored encrypted (raw DB read shows ciphertext); coordinator sees the full profile; geocoding and routing run on the imported addresses |
| T-IO-13 | Export recipient list with names and phones | Coordinator and administrator: allowed, audited with row count; driver, center staff, auditor: refused unless the role is granted export rights |

## 5. Daily operations, availability, mobile, dashboard

| ID | Scenario | Expected |
|---|---|---|
| T-AV-01 | Weekly pattern Mon 9–14 | Available Mon 10–13; not Tue |
| T-AV-02 | Unavailable exception overlaps pattern | Not available |
| T-AV-03 | Available exception on Tue (no pattern) | Available |
| T-AV-04 | Partial-day exception 12–14, run 10–12:30 | Not available (overlap) |
| T-AV-05 | Exception ends day before | Available |
| T-AV-06 | Pattern valid_to before date | Not available |
| T-AV-07 | DST change day | Times evaluated in program time zone correctly |
| T-AV-08 | Property: SQL `driver_available` = Python `is_available` on 10,000 random cases | Equal |
| T-RUN-01 | Paused recipient | No delivery row that day |
| T-RUN-02 | Closure day | No runs |
| T-RUN-03 | Recipient delivery days Mon/Wed only | Delivery on Mon/Wed only |
| T-RUN-04 | Verifier fails | Publish blocked, coordinator alerted |
| T-RUN-05 | Re-run materialization | Idempotent (no duplicates) |
| T-RUN-06 | Recipient starts mid-week | First delivery on start date on the new route version |
| T-MOB-01 | Revoked device | 401; local data wiped |
| T-MOB-02 | Airplane mode after load | Run, stops, map and actions usable; events queued |
| T-MOB-03 | Route with 23 stops | Navigation links split within provider waypoint limit |
| T-MOB-04 | 100 offline taps, reconnect | Exactly 100 events server-side, in order |
| T-MOB-05 | Same event sent 3 times | One row |
| T-MOB-06 | Not home for welfare-check recipient | Dashboard alert ≤ 30 s after sync |
| T-MOB-07 | Photo upload | No EXIF GPS; ≤ 300 KB |
| T-MOB-08 | Local data older than retention | Deleted at app open |
| T-MOB-09 | Driver opens an assigned stop | Shows recipient name or display label (per setting), address, unit, access and delivery instructions, meal details; phone shown only when the program setting enables it; nothing for stops on other drivers' runs |
| T-DASH-01 | Event recorded | Progress updated ≤ 30 s |
| T-DASH-02 | Center staff user | Sees only their center's runs |
| T-DASH-03 | Map | Route lines and stop states match DB |
| T-ALERT-01 | No event 30 min after expected start | No-activity alert |
| T-ALERT-02 | Uncovered run at 08:00 | Alert |
| T-ALERT-03 | Mileage variance | Review item |
| T-ALERT-04 | New recipient without location | Needs-location alert |
| T-ALERT-05 | Alert acknowledged | Not repeated; audit entry |
| T-QUAL-01 | Route distance 20% above re-sequenced optimum, threshold 10% | Drift flag |
| T-JOB-01 | Kill worker mid-job | Lease expires; another worker completes |
| T-JOB-02 | Two workers | Never both run one job |
| T-OPT-01 | Snapshot → JSON → snapshot | Equal |
| T-OPT-02 | Change a recipient after job start | Proposal `stale`; approve refused |
| T-OPT-03 | Approve subset breaking a dependency | Refused or dependent changes auto-included, then verified |

## 6. Mileage and reimbursement (MATH_SPEC §12)

Policy defaults for these tests: basis = lesser, no home/return legs, rounding half-up to the cent, decimal arithmetic.

| ID | Scenario | Expected |
|---|---|---|
| T-MIL-01 | Route version planned distance 29,290 m | Planned miles = 29,290 / 1,609.344 = **18.20** |
| T-MIL-02 | Policy with return leg 3.0 mi | Planned = route + 3.0 |
| T-MIL-03 | PM = 18.2, AM = 21.0, rate 0.70, basis lesser; θ% = 15%, θabs = 5 | RM = 18.2; amount **12.74**; variance 2.8 ≤ max(2.73, 5) → not flagged. With θabs = 2: threshold 2.73 → **flagged** |
| T-MIL-04 | Odometer end < start | Rejected |
| T-MIL-05 | Variance approved | Basis `actual_if_approved` uses AM |
| T-MIL-06 | Rate change mid-period: 0.6550 until Jan 15, 0.7000 from Jan 16; runs Jan 10 (12.34 mi), Jan 20 (10.00 mi) | 12.34 × 0.655 = 8.0827 → **8.08**; 10 × 0.70 = **7.00**; total **15.08** |
| T-MIL-07 | Rounding: 0.75 mi × 0.70 = 0.525 | **0.53** (half-up; banker's rounding would give 0.52) |
| T-MIL-08 | Period cap 100.00, lines sum 112.40 | Cap adjustment line −12.40; total 100.00 |
| T-MIL-09 | Edit line in approved period | Refused; correction must be a new line referencing the original |
| T-MIL-10 | Daily cap 40 mi, RM 46 | 40 mi paid |
| T-MIL-11 | Report | Totals = sum of lines to the cent; policy versions listed |

## 7. Security and privacy

| ID | Scenario | Expected |
|---|---|---|
| T-SEC-01 | Role × endpoint matrix (generated) | Only allowed roles succeed; others 403 |
| T-SEC-02 | Brute-force login | Rate-limited, lockout, audit entries |
| T-SEC-03 | SQL injection / XSS payloads in all text inputs | Stored safely, escaped on output |
| T-SEC-04 | Signed photo URL after expiry | 403 |
| T-SEC-05 | Driver requests another driver's run | 404/403 |
| T-SEC-06 | Driver requests tomorrow's run beyond look-ahead | Refused |
| T-SEC-07 | Field-level visibility by role | Coordinator/admin: full recipient and driver profiles; center staff: their center's routes and meal counts, names only if granted; auditor: records without decrypted contact fields unless granted; driver: T-MOB-09 fields only |
| T-SEC-08 | Rotate the data-encryption key | All encrypted columns re-encrypted; old key retired; application still reads every record |
| T-RET-01 | Recipient ended longer ago than the configured retention | Identity fields replaced by a tombstone; delivery history kept with pseudonymous IDs; audit entry written |
| T-AUD-01 | Every write service | Writes an audit row in the same transaction (rollback → no audit row) |
| T-AUD-02 | Export | Audit row with row count, no PII in log |
| T-AUD-03 | Tamper with an audit row | Hash-chain verification job fails |
| T-PRIV-01 | Routing requests | Contain coordinates only |
| T-PRIV-02 | Geocoding requests | Contain address fields only (no name, phone, notes) |
| T-PRIV-03 | Printable run sheet | Contains the same recipient fields as the driver app (T-MOB-09), no more |
| T-PRIV-04 | Static check | HTTP client imports only in adapter packages; each adapter in data-flow register |
| T-PRIV-05 | Application logs during e2e run | No PII patterns (names from fixture list, phones) |
| T-PRIV-06 | `optimizer_ro` DB role | Cannot SELECT from PII tables |
| T-PRIV-07 | Retention job | Photos past `delete_after` removed from DB and storage |
| T-PRIV-08 | CI scan of a commit adding a fixture with a phone number outside the reserved fake range, an email on a non-test domain, or a secret | CI fails with the file and line; synthetic fixtures pass |

## 8. Acceptance demos (per phase)

Each phase closes with a scripted demo on synthetic data, recorded with checklist results. Examples:

- **Phase 3:** import the synthetic legacy sheets → 51 routes appear exactly as in the sheets → print a run sheet → move a stop and see metrics update.
- **Phase 5:** run a center-level optimization with Λ = 5 mi, B = 3 → review map diff → approve half → verifier passes → audit shows decision.
- **Phase 6:** mark a driver sick for 2 days → uncovered alert → accept top substitute → runs updated → day 3 regular driver back.
- **Phase 7:** driver completes 10 synthetic stops offline, reconnects → dashboard shows all 10.
- **Phase 9:** produce a month's reimbursement report with a mid-month rate change; finance reviewer checks 3 lines by hand.

## 9. Production acceptance (real data)

Run in production, or in a JCOA-authorized restricted environment, by authorized people (PRIVACY_POLICY §4). Results are recorded as counts and pass/fail, not copies of the data.

| ID | Scenario | Expected |
|---|---|---|
| T-ACC-01 | Import JCOA's actual sheets (M10.2) | Reconciliation: recipient, driver and route counts, personal fields and route compositions match the source 100%; coordinator signs off |
| T-ACC-02 | Geocode the real addresses | Share confirmed automatically reported; every unconfirmed address on the needs-location list, none routed silently |
| T-ACC-03 | Day 1 of pilot with the imported routes | Routes, order and drivers identical to JCOA's sheets; drivers see correct names, addresses and instructions |
| T-ACC-04 | Authorized export of a real route list | Works for coordinators; audit entry present; file matches the screen |
