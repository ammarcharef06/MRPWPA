# MRPWPA — Public Works & Roadworks Procurement Prototype (`v0.23`)

**MRPWPA** (`roadworks_proto` schema, version `v0.23`) is a database-enforced prototype for managing public works and roadworks procurement procedures, contract execution, quality assurance, and financial billing. Built on **PostgreSQL 19** and **PostGIS 3.7.0**, it enforces domain invariants, workflow state machines, role-based access control (RBAC), separation of duties (SoD), and financial/temporal calculations directly inside the database layer via constraints, triggers, and PL/pgSQL functions.

---

## 1. Repository Structure

| File | Purpose |
| :--- | :--- |
| `README.md` | Architectural documentation, OIDC HTTP API specification, setup instructions, test execution guide, and prototype boundaries. |
| `schema.sql` | PostgreSQL/PostGIS DDL and PL/pgSQL triggers/functions defining the `roadworks_proto` schema and all enforced business rules. |
| `prototype.test.mjs` | Automated integration and invariant test suite (`node:test`) running against in-process PostgreSQL/PostGIS via `@electric-sql/pglite`. |

---

## 2. Core Functional Architecture (`roadworks_proto`)

### 2.1 Identity, RBAC & Separation of Duties (SoD)
* **OIDC Identity Mapping (`user_account`):** Binds external OIDC subject identifiers to internal system accounts.
* **Contract-Scoped Roles (`user_role_assignment`):** Assigns granular operational roles per contract, including `SYSTEM_ADMIN`, `FIELD_ENGINEER`, `LAB_TECHNICIAN`, `QUALITY_MANAGER`, `QUALITY_NC_VERIFIER`, `PROJECT_MANAGER`, and `ACCOUNTANT`.
* **Time-Bounded Conflict Matrix (`role_conflict`):** Prevents a single user from holding incompatible roles simultaneously on the same contract (e.g., separating field measurement, laboratory testing, quality approval, and accounting).
* **Last-Admin Protection:** Atomically blocks deactivation or role revocation of the last active `SYSTEM_ADMIN`.
* **Immutable Audit Trail (`identity_admin_audit_event`):** Records all user provisioning and role assignment changes in an append-only audit log.

### 2.2 Event Sourcing & Projection Freshness
* **Ordered Event Stream (`aggregate_root`, `domain_event`):** Enforces monotonic per-aggregate sequence numbers and deduplicates retries via `idempotency_key`.
* **Read-Model Tracking (`state_projection_freshness`):** Tracks projection lag and synchronization watermarks across downstream views.

### 2.3 Legal Sources & Immutable Document Workflow
* **Temporal Regulatory Versioning (`legal_source_version`):** Prevents overlapping validity intervals for legal and regulatory reference texts.
* **Document Lifecycle (`DRAFT -> SUBMITTED -> APPROVED | REJECTED`):** Locks approved or rejected document revisions against mutation and requires approved supporting documents before critical domain state transitions can occur.

### 2.4 Procurement & Contract Execution Lifecycle
* **Procurement Procedures (`procurement_procedure`):** Enforces valid transitions across publication, bid opening, technical/financial evaluation, provisional/final award, contracting, or cancellation.
* **Contracts & Service Orders (`contract`):** Tracks contract notification, administrative service orders (`START`, `STOP`, `RESUME`), suspension periods, termination, and final closeout.

### 2.5 Deadlines, Calendars & Recurring Obligations
* **Calendar-Aware Calculation (`calculate_deadline`):** Computes due dates using explicit timezones, unit types (calendar days, working days, weeks, months, years), end-of-month policies, and versioned holiday calendars (`deadline_calendar_version`).
* **Suspensions & Extensions (`calculate_final_deadline`):** Adjusts contractual deadlines dynamically for approved stoppages and time extensions.
* **Periodic Obligations (`recurring_obligation_rule`):** Generates and evaluates recurring compliance or reporting milestones.

### 2.6 BOQ, Measurements & Laboratory Chain of Custody
* **Quantities & Pricing (`boq_item`, `price_version`, `measurement_line`):** Links site measurements to versioned Bill of Quantities unit prices.
* **Laboratory Chain of Custody:** Requires complete end-to-end traceability—field sampling, dispatch, laboratory receipt with a verified `INTACT` seal, test result recording, and independent technical approval—before any measured quantity can be accepted.
* **Non-Conformance Management (`non_conformance`):** Automatically opens a non-conformance record upon approved test failure and prevents closure until an independent re-test passes.

### 2.7 Financial Statements, Taxes & Decimal Rounding
* **Interim & Final Billing (`financial_statement`, `statement_composition`):** Aggregates work progress statements while preventing cyclic statement composition graphs and blocking billed quantities from exceeding accepted quantities.
* **Tax Engine & Currency Rounding (`round_currency_amount`):** Supports `ADD_ON_BASE`, `INCLUDED_IN_GROSS`, `WITHHOLD_FROM_EXPLICIT_BASE`, and tax-exempt configurations with deterministic decimal rounding.

### 2.8 Guarantees, Stoppages, Subcontracting & Privacy (DSR)
* Enforces rules for contractual securities/guarantees, work stoppage justifications, subcontracting thresholds/approvals, and Data Subject Request (DSR) compliance workflows.

---

## 3. HTTP API & OIDC Security

The HTTP API layer acts as a thin, stateless boundary over `roadworks_proto`:
* **JWT Verification:** Validates `Bearer` tokens against an OIDC provider's **JWKS** endpoint, supporting asymmetric `RS256`, `PS256`, and `ES256` signatures.
* **Context Propagation:** Passes authenticated actor identity into database transactions so triggers enforce RBAC, SoD, and audit logging natively.
* **Administrative Endpoints:** Exposes controlled routes for account registration, contract role assignment/revocation, and audit log inspection.

---

## 4. Setup & Verification

### 4.1 In-Process Verification (`PGlite`)
Run the 12-scenario integration and invariant test suite using Node.js (`node:test`) and `@electric-sql/pglite` (with the PostGIS bundle enabled):

```bash
npm install
node --test prototype.test.mjs
```

The test suite verifies constraint rejections, SoD conflict enforcement, last-admin safeguards, laboratory seal and re-test workflows, deadline suspension math, statement cycle prevention, and decimal tax rounding.

### 4.2 Native PostgreSQL 19 / PostGIS 3.7.0 Deployment
To deploy the schema onto a native PostgreSQL instance:

```bash
psql -v ON_ERROR_STOP=1 -U postgres -d mrpwpa_db -f schema.sql
```

Ensure the database user has privileges to create the `postgis` extension and the `roadworks_proto` schema.

---

## 5. Current Prototype Boundaries

* **Schema Snapshot Completeness:** In the current `v0.23` artifact snapshot, `schema.sql` truncates inside `validate_payment_line_tax_calculation()`. Restoring the remaining tax/rounding triggers along with the securities, stoppages, subcontracting, and DSR DDL blocks is required before executing the full 12-scenario `prototype.test.mjs` suite end-to-end.
* **Prototype Scope:** External document binary storage (object store), asynchronous notification dispatchers, and full frontend UI clients sit outside the database core boundary.