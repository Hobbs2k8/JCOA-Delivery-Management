# AGENTS.md: Guide for AI coding agents and contributors

This file tells AI coding agents (Claude Code, Codex, Copilot, etc.) and human contributors how to work in this repository. Read it before changing anything. `CLAUDE.md`, if present, should point here.

## 1. What this project is

A meal-delivery logistics platform for the Jefferson Council on Aging (JCOA): ~1,100 meals a day, 51 routes, multiple senior centers, long-standing driver–recipient relationships. Start with:

1. [PROJECT_SPEC.md](PROJECT_SPEC.md): what and why (requirements `FR-*`, `NFR-*`, open questions `Q*`)
2. [ARCHITECTURE.md](ARCHITECTURE.md): how (modules, dependency rules, data-flow register)
3. [MATH_SPEC.md](MATH_SPEC.md): the optimization formulations
4. [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md): tables and DB-level invariants
5. [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md): phases, modules, acceptance criteria
6. [TEST_CASES.md](TEST_CASES.md): test IDs (`T-*`) every module must implement

**Current phase: design. No application code has been written yet.** Do not start implementing a phase unless the user asks for that phase.

## 2. Non-negotiable rules

1. **No real personal data. Ever.** Do not paste, generate from, request, fetch or commit real recipient, driver or JCOA data, including names, addresses, phone numbers, notes or spreadsheets, in code, tests, fixtures, docs, commit messages, issues or prompts. Use the synthetic generator (`backend/jcoa/synthetic/`). If you are shown something that looks real, stop and tell the user.
2. **Never weaken the invariants.** Every plan must satisfy I1 coverage, I2 uniqueness, I3 driver availability and I4 locks (PROJECT_SPEC FR-OPT-5, MATH_SPEC §11). Never remove or relax a verifier check, DB constraint or trigger to make a test pass. A failing invariant test is a bug in the code under test.
3. **Optimizers produce proposals, never writes.** Nothing in `optimization/` touches the database. Live routes change only through an approved proposal or an explicit coordinator action in `services/`.
4. **Never drop a recipient silently.** Any unserved stop must become an `InfeasibilityItem` with a constraint code.
5. **Permanent and temporary assignments are separate.** Temporary assignments never modify `recipient_route_assignment`, `route_driver_assignment` or `route_version`.
6. **Configurable, not hard-coded:** capacities, windows, service times, return trips, reimbursement rates and caps, thresholds, retention. Placeholders live in config/seed files with a comment `# placeholder: unconfirmed (Q#)`.
7. **Outbound network calls only from adapter packages** (`routing/`, `geocoding/`, `integrations/`) and only if listed in ARCHITECTURE §9. Never send names or notes to any external service.
8. **No PII in logs, errors, metrics, audit `before/after` plaintext, or optimization snapshots.** Use IDs.
9. **Money uses `Decimal`**, never `float`. Distances in meters and durations in seconds as integers inside the solver.
10. **Determinism:** solver tests use a fixed seed and solution/iteration limits, not wall-clock limits.
11. **No code copied from TABLE-Delivery or `monocoder77/table-route-packets`** until the license decision (DEVELOPMENT_PLAN M0.4) is recorded as an ADR. Concepts may be reused with attribution in comments.
12. **Secrets** never go in the repo. Use `.env` (git-ignored) and `.env.example` with dummy values.

## 3. Repository layout (planned)

```
backend/jcoa/{domain,optimization,routing,geocoding,persistence,services,api,jobs,security,synthetic}
backend/tests/{unit,property,integration,e2e}
frontend/{coordinator,driver,shared}
infra/{docker-compose.yml,osrm,backups}
docs/adr/
```

Dependency direction (enforced by `import-linter`): `api → services → {domain, optimization, persistence, routing, geocoding, security}`; `optimization → domain`; `domain →` nothing. If you need to break a rule, stop and ask; don't add an exception.

## 4. Commands (once scaffolding exists, Phase 0 M0.5)

```bash
make setup          # install Python (uv) and Node (pnpm) deps, pre-commit hooks
make dev            # docker compose up: postgres+postgis, osrm (small extract), api, worker, frontends
make seed PRESET=center SEED=42   # synthetic data
make check          # lint + typecheck + unit + property tests + import-linter + traceability
make test-int       # integration tests (Testcontainers)
make e2e            # Playwright
make bench          # performance and solver benchmarks
```

Run `make check` before declaring any task done. If a command does not exist yet, say so; don't invent output.

## 5. How to work on a task

1. Find the requirement (`FR-*`) and the module (`M*.*`) in DEVELOPMENT_PLAN. Its acceptance criteria define done.
2. Find the test IDs in TEST_CASES. Write or update those tests **first**; mark them with the ID (`@pytest.mark.tid("T-INS-03")`, or `describe("T-MOB-04", …)`).
3. Implement in the right layer. Keep `domain/` and `optimization/` pure (no I/O, no clock, no randomness without an injected seed).
4. For any math change, update MATH_SPEC.md **in the same change**, with a small hand-checkable example and a matching test.
5. For any schema change, add an Alembic migration (upgrade and downgrade) and update DATABASE_SCHEMA.md.
6. For a new outbound data flow, update ARCHITECTURE §9 and add a privacy test.
7. For a significant decision, add an ADR in `docs/adr/`.
8. Keep changes small and focused; one module per PR where possible.

## 6. Coding standards

- **Python 3.12**: `ruff` (lint+format), `mypy --strict` for `domain/` and `optimization/`, dataclasses or Pydantic models at boundaries, type hints everywhere, docstrings that cite MATH_SPEC sections for algorithms (e.g. `"""Cheapest feasible insertion. MATH_SPEC §7.1."""`).
- **TypeScript**: strict mode, ESLint, no `any` without a comment; React function components; accessibility (labels, focus, contrast) per WCAG 2.1 AA.
- **SQL**: migrations only through Alembic; constraints named; no raw string-formatted SQL.
- **Errors**: typed domain errors; never swallow exceptions in jobs; failed jobs record a PII-free error.
- **Time**: store UTC; convert with the configured program time zone; inject a clock in domain code for tests.
- **Comments** explain *why*; reference requirement IDs where useful.

## 7. Testing expectations

- Every new behaviour has a test; every bug fix has a regression test that failed before the fix.
- Optimization code: hand-computed small cases (TEST_CASES §3), property tests for invariants, oracle comparisons (Held–Karp / brute force / MILP) for small n.
- Coverage ≥ 85% overall, ≥ 95% branches in `domain/`.
- Never mark a test `skip`/`xfail` to make CI green without the user's agreement and a linked issue.
- Report test results truthfully, including failures and anything not run.

## 8. Privacy checklist for every PR

- [ ] No real data in code, fixtures, screenshots or docs
- [ ] No new PII fields in logs, metrics, snapshots or error messages
- [ ] New PII columns are in a `*_pii` table and encrypted (DATABASE_SCHEMA §3)
- [ ] New outbound calls are in an adapter and in the data-flow register
- [ ] RBAC policy tests updated for new endpoints

## 9. When to stop and ask the user

- A requirement is ambiguous or depends on an open question (PROJECT_SPEC §8).
- A change would alter an invariant, the objective's priority order, or the permanent/temporary distinction.
- You would need real data, credentials, a paid service, or a new external service.
- A dependency rule or privacy rule seems to block the task.
- You are about to delete data, rewrite migrations that have been applied, or force-push.

## 10. Glossary pointer

See PROJECT_SPEC §4. Key terms: *location* (stop) vs *recipient*; *route* vs *route version* vs *route run*; *permanent* vs *temporary* assignment; *proposal*; *disruption*; *locked*; *infeasible*.
