# JCOA Delivery Management: Database Schema

Status: Draft 0.1 · Engine: PostgreSQL 16 + PostGIS 3 · Migrations: Alembic · Related: [ARCHITECTURE.md §6](ARCHITECTURE.md), [PROJECT_SPEC.md §5](PROJECT_SPEC.md)

---

## 1. Conventions

- Primary keys: `id uuid DEFAULT gen_random_uuid()`. Human-friendly codes (`route.code = 'C2-R07'`) are separate, unique columns.
- Every table: `created_at timestamptz NOT NULL DEFAULT now()`, `created_by uuid REFERENCES app_user`, and for mutable tables `updated_at`, `updated_by`, `row_version int NOT NULL DEFAULT 1` (optimistic locking; services increment it and check it on update).
- Times: `timestamptz` (UTC) for instants; `date` for service dates; `time` + center time zone for windows. The program time zone is a configuration setting.
- Effective-dated rows use `valid_from date NOT NULL`, `valid_to date NULL` (exclusive; `NULL` = open-ended) plus a generated `daterange` column `validity` with a **GiST exclusion constraint** to prevent overlaps (requires `btree_gist`).
- Money: `numeric(12,2)`; rates `numeric(8,4)`; distances stored in **meters** (`integer`), durations in **seconds** (`integer`).
- Geometry: `geography(Point,4326)` for locations; `geometry(LineString,4326)` for route geometry; metric computations project to a local CRS configured per deployment.
- Soft delete is **not** used for history-bearing entities; instead status columns and effective dates. Hard delete is reserved for retention jobs.
- Enumerations: PostgreSQL `enum` types for stable sets (listed in §8), lookup tables for sets JCOA may extend.

## 2. Entity overview

```mermaid
erDiagram
  SENIOR_CENTER ||--o{ ROUTE : "home of"
  ROUTE ||--o{ ROUTE_VERSION : "versioned as"
  ROUTE_VERSION ||--o{ ROUTE_STOP : "ordered stops"
  DELIVERY_LOCATION ||--o{ ROUTE_STOP : "visited at"
  RECIPIENT ||--|| RECIPIENT_PII : "personal data"
  RECIPIENT }o--|| DELIVERY_LOCATION : "lives at"
  RECIPIENT ||--o{ RECIPIENT_ROUTE_ASSIGNMENT : "permanent route"
  ROUTE ||--o{ RECIPIENT_ROUTE_ASSIGNMENT : ""
  ROUTE ||--o{ ROUTE_DRIVER_ASSIGNMENT : "regular driver"
  DRIVER ||--o{ ROUTE_DRIVER_ASSIGNMENT : ""
  DRIVER ||--o{ DRIVER_WEEKLY_AVAILABILITY : ""
  DRIVER ||--o{ DRIVER_EXCEPTION : ""
  ROUTE ||--o{ ROUTE_RUN : "runs on dates"
  ROUTE_VERSION ||--o{ ROUTE_RUN : "uses"
  DRIVER ||--o{ ROUTE_RUN : "drives"
  ROUTE_RUN ||--o{ TEMPORARY_ASSIGNMENT : "override"
  ROUTE_RUN ||--o{ RUN_STOP : "today's stops"
  RUN_STOP ||--o{ DELIVERY : "per recipient"
  DELIVERY ||--o{ DELIVERY_EVENT : "taps"
  DELIVERY_EVENT ||--o| DELIVERY_PHOTO : ""
  ROUTE_RUN ||--o| MILEAGE_RECORD : ""
  MILEAGE_RECORD }o--|| REIMBURSEMENT_POLICY_VERSION : "priced by"
  REIMBURSEMENT_PERIOD ||--o{ REIMBURSEMENT_LINE : ""
  OPTIMIZATION_JOB ||--o| PROPOSAL : produces
  PROPOSAL ||--o{ PROPOSAL_CHANGE : contains
  PROPOSAL ||--o{ INFEASIBILITY_ITEM : reports
```

## 3. Personal data separation

The production database stores JCOA's **real** recipient and driver data, and the application reads it in full for authorized users (coordinator screens, driver app, authorized exports). Separation below is **data minimization** (components that don't need personal data don't get it) and a target for stronger encryption; it does not limit what production can store. Data categories and rules: [PRIVACY_POLICY.md §2, §5](PRIVACY_POLICY.md).

| Contains personal data (PII) | Pseudonymous / operational |
|---|---|
| `recipient_pii`, `driver_pii`, `app_user` (email), `delivery_photo` (image), free-text notes columns marked 🔒 | everything else: `recipient` (id, status, meal counts, window), `delivery_location` (coordinates, normalized address), routes, runs, deliveries, optimization tables |

- PII columns marked 🔒 are encrypted at the application layer (AES-256-GCM, envelope keys; see ARCHITECTURE §7). Searchable fields (name) also store a **blind index** (`HMAC-SHA256(normalized value, index key)`) for exact-match lookup.
- `delivery_location.address_*` holds a street address (needed to geocode and navigate) but **no names**. It is treated as sensitive (access-controlled, audited on export), not encrypted, so it can be indexed and geocoded.
- The optimizer reads only operational tables. A DB role `optimizer_ro` has no privileges on PII tables.

## 4. Tables

### 4.1 Reference and configuration

```sql
CREATE TABLE program_config (            -- one row per setting, versioned by effective date
  key            text NOT NULL,            -- e.g. 'service_minutes_default', 'max_route_seconds'
  value          jsonb NOT NULL,
  valid_from     date NOT NULL,
  valid_to       date,
  note           text,
  PRIMARY KEY (key, valid_from)
);

CREATE TABLE service_calendar (           -- closures and special days
  service_date   date PRIMARY KEY,
  is_open        boolean NOT NULL,
  reason         text
);

CREATE TABLE meal_type (code text PRIMARY KEY, label text NOT NULL, capacity_units numeric(4,2) NOT NULL DEFAULT 1);
```

### 4.2 Senior centers

```sql
CREATE TABLE senior_center (
  id                 uuid PRIMARY KEY,
  code               text UNIQUE NOT NULL,
  name               text NOT NULL,
  address_line1      text NOT NULL, city text NOT NULL, state text NOT NULL, postal_code text NOT NULL,
  location           geography(Point,4326) NOT NULL,
  pickup_ready_time  time NOT NULL,           -- A_k lower bound
  pickup_latest_time time NOT NULL,
  operating_days     smallint[] NOT NULL,     -- ISO weekdays 1..5
  staging_capacity_meals integer,
  is_active          boolean NOT NULL DEFAULT true
);
```

### 4.3 Recipients and locations

```sql
CREATE TABLE delivery_location (
  id                uuid PRIMARY KEY,
  address_line1     text NOT NULL,
  address_unit      text,                      -- apartment/unit (shown to driver)
  city text NOT NULL, state text NOT NULL, postal_code text NOT NULL,
  normalized_key    text NOT NULL,             -- canonical street+city+zip+unit for dedupe
  location          geography(Point,4326),     -- NULL until geocoded/confirmed
  approach_point    geography(Point,4326),     -- where to park, if different
  geocode_source    geocode_source,            -- enum: census, nominatim, manual, import
  geocode_quality   numeric(3,2),              -- 0..1
  location_confirmed boolean NOT NULL DEFAULT false,
  access_notes_enc  bytea,                     -- 🔒 gate code, key safe, dog
  UNIQUE (normalized_key)
);
CREATE INDEX ON delivery_location USING gist (location);

CREATE TABLE recipient (
  id                uuid PRIMARY KEY,
  external_ref      text UNIQUE,               -- JCOA's client ID, if any (import matching)
  location_id       uuid NOT NULL REFERENCES delivery_location,
  status            recipient_status NOT NULL, -- pending, active, paused, ended
  start_date        date,
  end_date          date,
  delivery_days     smallint[] NOT NULL DEFAULT '{1,2,3,4,5}',
  meals_per_day     smallint NOT NULL DEFAULT 1 CHECK (meals_per_day >= 0),
  meal_type_code    text REFERENCES meal_type,
  window_start      time, window_end time,     -- NULL = center default
  window_is_hard    boolean NOT NULL DEFAULT false,
  service_seconds   integer,                   -- NULL = default
  continuity_weight numeric(4,2) NOT NULL DEFAULT 1,   -- ω_i (MATH_SPEC §5.3)
  lock_mode         lock_mode NOT NULL DEFAULT 'none', -- none, route, driver
  needs_welfare_check boolean NOT NULL DEFAULT false,
  language_code     text,
  CHECK (end_date IS NULL OR start_date IS NULL OR end_date >= start_date)
);

CREATE TABLE recipient_pii (
  recipient_id      uuid PRIMARY KEY REFERENCES recipient ON DELETE CASCADE,
  full_name_enc     bytea NOT NULL,            -- 🔒
  name_blind_index  bytea NOT NULL,
  display_label_enc bytea,                     -- 🔒 what the driver sees, e.g. "Mary R."
  phone_enc         bytea,                     -- 🔒
  emergency_contact_enc bytea,                 -- 🔒
  delivery_notes_enc bytea,                    -- 🔒
  key_version       smallint NOT NULL
);
CREATE INDEX ON recipient_pii (name_blind_index);

CREATE TABLE recipient_status_history (       -- enrollment events
  id uuid PRIMARY KEY, recipient_id uuid NOT NULL REFERENCES recipient,
  from_status recipient_status, to_status recipient_status NOT NULL,
  effective_date date NOT NULL, reason_code text, note_enc bytea
);
```

### 4.4 Drivers and availability

```sql
CREATE TABLE driver (
  id               uuid PRIMARY KEY,
  code             text UNIQUE NOT NULL,
  category         driver_category NOT NULL,  -- staff, volunteer, contractor
  home_area        geography(Point,4326),     -- approximate (e.g. ZIP centroid) for substitute ranking
  capacity_meals   integer NOT NULL,          -- Q_k
  qualifications   text[] NOT NULL DEFAULT '{}',
  max_runs_per_day smallint NOT NULL DEFAULT 1,
  is_active        boolean NOT NULL DEFAULT true,
  user_id          uuid UNIQUE REFERENCES app_user
);

CREATE TABLE driver_pii (
  driver_id uuid PRIMARY KEY REFERENCES driver ON DELETE CASCADE,
  full_name_enc bytea NOT NULL, name_blind_index bytea NOT NULL,
  phone_enc bytea, email_enc bytea, home_address_enc bytea, key_version smallint NOT NULL
);

CREATE TABLE driver_weekly_availability (
  id uuid PRIMARY KEY, driver_id uuid NOT NULL REFERENCES driver,
  iso_weekday smallint NOT NULL CHECK (iso_weekday BETWEEN 1 AND 7),
  available_from time NOT NULL, available_to time NOT NULL,
  valid_from date NOT NULL, valid_to date,
  validity daterange GENERATED ALWAYS AS (daterange(valid_from, valid_to)) STORED,
  CHECK (available_to > available_from),
  EXCLUDE USING gist (driver_id WITH =, iso_weekday WITH =, validity WITH &&)
);

CREATE TABLE driver_exception (                -- vacation, sick, extra availability
  id uuid PRIMARY KEY, driver_id uuid NOT NULL REFERENCES driver,
  kind exception_kind NOT NULL,               -- unavailable, available
  starts_on date NOT NULL, ends_on date NOT NULL,   -- inclusive
  from_time time, to_time time,               -- NULL = whole day
  reason_code text, CHECK (ends_on >= starts_on)
);
```

Availability of driver $d$ on date $D$ for interval $[t_1,t_2]$: weekly pattern covers it **and** no `unavailable` exception overlaps, **or** an `available` exception covers it. Implemented once in `domain/availability.py` and mirrored by a SQL function `driver_available(d, D, t1, t2)` used in a trigger on `route_run` and `temporary_assignment` (defence in depth for invariant I3).

### 4.5 Routes, versions, stops and permanent assignments

```sql
CREATE TABLE route (
  id uuid PRIMARY KEY,
  code text UNIQUE NOT NULL,                  -- 'C2-R07'
  name text NOT NULL,
  center_id uuid NOT NULL REFERENCES senior_center,
  service_days smallint[] NOT NULL DEFAULT '{1,2,3,4,5}',
  returns_to_center boolean,                  -- NULL = global default
  is_locked boolean NOT NULL DEFAULT false,   -- whole route excluded from optimization
  status route_status NOT NULL DEFAULT 'active'
);

CREATE TABLE route_version (
  id uuid PRIMARY KEY,
  route_id uuid NOT NULL REFERENCES route,
  version_no integer NOT NULL,
  valid_from date NOT NULL, valid_to date,
  validity daterange GENERATED ALWAYS AS (daterange(valid_from, valid_to)) STORED,
  geometry geometry(LineString,4326),          -- road polyline (OSRM route)
  planned_distance_m integer, planned_duration_s integer,
  routing_data_version text NOT NULL,          -- OSRM dataset id used
  source version_source NOT NULL,              -- import, manual, proposal, insertion
  proposal_id uuid REFERENCES proposal,
  UNIQUE (route_id, version_no),
  EXCLUDE USING gist (route_id WITH =, validity WITH &&)
);

CREATE TABLE route_stop (
  route_version_id uuid NOT NULL REFERENCES route_version ON DELETE CASCADE,
  seq integer NOT NULL CHECK (seq >= 1),
  location_id uuid NOT NULL REFERENCES delivery_location,
  order_locked boolean NOT NULL DEFAULT false,
  leg_distance_m integer, leg_duration_s integer,   -- from previous stop/center
  PRIMARY KEY (route_version_id, seq),
  UNIQUE (route_version_id, location_id)            -- a location once per version
);

CREATE TABLE recipient_route_assignment (     -- PERMANENT: which route a recipient belongs to
  id uuid PRIMARY KEY,
  recipient_id uuid NOT NULL REFERENCES recipient,
  route_id uuid NOT NULL REFERENCES route,
  valid_from date NOT NULL, valid_to date,
  validity daterange GENERATED ALWAYS AS (daterange(valid_from, valid_to)) STORED,
  reason assignment_reason NOT NULL,          -- import, new_enrollment, optimization, manual
  proposal_id uuid REFERENCES proposal,
  EXCLUDE USING gist (recipient_id WITH =, validity WITH &&)   -- one route at a time (I2 at the source)
);

CREATE TABLE route_driver_assignment (        -- PERMANENT: regular driver of a route
  id uuid PRIMARY KEY,
  route_id uuid NOT NULL REFERENCES route,
  driver_id uuid NOT NULL REFERENCES driver,
  valid_from date NOT NULL, valid_to date,
  validity daterange GENERATED ALWAYS AS (daterange(valid_from, valid_to)) STORED,
  EXCLUDE USING gist (route_id WITH =, validity WITH &&)       -- one regular driver per route
);
```

Consistency rule (service-layer + deferred constraint trigger): for each date, the set of locations in a route's active version = locations of recipients whose active `recipient_route_assignment` is that route and who are not ended. A nightly check job reports any mismatch.

### 4.6 Daily operations

```sql
CREATE TABLE route_run (                     -- one route on one service date
  id uuid PRIMARY KEY,
  route_id uuid NOT NULL REFERENCES route,
  route_version_id uuid NOT NULL REFERENCES route_version,
  service_date date NOT NULL,
  permanent_driver_id uuid REFERENCES driver, -- copied from route_driver_assignment at materialization
  driver_id uuid REFERENCES driver,           -- effective driver (permanent or temporary); NULL = uncovered
  status run_status NOT NULL DEFAULT 'planned', -- planned, published, in_progress, completed, cancelled
  planned_start timestamptz, planned_end timestamptz,
  actual_start timestamptz, actual_end timestamptz,
  planned_distance_m integer, planned_duration_s integer,
  UNIQUE (route_id, service_date)
);
CREATE INDEX ON route_run (service_date, driver_id);
-- trigger: driver_available(driver_id, service_date, planned_start, planned_end) AND no overlapping run (I3)

CREATE TABLE temporary_assignment (          -- TEMPORARY: never touches permanent tables
  id uuid PRIMARY KEY,
  kind temp_kind NOT NULL,                    -- driver_substitution, stop_transfer
  route_id uuid NOT NULL REFERENCES route,    -- for driver_substitution
  substitute_driver_id uuid REFERENCES driver,
  recipient_id uuid REFERENCES recipient,     -- for stop_transfer
  target_route_id uuid REFERENCES route,      -- for stop_transfer
  starts_on date NOT NULL, ends_on date NOT NULL,
  reason_code text, approved_by uuid NOT NULL REFERENCES app_user,
  CHECK (ends_on >= starts_on),
  CHECK ((kind = 'driver_substitution' AND substitute_driver_id IS NOT NULL)
      OR (kind = 'stop_transfer' AND recipient_id IS NOT NULL AND target_route_id IS NOT NULL))
);

CREATE TABLE run_stop (                       -- materialized stop list for a run (after temp transfers)
  run_id uuid NOT NULL REFERENCES route_run ON DELETE CASCADE,
  seq integer NOT NULL,
  location_id uuid NOT NULL REFERENCES delivery_location,
  planned_arrival timestamptz,
  is_temporary boolean NOT NULL DEFAULT false,
  PRIMARY KEY (run_id, seq),
  UNIQUE (run_id, location_id)
);

CREATE TABLE delivery (                       -- one recipient on one run
  id uuid PRIMARY KEY,
  run_id uuid NOT NULL REFERENCES route_run,
  service_date date NOT NULL,                 -- denormalized for the uniqueness constraint
  recipient_id uuid NOT NULL REFERENCES recipient,
  location_id uuid NOT NULL REFERENCES delivery_location,
  meals smallint NOT NULL,
  outcome delivery_outcome NOT NULL DEFAULT 'pending', -- pending, delivered, not_home, refused, problem, skipped
  outcome_at timestamptz,
  UNIQUE (recipient_id, service_date)         -- I2: at most one delivery per recipient per day
);

CREATE TABLE delivery_event (                 -- append-only driver taps (idempotent)
  id uuid PRIMARY KEY,                        -- generated ON THE PHONE (UUIDv7); retries reuse it
  delivery_id uuid NOT NULL REFERENCES delivery,
  driver_id uuid NOT NULL REFERENCES driver,
  device_id uuid NOT NULL REFERENCES device,
  kind event_kind NOT NULL,
  occurred_at timestamptz NOT NULL,           -- phone clock
  received_at timestamptz NOT NULL DEFAULT now(),
  problem_code text, note_enc bytea           -- 🔒
);

CREATE TABLE delivery_photo (
  id uuid PRIMARY KEY, event_id uuid UNIQUE NOT NULL REFERENCES delivery_event,
  object_key text NOT NULL, bytes integer NOT NULL, sha256 bytea NOT NULL,
  delete_after date NOT NULL                  -- retention
);
```

### 4.7 Mileage and reimbursement

```sql
CREATE TABLE reimbursement_policy (id uuid PRIMARY KEY, code text UNIQUE NOT NULL, name text NOT NULL);

CREATE TABLE reimbursement_policy_version (
  id uuid PRIMARY KEY, policy_id uuid NOT NULL REFERENCES reimbursement_policy,
  valid_from date NOT NULL, valid_to date,
  validity daterange GENERATED ALWAYS AS (daterange(valid_from, valid_to)) STORED,
  rate_per_mile numeric(8,4) NOT NULL,
  basis mileage_basis NOT NULL,               -- planned, actual, lesser, actual_if_approved
  include_home_leg boolean NOT NULL, include_return_leg boolean NOT NULL,
  daily_cap_miles numeric(8,2), period_cap_amount numeric(12,2),
  rounding rounding_rule NOT NULL DEFAULT 'half_up_cent',
  variance_pct numeric(5,2) NOT NULL, variance_abs_miles numeric(6,2) NOT NULL,
  EXCLUDE USING gist (policy_id WITH =, validity WITH &&)
);

CREATE TABLE driver_policy_assignment (driver_id uuid REFERENCES driver, policy_id uuid REFERENCES reimbursement_policy,
  valid_from date NOT NULL, valid_to date, PRIMARY KEY (driver_id, valid_from));

CREATE TABLE mileage_record (
  id uuid PRIMARY KEY,
  run_id uuid UNIQUE NOT NULL REFERENCES route_run,
  driver_id uuid NOT NULL REFERENCES driver,
  planned_miles numeric(8,2) NOT NULL,
  odometer_start numeric(9,1), odometer_end numeric(9,1),
  actual_miles numeric(8,2),
  gps_miles numeric(8,2),
  variance_flag boolean NOT NULL DEFAULT false,
  review_status review_status NOT NULL DEFAULT 'not_required', -- not_required, pending, approved, rejected
  reviewed_by uuid REFERENCES app_user, review_note text,
  CHECK (odometer_end IS NULL OR odometer_start IS NULL OR odometer_end >= odometer_start)
);

CREATE TABLE reimbursement_period (
  id uuid PRIMARY KEY, starts_on date NOT NULL, ends_on date NOT NULL,
  status period_status NOT NULL DEFAULT 'open',   -- open, submitted, approved, paid (approved+ = locked)
  approved_by uuid REFERENCES app_user, approved_at timestamptz
);

CREATE TABLE reimbursement_line (              -- append-only once period approved
  id uuid PRIMARY KEY, period_id uuid NOT NULL REFERENCES reimbursement_period,
  driver_id uuid NOT NULL REFERENCES driver,
  mileage_record_id uuid REFERENCES mileage_record,   -- NULL for adjustments
  policy_version_id uuid NOT NULL REFERENCES reimbursement_policy_version,
  miles numeric(8,2) NOT NULL, rate numeric(8,4) NOT NULL, amount numeric(12,2) NOT NULL,
  kind line_kind NOT NULL,                     -- run, cap_adjustment, correction
  corrects_line_id uuid REFERENCES reimbursement_line,
  note text
);
```

### 4.8 Optimization

```sql
CREATE TABLE optimization_job (
  id uuid PRIMARY KEY,
  kind opt_kind NOT NULL,          -- sequence_route, multi_route, insert_batch, split_run, substitutes
  status job_status NOT NULL,      -- queued, running, succeeded, failed, cancelled
  requested_by uuid NOT NULL REFERENCES app_user,
  scope jsonb NOT NULL,            -- route ids / center ids / dates
  params jsonb NOT NULL,           -- weights, budget, time limit, seed
  input_snapshot jsonb NOT NULL,   -- pseudonymous problem (no PII) — reproducibility
  input_fingerprint bytea NOT NULL,-- hash of row_versions of all inputs (staleness check)
  solver_versions jsonb NOT NULL,  -- ortools, osrm dataset, app git sha
  started_at timestamptz, finished_at timestamptz, error text,
  locked_by text, locked_until timestamptz      -- job queue lease
);
CREATE INDEX ON optimization_job (status) WHERE status = 'queued';

CREATE TABLE proposal (
  id uuid PRIMARY KEY, job_id uuid UNIQUE NOT NULL REFERENCES optimization_job,
  status proposal_status NOT NULL,     -- ready, needs_attention, approved, partially_approved, rejected, stale
  effective_date date NOT NULL,
  metrics_before jsonb NOT NULL, metrics_after jsonb NOT NULL,  -- distance, time, CV, OI, FNS, disruptions
  verifier_report jsonb NOT NULL,
  decided_by uuid REFERENCES app_user, decided_at timestamptz
);

CREATE TABLE proposal_change (
  id uuid PRIMARY KEY, proposal_id uuid NOT NULL REFERENCES proposal,
  change_kind change_kind NOT NULL,    -- move_recipient, reorder_route, new_route, close_route
  recipient_id uuid REFERENCES recipient, from_route_id uuid REFERENCES route, to_route_id uuid REFERENCES route,
  new_sequence jsonb,                  -- for reorder: ordered location ids
  cost_delta numeric, reason_class text, is_disruption boolean NOT NULL DEFAULT false,
  selected boolean NOT NULL DEFAULT true, depends_on uuid[]   -- partial approval rules
);

CREATE TABLE infeasibility_item (
  id uuid PRIMARY KEY, proposal_id uuid NOT NULL REFERENCES proposal,
  recipient_id uuid REFERENCES recipient, route_id uuid REFERENCES route,
  constraint_code text NOT NULL,       -- capacity, window, duration, food_safety, no_driver, no_location, search_limit
  detail jsonb NOT NULL, suggested_relaxations jsonb
);

CREATE TABLE matrix_cache (
  fingerprint bytea PRIMARY KEY,       -- hash(sorted location ids + coords, profile, routing_data_version)
  n integer NOT NULL, distances bytea NOT NULL, durations bytea NOT NULL,  -- int32 arrays, zstd
  created_at timestamptz NOT NULL DEFAULT now()
);
```

### 4.9 Users, devices, audit, imports

```sql
CREATE TABLE app_user (
  id uuid PRIMARY KEY, email citext UNIQUE NOT NULL, display_name text NOT NULL,
  role user_role NOT NULL,             -- admin, coordinator, center_staff, driver, auditor
  center_ids uuid[],                   -- center_staff scope
  idp_subject text UNIQUE, password_hash text, totp_secret_enc bytea,
  is_active boolean NOT NULL DEFAULT true, last_login_at timestamptz
);

CREATE TABLE device (
  id uuid PRIMARY KEY, user_id uuid NOT NULL REFERENCES app_user,
  label text, enrolled_at timestamptz NOT NULL, revoked_at timestamptz,
  refresh_token_hash bytea NOT NULL, pin_hash text NOT NULL
);

CREATE TABLE audit_log (                -- append-only; app role has INSERT only
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  occurred_at timestamptz NOT NULL DEFAULT now(),
  actor_user_id uuid, actor_kind text NOT NULL,     -- user, system, job
  action text NOT NULL,                             -- create, update, delete, approve, export, login, view_pii
  entity_type text NOT NULL, entity_id uuid,
  before jsonb, after jsonb,                        -- PII fields stored as "[encrypted]" markers, never plaintext
  request_id uuid, ip inet,
  prev_hash bytea, row_hash bytea                   -- hash chain for tamper evidence
);
CREATE INDEX ON audit_log (entity_type, entity_id, occurred_at);

CREATE TABLE import_job (
  id uuid PRIMARY KEY, source import_source NOT NULL,   -- csv, xlsx, google_sheet
  source_ref text, column_mapping jsonb NOT NULL, status job_status NOT NULL,
  dry_run boolean NOT NULL, summary jsonb, requested_by uuid NOT NULL REFERENCES app_user
);
CREATE TABLE import_issue (id uuid PRIMARY KEY, import_job_id uuid NOT NULL REFERENCES import_job,
  row_number integer, severity text NOT NULL, code text NOT NULL, message text NOT NULL);
```

## 5. Invariants enforced in the database (defence in depth)

| Invariant | DB mechanism | Also checked by |
|---|---|---|
| One permanent route per recipient at a time | exclusion constraint on `recipient_route_assignment` | verifier |
| One regular driver per route at a time | exclusion constraint on `route_driver_assignment` | verifier |
| One active version per route per date | exclusion constraint on `route_version` | — |
| Location once per route version / run | `UNIQUE (route_version_id, location_id)`, `UNIQUE (run_id, location_id)` | verifier |
| At most one delivery per recipient per day (I2) | `UNIQUE (recipient_id, service_date)` on `delivery` | verifier |
| Driver available and not double-booked (I3) | trigger on `route_run`, `temporary_assignment` | verifier, service layer |
| Idempotent driver taps | client-generated `delivery_event.id` PK; `INSERT … ON CONFLICT DO NOTHING` | sync tests |
| Approved reimbursement periods immutable | trigger rejects UPDATE/DELETE on lines of approved periods | tests |
| Audit log append-only | privileges + hash chain | nightly verification job |

## 6. Derived views

- `v_active_route_stops(date)`: active version stops per route for a date.
- `v_uncovered_runs(date)`: runs with `driver_id IS NULL` or failing availability.
- `v_run_progress(date)`: per run delivered/total, last event time (dashboard).
- `v_mileage_variance(period)`.
- `v_route_quality`: current distance vs last re-sequenced distance, load/capacity, duration/limit (FR-ENR-4).

## 7. Retention

Retention values are placeholders until JCOA confirms them (PRIVACY_POLICY P4, safeguard S10).

| Data | Default retention (configurable, confirm with JCOA) | Mechanism |
|---|---|---|
| Delivery photos | 90 days | `delete_after`, nightly job deletes object + row |
| Delivery events, deliveries, runs | 7 years | archive partition by year |
| Ended recipients' PII | anonymize 3 years after end date | replace `recipient_pii` with tombstone; keep pseudonymous history |
| Audit log | 7 years | yearly partitions |
| Optimization input snapshots | 2 years | job cleanup |
| Phone-side data | 7 days | driver app |

## 8. Enum types

`recipient_status`(pending, active, paused, ended) · `lock_mode`(none, route, driver) · `geocode_source` · `driver_category`(staff, volunteer, contractor) · `exception_kind`(unavailable, available) · `route_status`(active, retired) · `version_source`(import, manual, proposal, insertion, removal) · `assignment_reason` · `run_status` · `temp_kind`(driver_substitution, stop_transfer) · `delivery_outcome` · `event_kind`(start_run, delivered, not_home, refused, problem, finish_run, undo) · `mileage_basis` · `rounding_rule` · `review_status` · `period_status` · `line_kind` · `opt_kind` · `job_status` · `proposal_status` · `change_kind` · `user_role` · `import_source`.

## 9. Synthetic data and real data

**Real data** enters production through the import service (`import_job`, PROJECT_SPEC FR-IO-1), which accepts JCOA's actual spreadsheet layouts and all fields JCOA uses; there is no separate "real data" schema. Development and test environments use the synthetic generator below (PRIVACY_POLICY §4).

`backend/jcoa/synthetic/` generates a complete, seeded dataset matching this schema: ~6 senior centers, 51 routes, ~1,000 locations / ~1,100 recipients with realistic clustering (Gaussian blobs around centers plus rural scatter), 60 drivers with weekly patterns and exceptions, 8 weeks of history (runs, deliveries, mileage), monthly churn (+90/−35). Names come from a fake-name list. Locations are random points snapped to OSM road segments (so routing behaves realistically), with fabricated house numbers; the generator never looks up, geocodes or stores real residents' data, and every synthetic row carries `synthetic = true` in its import metadata. Same seed ⇒ same dataset. The generator can also emit spreadsheets in JCOA's real column layouts (once known, DEVELOPMENT_PLAN M0.1) filled with synthetic values, so the production import path is tested end to end.
