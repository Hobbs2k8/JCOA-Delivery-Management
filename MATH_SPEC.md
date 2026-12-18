# JCOA Delivery Management: Mathematical Specification

Status: Draft 0.1 · Requirements: [PROJECT_SPEC.md](PROJECT_SPEC.md) §5.3–5.6 · Tests: [TEST_CASES.md](TEST_CASES.md) §3

This document defines every optimization problem the system solves, precisely enough that a student who knows discrete mathematics, linear programming and basic algorithms can check each formulation, reproduce small examples by hand, and write an independent verifier. Each section ends with a **check** paragraph: what to verify and how.

Notation: $[P]$ is the indicator of statement $P$ (1 if true, 0 if false). $\mathbb{Z}_{\ge 0}$ are nonnegative integers. "Minutes" and "miles" are the human units; inside the solver we use integer **seconds** and **meters** (§1.4).

---

## 1. Data model

### 1.1 Sets

| Symbol | Meaning |
|---|---|
| $N$ | Delivery **locations** (stops) to be served in the problem. Several recipients at one address are one location; their meal counts add up. $n = \lvert N \rvert$ |
| $D$ | Senior centers (depots) |
| $K$ | **Vehicles** in the solver sense. In *planning mode* (redesigning permanent routes) a vehicle is a **route slot** $k$ with its regular driver $g(k)$. In *daily mode* a vehicle is a **route run** on a date with its assigned driver |
| $o_k \in D$ | Start depot of vehicle $k$ (its senior center) |
| $e_k$ | End node of vehicle $k$: $e_k = o_k$ if the route must return, otherwise a private **sink** node $\sigma_k$ (§1.3) |
| $V = N \cup \{o_k, e_k : k \in K\}$ | All nodes |

### 1.2 Parameters

| Symbol | Meaning | Source |
|---|---|---|
| $d_{ij} \ge 0$ | Road distance from $i$ to $j$ | OSRM `table` |
| $t_{ij} \ge 0$ | Road travel time from $i$ to $j$ | OSRM `table` |
| $s_i \ge 0$ | Service time at stop $i$ (park, walk, hand over) | config, per recipient override |
| $q_i \in \mathbb{Z}_{\ge 0}$ | Meals delivered at $i$ that day | sum over recipients at $i$ |
| $Q_k$ | Capacity of vehicle $k$ (meals) | driver/vehicle config |
| $[a_i, b_i]$ | Time window for the **start of service** at $i$ | recipient preference or center default |
| $[A_k, B_k]$ | Earliest departure / latest return of vehicle $k$ | center pickup window, driver availability |
| $H_k$ | Maximum route duration of $k$ | config |
| $F$ | Food-safety limit: max time between pickup and delivery | config |
| $\lambda_i \ge 0$ | Continuity penalty for moving recipient(s) at $i$ away from their current regular driver | §5.3 |
| $b(i) \in K \cup \{\bot\}$ | **Baseline** vehicle of $i$ (its current permanent route); $\bot$ for new recipients | database |

$d$ and $t$ need **not** be symmetric ($d_{ij} \neq d_{ji}$ on one-way streets) and need **not** satisfy the triangle inequality exactly (road snapping, rounding). Every algorithm and proof below states whether it relies on either property.

### 1.3 Open routes and the sink trick

JCOA drivers may not drive back to the center (open question Q7). An **open** route ends at its last stop. We model it as an ordinary closed route by adding a sink $\sigma_k$ with $d_{i\sigma_k} = t_{i\sigma_k} = 0$ for every $i \in N$, $d_{o_k \sigma_k} = t_{o_k \sigma_k} = 0$ (an unused vehicle), and no arcs leaving $\sigma_k$. Any route $o_k \to i_1 \to \dots \to i_m \to \sigma_k$ then costs exactly the open path $o_k \to i_1 \to \dots \to i_m$. (In OR-Tools, the end node of each vehicle is a dummy node with zero incoming costs.)

**Check:** for a route $(o, 1, 2, \sigma)$, cost $= c_{o1} + c_{12} + 0$. ✔

### 1.4 Generalized arc cost and integer scaling

The **base cost** of traversing arc $(i,j)$ is
$$c_{ij} = \alpha \, d_{ij} + \beta \, t_{ij}, \qquad \alpha, \beta \ge 0.$$
Default: $\alpha$ = 1 per meter, $\beta$ = 0, i.e. distance (mileage is what JCOA pays for). Setting $\beta > 0$ trades distance against time.

OR-Tools requires integer costs. Store $d$ in meters and $t$ in seconds (rounded to nearest integer); scale weights so $c_{ij}$ is an integer and the largest possible total cost fits comfortably in a signed 64-bit integer: with $n \approx 1{,}200$, $d \le 10^5$ m, a total is $< 10^{9}$, far below $9.2 \times 10^{18}$, leaving room for penalties (§6).

---

## 2. Single-route sequencing: TSP with an open end (FR-OPT-2)

One route: depot $o$, stops $N = \{1,\dots,n\}$, end node $e$ ($e = o$ for closed, $\sigma$ for open).

### 2.1 Integer program (Miller–Tucker–Zemlin)

Variables: $x_{ij} \in \{0,1\}$ for $i \ne j$ ($=1$ if we drive directly from $i$ to $j$); $u_i \in [1, n]$ for $i \in N$ (position of $i$ in the order).

$$\min \sum_{i,j} c_{ij} x_{ij}$$
subject to
$$\sum_{j} x_{oj} = 1, \qquad \sum_{i} x_{ie} = 1 \tag{2.1}$$
$$\sum_{i \ne j} x_{ij} = 1 \ \ \forall j \in N \quad\text{(enter each stop once)} \tag{2.2}$$
$$\sum_{k \ne i} x_{ik} = 1 \ \ \forall i \in N \quad\text{(leave each stop once)} \tag{2.3}$$
$$u_i - u_j + n\,x_{ij} \le n - 1 \ \ \forall i \ne j \in N \tag{2.4}$$

(For a closed route, $o = e$ and (2.1) says one arc leaves and one enters the depot.)

**Why (2.4) eliminates subtours.** Suppose the $x$ values contain a cycle $C = (j_1 \to j_2 \to \dots \to j_m \to j_1)$ entirely inside $N$. For each arc on it $x = 1$, so (2.4) gives $u_{j_{r+1}} \ge u_{j_r} + 1$. Summing around the cycle gives $0 \ge m$, a contradiction. Conversely, any single path from $o$ through all stops satisfies (2.4) by setting $u_i$ = position of $i$: for $x_{ij}=1$, $u_j = u_i + 1$ so $u_i - u_j + n = n - 1$ ✔; for $x_{ij}=0$, $u_i - u_j \le n-1$ since both lie in $[1,n]$ ✔. So the feasible integer points are exactly the Hamiltonian paths. ∎

This MILP is used **only in tests** (with HiGHS) for $n \le 10$ to validate heuristics; it is too slow for large $n$.

### 2.2 Exact dynamic program (Held–Karp), the test oracle

Let $C(S, j)$ be the minimum cost of a path that starts at $o$, visits every stop in $S \subseteq N$ exactly once, and ends at $j \in S$.
$$C(\{j\}, j) = c_{oj}, \qquad C(S, j) = \min_{i \in S \setminus \{j\}} \big[ C(S \setminus \{j\}, i) + c_{ij} \big].$$
The optimum is $\min_{j \in N} [C(N, j) + c_{je}]$ (with $c_{j\sigma} = 0$ for open routes). Time $O(n^2 2^n)$, memory $O(n 2^n)$: practical up to $n \approx 15$. Correctness follows from optimal substructure: the best path ending at $j$ through $S$ consists of a best path through $S\setminus\{j\}$ ending at some $i$, plus arc $(i,j)$. Implemented in `optimization/exact.py`; used to check that OR-Tools reaches the optimum on random instances with $n \le 12$.

### 2.3 Heuristics used in production

1. **Construction:** OR-Tools `PATH_CHEAPEST_ARC` (start at depot, repeatedly append the cheapest arc to an unvisited stop) or `PARALLEL_CHEAPEST_INSERTION`.
2. **Improvement:** local search (§8) and **Guided Local Search** (GLS) metaheuristic, under a time limit (default 2 s for one route) with a fixed seed and single thread for determinism (§10).

Typical JCOA route: $n \approx 15$–$35$ stops. GLS reliably finds optimal or near-optimal tours at this size within a second.

### 2.4 Time windows and duration on a single route

Arrival/service start times along the chosen order $o, i_1, \dots, i_m$:
$$T_{i_1} = \max(a_{i_1},\, A + t_{o i_1}), \qquad T_{i_{r+1}} = \max\big(a_{i_{r+1}},\, T_{i_r} + s_{i_r} + t_{i_r i_{r+1}}\big).$$
(Arriving early means waiting until $a$.) The order is **feasible** iff $T_{i_r} \le b_{i_r}$ for all $r$, $T_{i_m} + s_{i_m} - A \le H$ (duration; plus the return leg if closed), and $T_{i_r} - A \le F$ (food safety, measured from departure $A$ at the center). These are exactly what the verifier recomputes.

**Check:** write the arrival recurrence for a 3-stop example and compare with the solver's reported times (TEST_CASES T-TSP-04).

---

## 3. Objectives and their priority (FR-OPT-7)

The coordinator cares about several things that conflict. We use a **lexicographic structure with a weighted sum inside**:

| Priority | Objective | How enforced |
|---|---|---|
| 0 | Hard constraints: capacity, duration, food-safety, center pickup window, driver availability, locks | Constraints (never traded) |
| 1 | Serve every scheduled recipient | Drop penalty $P$ so large that dropping is never "worth it" (§6). Any drop is reported as infeasibility |
| 2 | Respect disruption budget $B$ | Hard constraint (§5.4) |
| 3 | Weighted sum: distance/time + continuity + imbalance + overlap proxy + soft-window lateness | Objective (§5) |

Why not a pure weighted sum everywhere? Because "miss a senior's meal" or "send an unavailable driver" must never be traded for miles, whatever the weights. Why not pure lexicographic for level 3? Because coordinators reasonably trade, e.g., 3 miles saved against one recipient's driver change, and a weighted sum expresses that "exchange rate" directly (§5.3).

**Interpreting weights as exchange rates.** All level-3 terms are expressed in **cost units equal to meters** (with default $\alpha = 1$). A continuity weight of $\lambda = 8{,}047$ means "moving one recipient to a different driver is acceptable only if it saves at least 8,047 m = 5 miles". This makes the weights explainable to non-mathematicians.

---

## 4. Multi-route, multi-depot formulation: CVRP + VRPTW + MDVRP (FR-OPT-3)

### 4.1 Variables

- $x_{ijk} \in \{0,1\}$: vehicle $k$ drives arc $(i,j)$.
- $y_{ik} \in \{0,1\}$: stop $i$ is served by vehicle $k$.
- $z_i \in \{0,1\}$: stop $i$ is **dropped** (not served). Only ever 1 if serving it is infeasible; reported (§6).
- $w_k \in \{0,1\}$: vehicle $k$ is used.
- $T_i \ge 0$: service start time at $i$ (and $T_{o_k}, T_{e_k}$ for depot departure and route end).
- $\ell_i \ge 0$: lateness beyond a **soft** window end (0 if windows are hard).

Arc set: $x_{ijk}$ is defined only for arcs a vehicle may use: from $o_k$ to stops, between stops, from stops to $e_k$, and $o_k \to e_k$ (unused vehicle). Vehicle $k$ never touches another vehicle's depot nodes. **This is what makes the problem multi-depot**: each vehicle has its own start depot $o_k$.

### 4.2 Constraints

$$\sum_{k \in K} y_{ik} + z_i = 1 \quad \forall i \in N \qquad\text{(each stop served once or explicitly dropped)} \tag{4.1}$$
$$\sum_{j} x_{jik} = y_{ik} = \sum_{j} x_{ijk} \quad \forall i \in N, k \in K \qquad\text{(flow conservation)} \tag{4.2}$$
$$\sum_{j} x_{o_k j k} = 1, \quad \sum_{i} x_{i e_k k} = 1 \quad \forall k \qquad\text{(each vehicle leaves and ends; } o_k\!\to\!e_k \text{ = unused)} \tag{4.3}$$
$$w_k = 1 - x_{o_k e_k k} \tag{4.4}$$
$$\sum_{i \in N} q_i\, y_{ik} \le Q_k \quad \forall k \qquad\text{(capacity: CVRP)} \tag{4.5}$$
$$T_j \ge T_i + s_i + t_{ij} - M_{ij}\,(1 - x_{ijk}) \quad \forall k, \forall (i,j) \qquad\text{(time propagation)} \tag{4.6}$$
$$a_i \le T_i \le b_i + \ell_i \quad \forall i \in N \qquad\text{(windows: VRPTW; } \ell_i \equiv 0 \text{ if hard)} \tag{4.7}$$
$$A_k \le T_{o_k}, \qquad T_{e_k} \le B_k, \qquad T_{e_k} - T_{o_k} \le H_k \quad \forall k \qquad\text{(start, end, duration)} \tag{4.8}$$
$$T_i - T_{o_k} \le F + M'(1 - y_{ik}) \quad \forall i \in N, k \qquad\text{(food safety)} \tag{4.9}$$
$$y_{ik} = 0 \quad \text{if } k \text{ may not serve } i \qquad\text{(eligibility: center rules, locks, qualifications)} \tag{4.10}$$
$$w_k = 0 \quad \text{if vehicle } k\text{'s driver is unavailable (daily mode)} \tag{4.11}$$

**Big-M values.** (4.6) must be inactive when $x_{ijk} = 0$. It suffices that $M_{ij} \ge b_i + s_i + t_{ij} - a_j$ (the largest possible violation); choose the smallest such value to keep the LP relaxation tight. Similarly $M' \ge \max_i b_i - \min_k A_k$.

**Why (4.6) also removes subtours.** If every $s_i + t_{ij} > 0$ along a cycle of stops, (4.6) forces $T$ to strictly increase around the cycle, which is impossible (same argument as MTZ in §2.1). JCOA's service times are positive (≥ 1 minute), so this holds. If a test sets $s_i = t_{ij} = 0$ (two recipients in one building treated as separate stops), co-located recipients must first be **merged into one location** (§1.1), which the data layer guarantees.

**Duplicate deliveries are impossible** by (4.1): $\sum_k y_{ik} \le 1$. Unavailable drivers are impossible by (4.11). These are re-checked by the verifier anyway (§11).

### 4.3 Which variant is which

| Variant | Use the constraints |
|---|---|
| TSP | one vehicle, (4.1)–(4.4), $z \equiv 0$ |
| CVRP | + (4.5) |
| VRPTW | + (4.6)–(4.8) |
| MDVRP | several $o_k$ (any of the above) |
| JCOA daily/planning | all of the above + (4.9)–(4.11) + objective §5 |

### 4.4 How OR-Tools represents this

| Formulation | OR-Tools routing |
|---|---|
| $o_k$, $e_k$ | `RoutingIndexManager(num_nodes, num_vehicles, starts, ends)` |
| $c_{ij}$ (and per-vehicle $c^k_{ij}$, §5.3) | `SetArcCostEvaluatorOfVehicle(callback_k, k)` |
| (4.5) | `AddDimensionWithVehicleCapacity(demand_cb, 0, Q, True, "Load")` |
| (4.6)–(4.8) | `AddDimension(time_cb, slack_max, horizon, False, "Time")`; `CumulVar(i).SetRange(a_i, b_i)`; vehicle start/end ranges; `SetSpanUpperBoundForVehicle(H_k, k)` |
| soft windows | `SetCumulVarSoftUpperBound(i, b_i, penalty_per_second)` |
| (4.9) | for each $i$, constraint $\text{Time}(i) - \text{Time}(\text{Start}(k)) \le F$ via `solver.Add` on the vehicle-conditioned expression, or a second "since pickup" dimension starting at 0 at each depot with capacity $F$ |
| (4.10) locks / eligibility | `SetAllowedVehiclesForIndex(allowed, i)` |
| (4.11) | exclude unavailable vehicles from the model, or allowed sets that exclude them |
| $z_i$ with penalty $P$ | `AddDisjunction([i], P)` |
| imbalance (§5.2) | `SetGlobalSpanCostCoefficient` and/or per-vehicle `SetCumulVarSoftUpperBound(End(k), target, penalty)` |

**Check:** for every row, a unit test builds a 3–5 stop instance where only that constraint binds and asserts the solver's answer equals the hand-computed answer (TEST_CASES T-VRP-*).

---

## 5. Objective function (level 3)

$$\min\ \underbrace{\sum_{k}\sum_{i,j} c_{ij}\,x_{ijk}}_{\text{(a) distance/time}} \;+\; \underbrace{\sum_{i \in N}\sum_{k} \lambda_i\,\delta_{ik}\,y_{ik}}_{\text{(b) continuity}} \;+\; \underbrace{\gamma \cdot \mathrm{Imb}(x)}_{\text{(c) workload imbalance}} \;+\; \underbrace{\eta \cdot \mathrm{Ovl}(x)}_{\text{(d) overlap proxy}} \;+\; \underbrace{\sum_i \pi_i\,\ell_i}_{\text{(e) lateness}} \;+\; \underbrace{\sum_k \phi_k\,w_k}_{\text{(f) route fixed cost}} \;+\; \underbrace{P\sum_i z_i}_{\text{level 1}}$$

### 5.1 (a) Distance and time
Defined in §1.4. Default: distance only.

### 5.2 (c) Workload imbalance

Let $L_k$ be the workload of vehicle $k$: by default its route duration $T_{e_k} - T_{o_k}$ (driving + service + waiting). Candidate measures:

| Measure | Formula | Pros / cons |
|---|---|---|
| Range | $\max_k L_k - \min_{k: w_k=1} L_k$ | Intuitive; non-smooth |
| Max (makespan) | $\max_k L_k$ | What OR-Tools' **global span cost** penalizes when all vehicles share a start time: $\text{coef}\cdot(\max_k \text{end}_k - \min_k \text{start}_k)$ |
| Excess over target | $\sum_k \max(0,\, L_k - \tau \bar L)$, $\bar L$ = mean planned workload, $\tau \approx 1.15$ | Separable per vehicle → linear, solver-friendly (soft upper bound on each vehicle's end time) |
| Squared deviation | $\sum_k (L_k - \bar L)^2$ | Smooth, used for **reporting**, not in the solver |

**Used in the solver:** excess over target (separable) plus a small global span coefficient. **Reported:** range, max/mean, and coefficient of variation $\mathrm{CV} = \mathrm{sd}(L)/\mathrm{mean}(L)$ over used routes, where sd is the **population** standard deviation $\sqrt{\tfrac{1}{m}\sum_k (L_k - \bar L)^2}$ over the $m$ used routes.

Why not minimize variance directly? It is quadratic and not decomposable into arc costs, which routing heuristics need for fast move evaluation. The excess-over-target term is piecewise linear in each route's duration and gives the same effect in practice: long routes get shortened first.

### 5.3 (b) Relationship continuity penalty

**Definition of disruption.** Let $g(k)$ be the *regular driver* of vehicle $k$ (planning mode: the route's permanent driver). Recipient location $i$ has baseline vehicle $b(i)$. Moving $i$ to vehicle $k$ is a disruption iff the regular driver changes:
$$\delta_{ik} = \big[\, b(i) \ne \bot \ \wedge\ g(k) \ne g(b(i)) \,\big].$$
(A recipient moved between two routes driven by the *same* person is not disrupted. New recipients have $b(i) = \bot$ and are never "disrupted".) In **daily mode**, the permanent driver is used for $g$, not the substitute: a substitute day is temporary and never counts as a relationship change (FR-DRV-6).

**Penalty weight.** $\lambda_i = \Lambda \cdot \omega_i$ where $\Lambda$ is the global exchange rate (default 5 miles = 8,047 cost units) and $\omega_i \ge 0$ a per-recipient multiplier (default 1; e.g. 3 for a recipient with dementia whose coordinator flagged "strongly prefers same driver"; $\omega_i = \infty$ means locked, §5.4).

**Encoding in an arc-cost solver.** Routing heuristics price moves by arc costs. Define per-vehicle arc costs
$$c^{k}_{ij} = c_{ij} + \lambda_j\,\delta_{jk} \quad \text{for } j \in N, \qquad c^k_{ij} = c_{ij} \text{ for } j \notin N.$$

**Claim.** For any solution, $\sum_k \sum_{i,j} c^k_{ij} x_{ijk} = \sum_{k}\sum_{i,j} c_{ij} x_{ijk} + \sum_{j \in N}\sum_k \lambda_j \delta_{jk} y_{jk}$.

*Proof.* By (4.2), for each served stop $j$ and its vehicle $k$, exactly one arc enters $j$ on vehicle $k$ ($\sum_i x_{ijk} = y_{jk} = 1$), and no arc of any other vehicle enters $j$. So the extra term $\lambda_j \delta_{jk}$ is counted exactly once for each served $j$ (on its serving vehicle) and zero times for dropped $j$. ∎

This is how OR-Tools receives term (b): one transit callback per distinct "driver class" ($\delta_{jk}$ depends on $k$ only through $g(k)$, so vehicles with the same regular driver share a callback).

**Worked example.** Recipient $u$ is on route A (driver Ann). Moving $u$ to route B (driver Bob) shortens total driving by 3 miles. With $\Lambda$ = 5 miles: cost change $= -3 + 5 = +2 > 0$ ⇒ stays. If the move saved 7 miles: $-7 + 5 = -2 < 0$ ⇒ moves (subject to budget). If it saved exactly 5 miles the change is $0$ and $u$ **stays**: the search starts from the current routes (§13 warm start) and only accepts strictly better solutions, so ties keep the status quo. ✔ (TEST_CASES T-CONT-01…03)

### 5.4 Locks and the disruption budget (hard)

- **Locked recipient** $i$: $y_{i,b(i)} = 1$ (allowed vehicle set $= \{b(i)\}$). Or "locked to driver": allowed set $= \{k : g(k) = g(b(i))\}$.
- **Locked route**: all its stops locked, and its order fixed by forcing $x_{i_r i_{r+1} k} = 1$ (OR-Tools: `NextVar(i).SetValues([j])`).
- **Out-of-scope routes**: not in $K$; their stops not in $N$ (they cannot change at all).
- **Disruption budget** $B$ (count of disrupted recipients, weighted by meals or not):
$$\sum_{i \in N}\sum_k \delta_{ik}\, y_{ik} \le B. \tag{5.1}$$
OR-Tools encoding: a "Moves" dimension with transit $\delta_{jk}$ on arcs entering $j$ (per-vehicle callback, by the same argument as §5.3 the end cumul of vehicle $k$ equals its number of disrupted stops), and `solver.Add(sum_k CumulVar(End(k)) <= B)`.

### 5.5 (d) Geographic overlap

Overlap between routes is what coordinators see on the map and dislike: two drivers criss-crossing the same streets. It is a property of **sets of stops**, so it does not decompose into arc costs. We therefore separate **measurement** from **optimization**.

**Measures (reported for every proposal):**
1. **Hull overlap index.** Let $H_k$ be the convex hull of the stop coordinates of route $k$ (projected to a local metric CRS, e.g. the state-plane or UTM zone). 
$$\mathrm{OI} = \frac{\sum_{k<l} \operatorname{area}(H_k \cap H_l)}{\operatorname{area}\big(\bigcup_k H_k\big)} \in [0, \tfrac{|K|-1}{2}].$$
0 means no two hulls intersect. Computed with PostGIS/Shapely. Caveat: routes along a long road have thin hulls; hulls ignore road topology.
2. **Foreign-neighbour share.** For each stop $i$, let $\nu(i)$ be its nearest other stop by travel time $\min(t_{ij}, t_{ji})$. $\mathrm{FNS} = \frac{1}{n}\sum_i [\,\text{route}(\nu(i)) \ne \text{route}(i)\,]$. Interpretable ("18% of stops have their nearest neighbour on another route"), cheap, topology-aware.
3. **Same-centre crossing count** (optional): number of pairs of route polylines that cross.

**Optimization proxy (term (d)).** Minimizing distance already discourages overlap (interleaved routes are rarely shortest). To push further we add a **neighbour-affinity** arc-free term evaluated in a post-optimization local search (§8.3): for each relocate/exchange candidate the full objective including $\eta \cdot \mathrm{FNS}$ is evaluated. Default $\eta$ = 0 in v1 (measure first, tune with JCOA's feedback; DEVELOPMENT_PLAN Phase 5).

### 5.6 (e) Soft lateness and (f) route fixed cost

- $\pi_i$: cost per second late beyond $b_i$ for **preferences** (hard windows simply have no $\ell_i$).
- $\phi_k$: fixed cost for using a vehicle. In planning mode, set $\phi_k$ high to discourage opening a 52nd route; in daily mode $\phi_k = 0$ (all scheduled runs run).

---

## 6. Dropping, infeasibility and reporting (FR-OPT-5, FR-OPT-6)

OR-Tools can only report "no solution" if every stop is mandatory and it fails to find a feasible assignment, which gives no diagnosis. Instead every stop is optional with penalty $P$ (`AddDisjunction`), and **any drop is an error state**: the proposal is marked infeasible and cannot be approved until resolved.

**Choosing $P$.** Let $U = \sum_{j \in N} \max_{i,k} c^k_{ij}$ (an upper bound on the arc-cost part of any solution, because each served stop contributes exactly one incoming arc, plus the at most $|K|$ arcs into end nodes, which we bound by adding $|K|\max c$). Add upper bounds of the other level-3 terms ($\gamma$-, $\pi$-, $\phi$-terms evaluated at their maxima). Call the total $\bar U$. Set $P = \bar U + 1$.

**Claim.** If $P > \bar U$, then among feasible solutions, one that drops fewer stops always has lower total cost.

*Proof.* Let solution $A$ drop $m_A$ stops and $B$ drop $m_B \ge m_A + 1$. Then $\text{cost}(A) \le \bar U + P m_A$ and $\text{cost}(B) \ge 0 + P m_B \ge P m_A + P > P m_A + \bar U \ge \text{cost}(A)$. ∎

So the exact optimum drops the minimum possible number of stops. A *heuristic* may still drop a stop it failed to place; this is why drops are never silent.

**Diagnosis of each dropped stop $i$** (in `optimization/problem.py: diagnose`), in order:
1. **Data**: no confirmed coordinates; no eligible vehicle after locks/eligibility (allowed set empty).
2. **Alone-infeasible**: for every eligible $k$: $q_i > Q_k$; or the one-stop route $o_k \to i \to e_k$ violates windows, duration $H_k$ or food safety $F$. ⇒ "cannot be served by any route even alone: <constraint>".
3. **Aggregate shortage**: $\sum_{i} q_i > \sum_k Q_k$ (capacity) or a lower bound on total time exceeds $\sum_k H_k$. ⇒ "not enough route capacity/time; add a route or a driver".
4. **Otherwise**: "could not be placed by the search within the time limit; try: longer run, extend window, allow another centre". The report lists the cheapest *infeasible* insertion and which constraint it violates by how much (from §7).

Suggested relaxations are computed by re-running insertion (§7) with one constraint relaxed at a time.

---

## 7. Incremental insertion and removal (FR-ENR-1/2/3)

### 7.1 Cheapest feasible insertion of one new location $u$

For each route $k$ with current order $(o_k = p_0, p_1, \dots, p_m, p_{m+1} = e_k)$ and each gap $r \in \{0,\dots,m\}$ (insert between $p_r$ and $p_{r+1}$):
$$\Delta(u, k, r) = c^k_{p_r u} + c^k_{u p_{r+1}} - c^k_{p_r p_{r+1}}.$$
(With the sink, inserting at the end of an open route costs $c_{p_m u} + 0 - 0$.) Choose $\arg\min \Delta$ over **feasible** $(k, r)$; return the best 3 distinct routes to the coordinator.

**Feasibility in $O(1)$ per gap after $O(m)$ preprocessing** (Savelsbergh's forward slack idea):

- Load: feasible iff $\text{load}_k + q_u \le Q_k$ (same for every gap).
- Earliest service start along the current route (forward pass): $E_{p_0} = A_k$, $E_{p_{r+1}} = \max(a_{p_{r+1}},\, E_{p_r} + s_{p_r} + t_{p_r p_{r+1}})$.
- **Latest** service start that keeps the rest of the route feasible (backward pass): $Z_{p_{m+1}} = \min(B_k,\, A_k + H_k)$ (route end limit), and
$$Z_{p_r} = \min\big(b_{p_r},\; Z_{p_{r+1}} - s_{p_r} - t_{p_r p_{r+1}}\big).$$
- Inserting $u$ in gap $r$: $E_u = \max(a_u,\, E_{p_r} + s_{p_r} + t_{p_r u})$; new start at successor $E'_{p_{r+1}} = \max(a_{p_{r+1}},\, E_u + s_u + t_{u p_{r+1}})$. Feasible (time) iff
$$E_u \le b_u \quad\text{and}\quad E'_{p_{r+1}} \le Z_{p_{r+1}}, \quad\text{and food safety } E_u - A_k \le F,\ \text{and successors' food-safety slack holds.}$$

*Why the latest-start test is enough.* $Z_{p}$ is by construction the latest time service can start at $p$ such that every later stop still meets its window and the route meets its end limit (induction from the end: if service at $p_r$ starts by $Z_{p_r}$, the next arrival is at most $Z_{p_r} + s + t \le Z_{p_{r+1}}$; waiting only helps since $\max(a,\cdot)$ is monotone). And start times downstream are monotone non-decreasing in the start time at $p_{r+1}$. ∎ The food-safety limit is handled by also keeping, per position, the minimum remaining slack $\min_{s \ge r}(A_k + F - E_{p_s})$; the insertion delays successors by at most $E'_{p_{r+1}} - E_{p_{r+1}}$ and is feasible iff that delay ≤ the slack.

Total time per new recipient: $O(\sum_k m_k) = O(n)$ with a cached matrix; well under 1 s (NFR-3).

### 7.2 Batch insertion (monthly ~90 new recipients): regret insertion

Inserting one by one in arrival order can strand the last ones. **Regret-2**: repeatedly, for each uninserted $u$, compute best $\Delta_1(u)$ and second-best $\Delta_2(u)$ over *different routes*; insert the $u$ with the largest regret $\Delta_2(u) - \Delta_1(u)$ (the one that would suffer most if its best option disappeared) at its best position; update. Then run intra-route local search (§8) on changed routes only (new recipients are not "disrupted", so existing recipients do not move unless the coordinator widens scope). Complexity $O(p^2 n)$ for $p$ new recipients, trivial at $p \le 100$.

### 7.3 Removal

Removing $u$ between $p_{r-1}$ and $p_{r+1}$:
$$\Delta^{-}(u) = c_{p_{r-1} p_{r+1}} - c_{p_{r-1} u} - c_{u p_{r+1}}.$$
If $c$ satisfies the triangle inequality, $\Delta^- \le 0$ (removal never increases cost). Road matrices *usually* do, but rounding and one-way detours can break it slightly, so the system **computes** $\Delta^-$ rather than assuming it. Time feasibility: with triangle inequality on $t$ (plus $s_u \ge 0$), all later arrival times can only get earlier or stay the same, so windows' upper bounds remain met; earlier arrival just means waiting. Without it, re-verify (the verifier always runs). After removal, optionally re-sequence the route (2-opt/Or-opt) if it saves more than a threshold, which changes **order** only, not drivers.

---

## 8. Local search and metaheuristics

### 8.1 Neighbourhoods

| Move | Description | Cost change (symmetric $c$, route $\ldots a\, b \ldots c\, d \ldots$) |
|---|---|---|
| **2-opt** (intra) | Remove $(a,b)$, $(c,d)$; reconnect $(a,c)$, $(b,d)$, reversing $b\ldots c$ | $c_{ac} + c_{bd} - c_{ab} - c_{cd}$ |
| **Or-opt** (intra) | Move a segment of 1–3 consecutive stops elsewhere in the same route, no reversal | removal delta + insertion delta (§7) |
| **Relocate** (inter) | Move one stop to another route | removal + insertion, plus continuity $\lambda_u(\delta_{u,k'} - \delta_{u,k})$ |
| **Exchange** (inter) | Swap two stops between routes | sum of two relocates evaluated jointly |
| **Cross / 2-opt\*** (inter) | Swap route tails | tail arc deltas; capacity and time rechecked |

For **asymmetric** costs, 2-opt's reversed segment $b \ldots c$ changes cost by $\sum (c_{\text{reversed}} - c_{\text{original}})$ along the segment; computed with prefix sums of forward and backward segment costs in $O(1)$ per move after $O(m)$ preprocessing. Or-opt without reversal avoids the issue.

A solution is a **local optimum** for a neighbourhood if no move improves the objective. Local optima of 2-opt + Or-opt are typically within a few percent of optimal for routes of JCOA's size; GLS (below) escapes local optima.

### 8.2 Guided Local Search (OR-Tools default metaheuristic for us)

When stuck at a local optimum, GLS increases a penalty $p_a$ on arcs $a$ that have high **utility** $\mathrm{util}(a) = c_a / (1 + p_a)$ (expensive arcs not yet penalized much) and continues local search on the augmented cost $c_a + \mu\, p_a$. Over time it pushes the search away from expensive features. The best solution under the *true* cost is kept. Stopping rule: time limit (default 60 s for a centre, 300 s for all) **and** a deterministic configuration (§10).

### 8.3 Post-optimization overlap polish (optional)

A small first-improvement local search over relocate/exchange moves using the **full** objective including the overlap term $\eta \cdot \mathrm{FNS}$, budget-checked (5.1) and verified after every accepted move. Only runs when $\eta > 0$.

---

## 9. Temporary driver substitution (FR-DRV-3)

Daily: set $R$ of uncovered runs (regular driver unavailable), set $S$ of available drivers not already driving an overlapping run.

**Cost of assigning driver $d$ to run $r$:**
$$C_{rd} = w_1\,(1 - \mathrm{fam}_{rd}) + w_2\,\frac{\tau(\text{home}_d, o_r)}{\tau_{\max}} + w_3\,\frac{\text{load}_d}{\text{load}_{\max}}$$
where
- $\mathrm{fam}_{rd} \in [0,1]$ is **familiarity**: the share of today's stops on run $r$ that driver $d$ delivered at least once in the last 8 weeks (inspired by TABLE-Delivery's "likeness" rule);
- $\tau(\text{home}_d, o_r)$ is travel time from the driver's home area to the run's centre (optional: if no home area, 0);
- $\text{load}_d$ = runs driven this week (fairness).

$C_{rd} = \infty$ if $d$ is unavailable for the run's time window, lacks a required qualification, or the vehicle capacity $Q_d < \sum_{i \in r} q_i$.

**Assignment problem.** Choose $a_{rd} \in \{0,1\}$:
$$\min \sum_{r,d} C_{rd}\, a_{rd} \quad\text{s.t.}\quad \sum_d a_{rd} + a_{r\varnothing} = 1\ \forall r,\qquad \sum_r a_{rd} \le m_d\ \forall d$$
where $a_{r\varnothing}$ is "no driver" with large cost $M$ ⇒ run reported uncovered (with the split option of FR-DRV-4). With $m_d = 1$ this is a rectangular **linear assignment problem**, solved exactly by the Hungarian algorithm / `scipy.optimize.linear_sum_assignment` in $O(|R|^2|S|)$. Its LP relaxation has integral optimal vertices (the constraint matrix is totally unimodular), which is why a polynomial exact method exists. With $m_d > 1$ (a driver may do two non-overlapping runs), duplicate driver columns only for time-compatible pairs; still an assignment problem.

The coordinator sees the ranked list per run; the solver's joint optimum is the default pre-selection.

**Route splitting fallback (FR-DRV-4).** If a run stays uncovered, solve §4 in daily mode with $K$ = neighbouring runs of the same centre (and optionally adjacent centres), $N$ = all their stops plus the uncovered run's stops, $b(i)$ = the stop's permanent run, disruption **not** counted ($\delta \equiv 0$ in daily mode since it is temporary), but each existing stop is **locked** to its own run so only the orphaned stops move. This is a pure insertion problem: §7.2 regret insertion followed by intra-route polish.

---

## 10. Determinism and reproducibility (FR-OPT-8, NFR-11)

- OR-Tools: single search worker, fixed `random_seed` (where applicable), `time_limit` **and** a solution limit / `log_search` recorded; matrices passed as integers. Same input + same parameters + same OR-Tools version ⇒ same output.
- Input snapshot (JSON) + config + seed + library versions stored with each job. A `replay` command re-solves and asserts identical output.
- Stops are sorted by stable IDs before building matrices so that database row order cannot change results.
- Wall-clock time limits make results machine-dependent at the margin; for tests we use **solution-count or iteration limits**, not time.

---

## 11. The independent verifier

`domain/invariants.py: verify_plan(plan, context) → list[Violation]`. It recomputes everything from raw data and the plan; it **does not call the solver** and shares no code with it except data classes.

| Check | Definition |
|---|---|
| I1 coverage | multiset of served recipients ∪ reported-infeasible = scheduled active recipients for the date |
| I2 uniqueness | no recipient appears twice across all runs of the date (and no location twice in one run) |
| I3 availability | each run's driver is available for $[T_{o_k}, T_{e_k}]$ and has no overlapping run |
| I4 locks | locked recipients/orders/routes identical to baseline |
| Capacity | $\sum q_i \le Q_k$ per run |
| Time | arrival recurrence §2.4 within windows, duration, food safety |
| Budget | disruptions (§5.3 definition) ≤ $B$ |
| Depot | each run starts at its own centre; centre open that day |
| Geometry | every stop has confirmed coordinates; geometry length ≈ sum of leg distances (±1%) |

A proposal with any violation is rejected before a coordinator sees it (except I1 entries explicitly listed as infeasible, which mark the proposal "needs attention").

---

## 12. Mileage and reimbursement (FR-MIL-*)

**Planned miles** of run $r$ under policy $\rho$:
$$\text{PM}_r = \underbrace{[\rho.\text{home\_leg}]\, d(\text{home}_d, o_r)}_{\text{optional}} + \sum_{(i,j) \in r} d_{ij} + \underbrace{[\rho.\text{return\_leg}]\, d(p_m, \text{return point})}_{\text{optional}}$$
using the route version's road distances (meters → miles, 1 mi = 1,609.344 m).

**Actual miles** $\text{AM}_r$: odometer end − start, or trip miles entered, or GPS-derived when enabled.

**Reimbursable miles** by policy basis: $\text{RM}_r \in \{\text{PM}_r,\ \text{AM}_r,\ \min(\text{PM}_r, \text{AM}_r),\ \text{AM}_r \text{ if approved else } \text{PM}_r\}$.

**Variance flag:** $\text{AM}_r - \text{PM}_r > \max(\theta_{\%} \cdot \text{PM}_r,\ \theta_{\text{abs}})$.

**Amount** for driver $d$ in period $P$:
$$\text{Amt}_{d,P} = \min\Big(\text{cap}_P,\ \sum_{r \in P} \operatorname{round}_\rho\big(\min(\text{cap}_{\text{day}},\ \text{RM}_r) \cdot \text{rate}_\rho(\text{date}_r)\big)\Big) + \text{adjustments}$$
where $\text{rate}_\rho(\cdot)$ is the policy's **dated** rate (a run is paid at the rate in force on its service date), rounding is per line (to the cent, half-up by default) and uses decimal arithmetic, never binary floats.

**Check:** TEST_CASES T-MIL-* include a rate change mid-period, a cap hit, and rounding at .005.

---

## 13. Scale and complexity summary

| Problem | Size (JCOA) | Method | Complexity / budget |
|---|---|---|---|
| Distance matrix | ~1,150 nodes → 1.3 M entries | OSRM `table` in blocks of ≤ 500×500 | seconds; cached |
| TSP per route | 15–35 stops | OR-Tools GLS; Held–Karp in tests ($n \le 12$) | < 2 s |
| Centre-level VRP | 100–300 stops, 5–15 routes | OR-Tools GLS | 30–60 s |
| Full MDVRP | ~1,100 stops, 51 routes, all centres | OR-Tools GLS, warm-started from current routes | ≤ 5 min |
| Insertion of one recipient | all routes | §7.1 | $O(n)$, < 1 s |
| Substitute assignment | ≤ 10 uncovered × ≤ 60 drivers | Hungarian | milliseconds |

All routing variants here are NP-hard (TSP is a special case), so production methods are heuristics with no optimality guarantee. We quantify their quality on synthetic instances against exact methods for small $n$ and against best-known lower bounds (LP relaxation) for medium $n$ (TEST_CASES §3.9).

**Warm start.** In planning mode the current routes are passed as the initial solution (`ReadAssignmentFromRoutes`), so the search begins at zero disruption and only moves away when the objective (including continuity penalties) improves. This is the main mechanism behind "minimal disruption".

---

## 14. How to validate this document (for a reviewer)

1. Re-derive the MTZ subtour argument (§2.1) and the time-based subtour argument (§4.2) on a 3-node cycle.
2. Prove the continuity-encoding claim (§5.3) using flow conservation (4.2).
3. Prove the drop-penalty claim (§6) for a 2-stop example where one stop is alone-infeasible.
4. Hand-compute the latest-start values (§7.1) for TEST_CASES T-INS-03 and confirm which gaps are feasible.
5. Solve the 3×3 substitution example (TEST_CASES T-SUB-01) by enumeration (3! = 6 assignments) and compare with the Hungarian result.
6. Recompute T-MIL-03 with a calculator.

## References

- Toth & Vigo (eds.), *Vehicle Routing: Problems, Methods, and Applications*, 2nd ed., SIAM 2014.
- Miller, Tucker, Zemlin, "Integer programming formulation of traveling salesman problems", *JACM* 1960.
- Held & Karp, "A dynamic programming approach to sequencing problems", *SIAM J.* 1962.
- Savelsbergh, "The vehicle routing problem with time windows: minimizing route duration", *ORSA J. Computing* 1992.
- Voudouris & Tsang, "Guided local search", 1999.
- Christiaens & Vanden Berghe, "Slack Induction by String Removals for Vehicle Routing Problems", *Transportation Science* 2020 (used by TABLE-Delivery).
- Kuhn, "The Hungarian method for the assignment problem", 1955.
- Google OR-Tools routing documentation: developers.google.com/optimization/routing
