# JCOA Delivery Management: Data Handling and Privacy Policy

| | |
|---|---|
| Status | Draft 0.2: replaces the earlier "synthetic data only" wording scattered across the design docs |
| Date | 2026-12-18 |
| Authority | **This is the canonical policy.** Other documents reference it and must not restate it differently. If another document conflicts with this one, this one wins, and the other document is a bug to fix |
| Owner | Project lead, with JCOA's designated privacy/program contact (to be named, P1) |

---

## 1. Purpose and principle

JCOA is a real meal-delivery program. The production application **exists to process real operational data**: recipients' names, addresses and delivery instructions, drivers' profiles and contact details, route spreadsheets, delivery confirmations, mileage and reimbursement records. Privacy requirements in this project **must not prevent** those capabilities. They govern **where** real data may be, **who** may see it, **what** leaves our systems, and **how** it is protected.

The one-sentence policy:

> **Real data belongs in production (and in JCOA-authorized environments with production-level safeguards). Development, testing, CI and demonstrations use synthetic or de-identified data by default. Everywhere, data is minimized, access-controlled, encrypted, audited and retained only as long as needed.**

## 2. Data categories

| Category | Examples | Sensitivity | Where stored (DATABASE_SCHEMA) |
|---|---|---|---|
| **R1 Recipient identity and contact** | Name, phone, emergency contact | High | `recipient_pii` (encrypted columns) |
| **R2 Recipient delivery information** | Street address, unit, coordinates, access instructions (gate code, key safe, pets), delivery notes, meal type, delivery days/window, welfare-check flag | High (access codes, health-adjacent meal/diet info) | `delivery_location`, `recipient`, encrypted note columns |
| **D1 Driver identity and contact** | Name, phone, email, home address | High | `driver_pii` (encrypted) |
| **D2 Driver operational** | Availability, capacity, qualifications, approximate home area, route history | Medium | `driver`, availability tables |
| **O1 Operational records** | Routes, runs, assignments, delivery outcomes, event timestamps | Medium | operational tables |
| **O2 Delivery photographs** | Photo at the door | High (may show home, people) | private object storage, `delivery_photo` |
| **F1 Mileage and reimbursement** | Odometer readings, miles, amounts, approvals | Medium (financial) | mileage/reimbursement tables |
| **S1 Staff accounts and audit** | Emails, logins, audit trail | Medium | `app_user`, `audit_log` |

"Personal information" below means R1, R2, D1, O2 and any record that identifies a person.

## 3. Authorized production processing (in scope, required)

The production application **must** support, for authorized users:

1. **Importing** JCOA's actual spreadsheets (CSV, XLSX, Google Sheets) and operational records, including all R1/R2/D1 fields JCOA uses.
2. **Storing and managing** real recipient and driver profiles (create, edit, pause, end, merge duplicates).
3. **Processing recipient addresses** for geocoding, route optimization, distance matrices, route geometry and driver navigation.
4. **Maintaining** permanent and temporary driver–recipient assignments and their history.
5. **Recording** delivery confirmations, problems, optional photos, mileage and reimbursement information.
6. **Operational reporting and authorized exports**, including exports that contain personal information when the user's role permits it (e.g. a coordinator exporting a route list with names and phone numbers for a contingency plan).
7. **Showing drivers** what they need to deliver safely: recipient name or display label, address and unit, access and delivery instructions, meal details, and (if JCOA enables it) a contact phone.

Safeguards in §5 apply to all of these. A safeguard that would make one of these capabilities impossible must be redesigned, not used as a reason to drop the capability; raise it with JCOA.

## 4. Environments

| Environment | Data allowed | Controls |
|---|---|---|
| **Production** | Real data (all categories) | Full safeguards (§5) |
| **Authorized restricted environment** (optional: UAT, import rehearsal, incident debugging) | Real data **only** with JCOA's written authorization stating purpose, data, people and end date | Same safeguards as production (SSO, RBAC, encryption, audit, backups only as agreed, deletion at end date); access limited to named people; recorded in a register |
| **Staging** | Synthetic, or de-identified data approved by JCOA | No real personal information |
| **Development (laptops), CI, demos, training** | Synthetic (default) or de-identified data | No real personal information; nothing real committed |

**De-identified** means: names, phone numbers, emails, emergency contacts, free-text notes, access codes, unit numbers and photos removed or replaced; addresses replaced by synthetic points or generalized (e.g. to ZIP or census-block centroid); IDs re-keyed. Re-identification must not be reasonably possible. De-identified datasets need JCOA's approval before use outside production.

**Synthetic data** comes from the seeded generator (`backend/jcoa/synthetic/`, DATABASE_SCHEMA §9). It is kept and maintained for development, simulations, benchmarks, demonstrations and testing, and its fixtures mimic JCOA's real spreadsheet **layouts** (column names, quirks) so that real imports are tested without real values.

## 5. Production safeguards

| # | Safeguard | Requirement | Specified in |
|---|---|---|---|
| S1 | **Authentication** | SSO for staff where available, else password + TOTP; drivers via device enrollment + PIN; revocation | PROJECT_SPEC FR-SEC-4, ARCHITECTURE §7 |
| S2 | **Role-based access** | Least privilege by role and scope (center, own runs, service date); PII fields visible only to roles that need them; bulk export restricted to authorized roles | FR-SEC-1 |
| S3 | **Encryption** | TLS for all traffic; encrypted disks and backups; application-level encryption for high-sensitivity columns (R1, D1, notes, access codes) | FR-SEC-3, DATABASE_SCHEMA §3 |
| S4 | **Data minimization in storage and processing** | Components that don't need personal information don't get it (e.g. the optimizer reads coordinates, demands and windows, not names); separation of PII and operational tables | FR-DATA-2, ARCHITECTURE §7 |
| S5 | **Data minimization to external services** | Each integration sends only the fields it needs (§6) | ARCHITECTURE §9 |
| S6 | **Credential management** | Secrets in a secret manager/environment, never in Git; rotation; separate credentials per environment; per-integration least-privilege scopes (e.g. Google Sheets read-only unless exporting) | ARCHITECTURE §7 |
| S7 | **Audit logging** | Who did what, when, to which record; exports and bulk views logged with row counts; logs reference IDs and mark sensitive fields as changed without storing plaintext values | FR-SEC-2 |
| S8 | **Application logs and monitoring** | No personal information in logs, metrics, traces or error reports (IDs only; scrubbing in error tracking) | ARCHITECTURE §10 |
| S9 | **Backup** | Daily encrypted off-site backups; restore tested regularly | FR-SEC-7 |
| S10 | **Retention and deletion** | Configurable retention per category (DATABASE_SCHEMA §7); anonymization of ended recipients' identity after the retention period; deletion jobs for photos and phone-side data; values confirmed by JCOA (P4) | FR-SEC-5 |
| S11 | **Approved integrations** | Geocoding, maps/tiles, routing, Google Sheets, identity provider and storage providers are used only after approval (§6) | ARCHITECTURE §9 |
| S12 | **Delivery photographs** | Off by default; enabled per program; capture only the delivered meal/doorstep where possible; EXIF/location stripped; private storage; short-lived signed URLs; short retention; visible only to coordinators | FR-MOB-5 |
| S13 | **Driver devices** | Only assigned runs; local data cleared after a short retention; remote revocation wipes local data | FR-MOB-8 |
| S14 | **Incident response** | §8 | DEVELOPMENT_PLAN M10.1 |

## 6. External services

| Service type | Allowed data (production) | Notes |
|---|---|---|
| Geocoder | Street address, city, state, ZIP (no name, phone, notes; unit only if required for match quality) | Prefer free/self-hosted options; commercial fallback for poor matches after approval |
| Routing (OSRM self-hosted by default) | Coordinates | Self-hosting keeps addresses on our servers; a commercial routing provider is permitted after approval, sending coordinates only |
| Map tiles | Tile coordinates | No personal information |
| Navigation hand-off (Google/Apple Maps on driver's phone) | Destination address or coordinates, driver-initiated | Same as a driver typing the address |
| Google Sheets / Workspace | Spreadsheet rows, including personal information, for **authorized import/export** | Coordinator's OAuth; minimal scopes; audited |
| Identity provider | Staff identity | — |
| Object storage, backups | Encrypted files | Provider contract reviewed |
| Email/SMS (future) | Minimal message content | Requires approval and policy update |
| **External AI services** (chat assistants, coding agents, AI APIs) | **No real personal information or sensitive operational data** unless JCOA has authorized that specific use with safeguards (contract terms that exclude training and limit retention, minimization, named purpose) | Applies to developers' tools too |

**Approval process:** a new integration (or new data sent to an existing one) needs: purpose, fields sent, provider terms/contract review, JCOA approval, an entry in the data-flow register (ARCHITECTURE §9), and a privacy test (TEST_CASES §7).

## 7. Development and testing rules

1. Use **synthetic or de-identified data by default**. Use real data only in production or an authorized restricted environment (§4).
2. **Never commit** real recipient or driver personal information to Git (code, fixtures, docs, screenshots, commit messages), and never put it in test fixtures, logs, issue trackers, chat channels or pull-request discussions.
3. **Do not transmit** real personal or sensitive operational data to **external AI services** without JCOA authorization and safeguards (§6).
4. Build and test production features that handle real data (imports of JCOA's layouts, encryption, exports with personal information, driver instructions) **using synthetic values in realistic formats**.
5. Real JCOA spreadsheet **layouts** (column headers, tab names, formats) are not personal information and may be used to build import mappings; their **contents** follow this policy.
6. Real data needed to diagnose a production problem is examined in production or an authorized restricted environment, not copied to laptops.
7. CI runs secret scanning and personal-information pattern checks on commits (TEST_CASES T-PRIV-08).

## 8. Accidental exposure

If real personal information is found where it should not be (a commit, a fixture, a log, an issue, an AI prompt):

1. Stop spreading it: don't copy, quote or forward it further.
2. Tell the project lead and JCOA's contact promptly.
3. Remove it: delete or redact the item; for Git, rewrite history only with the owner's agreement and treat any copy that reached a remote as exposed; rotate any exposed credentials.
4. Record what happened, what data, who could have seen it, and what was done. JCOA decides on any notification duties.

## 9. Behaviour of AI agents and contributors

Details in [AGENTS.md §2.1](AGENTS.md). In short:

| Situation | Expected behaviour |
|---|---|
| A task asks to build a feature that processes real data in production (import JCOA sheets, store driver phones, export with names) | **Proceed.** It is a legitimate requirement. Build it with the safeguards in §5 and test it with synthetic data |
| Real data is not needed for the task | Use synthetic data and continue |
| Someone pastes or commits what looks like real personal information | Flag it, don't repeat it, recommend removal (§8), and continue the work with synthetic data |
| A task requires looking at real data | Recommend a secure route: run the step in production or an authorized environment, use a de-identified extract, or have JCOA staff run a provided script; don't stop the whole task |
| A design choice would block a production capability for privacy reasons | Propose a design that keeps the capability and adds safeguards; ask the user if a trade-off is unavoidable |
| A new external service or new data to an existing one | Follow §6 approval; ask the user |

## 10. Legal and regulatory frameworks

**No specific regulatory or compliance framework is assumed.** Candidates JCOA should confirm or rule out (P2) include state laws on aging-services and personal-information confidentiality, Older Americans Act nutrition-program requirements and funder/grant conditions, state breach-notification law, and HIPAA only if JCOA is a covered entity or business associate. Until confirmed, this policy's safeguards are good practice, **not** a claim of compliance with any framework. When JCOA confirms its obligations, this policy is updated and any additional controls are added to the roadmap.

## 11. Open questions for JCOA (privacy)

| # | Question | Working assumption |
|---|---|---|
| P1 | Who is JCOA's privacy/data contact and approver for integrations, exports and authorized environments? | Program director until named |
| P2 | Which laws, contracts and funder requirements apply? (§10) | None assumed; safeguards in §5 applied |
| P3 | Is health-related information (diet, medical notes) stored, and should it be? | Only meal type codes and delivery-relevant notes |
| P4 | Retention periods per category (records, photos, ended recipients, audit, phone data) | Placeholders in DATABASE_SCHEMA §7 |
| P5 | Which personal fields may drivers see (full name, phone, notes)? Volunteers vs staff differences? | Name or label, address/unit, instructions; phone off by default |
| P6 | Are delivery photos wanted, and with what consent or notice to recipients? | Off by default |
| P7 | Which staff may export personal information, and in what formats? | Coordinators and administrators; audited |
| P8 | Approved hosting region/provider, and data-processing terms with providers (hosting, geocoder, storage) | US region; reviewed before go-live |
| P9 | May an authorized restricted environment be used for import rehearsal/UAT before go-live? | Yes, with written authorization |
| P10 | May AI tools be used with any real data (e.g. under an enterprise agreement), and which? | No, until authorized |
| P11 | Recipient consent/notice: how are recipients told how their data is used? | JCOA's existing intake notice covers it; to confirm |
| P12 | Incident notification responsibilities and contacts | JCOA decides; we report promptly |

## 12. Change control

Changes to this policy are made by pull request, reviewed by the project lead, and approved by JCOA's contact (P1) when they affect what data is processed or shared. Other documents link here rather than restating rules.
