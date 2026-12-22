# Proposed Architecture

## Shape
Use a modular monolith: Django/DRF API and domain backend, PostgreSQL application database, and Next.js/TypeScript client. Hosting, authentication provider, scheduling, and deployment topology remain open. Do not split adapters into services or add queues/event buses absent demonstrated need.

```text
Browser (Next.js) -- authenticated HTTPS --> Django/DRF
                                                |-- Authentication, role/scope authorization
                                                |-- Leave domain, work calendar, audit, reports
                                                |-- Sync orchestration
                                                |     |-- PostgreSQL adapter
                                                |     |-- MySQL adapter
                                                |     `-- SQL Server adapter
                                                |              `-- ZKBio (read-only)
                                                `-- PostgreSQL application database
```

## Responsibilities and data flow
- **Web client:** forms and presentation; never authoritative for duration, balance, approval, or access.
- **API/domain:** validates commands, calculates working days from the request's organization work-calendar/timezone/policy snapshot, authorizes every object, and coordinates atomic operations.
- **Application database:** owns users/role assignments/scopes, organization settings, work calendars/holidays, entitlement grants, balances/ledger, leave records, sync state, and audit history.
- **ZKBio adapters:** isolate engine-specific drivers, metadata/catalog discovery, identifier quoting, and reads; emit normalized employee/organization records without leaking physical rows into domain logic. Sync may populate an employee’s nullable local Department and OrganizationalUnit links only from verified source mappings, with each linked record constrained to the employee’s organization. Missing or ambiguous mappings leave the corresponding link unset; no Department-to-Area relationship is inferred.
- **Sync service:** stages and validates complete snapshots; upserts only approved synchronized fields; preserves leave history; records run status; and deactivates missing employees only when stable approved scope and complete extraction/reconciliation evidence are verified.
- **Balance service:** computes available balance from employee entitlement grants, approved leave debits, HR adjustments, and any future authorized reversal events. Pending/rejected requests do not debit.

Flow: an authorized sync uses a discovered/approved mapping; normalized records are validated; a local transaction applies idempotent updates. A leave request stores its calculation basis at submission. Later policy/calendar changes affect new requests; any deliberate correction of an existing request is an auditable event recording old/new basis and result.

## Roles, authority, and scope
Required roles are **Employee**, **HR**, **Administrator**, and **Super Administrator**. A role assignment does not itself grant data scope or approval authority. Employees see own leave data. HR is the normal/final approver within explicit scope and is authorized for audited balance adjustments. Administrator and Super Administrator manage system/organization configuration; neither becomes an approver nor receives universal employee visibility by default. Detailed role capabilities and HR scope/inheritance remain owner decisions. Enforce all checks in the backend.

## Organization configuration and calculation boundary
The Organization owns an effective work calendar, its configured working weekdays, public holidays, and IANA timezone. The initial defaults are Monday-Friday working, Saturday/Sunday non-working, and `Africa/Lagos` timezone. The calculation domain loads the calendar, timezone, applicable policy, and holidays for the request, then persists that basis and result. Do not add employee-specific schedules in the initial design.

Administrators may configure organization settings, work calendars/holidays, leave types/policies/notice and attachment requirements, organization/type/period entitlement policy, approval configuration where applicable, scoped access, and ZKBio sync settings. Employee-grant assignment authority remains TBD; HR adjustment authority is explicit and auditable. Secret values remain in deployment secret management; the database may store a secret reference, never a password/token.

## Security boundaries
- Browser is untrusted. Validate input and enforce object, role, organization, and HR scope on the server.
- Organization-scoped composite relational constraints prevent tenant-owned records referencing other tenants. Select/verify PostgreSQL enforcement before migrations.
- ZKBio credentials are server-side secrets, separate from application DB credentials; the source account is read-only and minimal.
- Optional attachments require private storage, authorization on each download, file type/size/content controls, scanning strategy, configurable retention, and auditability. Retention refers to stored supporting documents, not leave duration; period remains TBD.
- Logs use correlation IDs and redacted errors; exclude credentials/tokens and unnecessary personal data.
- HR scope uses the employee’s explicitly linked Department and/or OrganizationalUnit within the same organization and fails closed when a required link or mapping is missing or ambiguous. Do not infer a Department-to-Area hierarchy or broaden access.

## Consistency and concurrency
Leave submission, approval, grant, adjustment, and balance-ledger writes require atomic transactions. Use unique idempotency/event identities so retries cannot duplicate decisions or debits. Serialize competing overlapping requests per employee; a read-then-write check alone is unsafe. Select and verify PostgreSQL constraints/locking against status transitions and proposed overlap policy before implementation. Sync status distinguishes last success from failures, exposes stale state, and preserves last-good data; freshness threshold and permitted stale actions remain owner decisions.

## Not in this phase
No application code, API, migrations, production connection, deployment, or workflow engine is being created.
