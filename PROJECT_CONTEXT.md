# Project Context

## Objective
Build a reusable Employee Leave Management System, initially for one organization, with a design that can support additional organizations without rewriting the core. Preferred stack: Django REST Framework, PostgreSQL, and Next.js/TypeScript, subject to project-owner confirmation and later implementation planning.

## Current phase
**Phase 3A — Architecture, project foundation, and database design.** This correction pass updates documentation only. No application code, migrations, runtime tables, API, frontend, executable tests, or production ZKBio access are in scope.

## Recorded owner decisions and baseline
- ZKBio is read-only and authoritative for explicitly selected employee/organization attributes; this application owns leave and application data.
- Initial ZKBio engines: PostgreSQL, MySQL, Microsoft SQL Server. Oracle is deferred. Actual physical schema and selected source fields remain deferred until the user provides relevant installed-version documentation/actual schema or explicitly authorizes a later controlled discovery phase.
- Employee ID is required. Optional employee-template values remain nullable and must not be fabricated.
- Pending leave does not reduce balance. Approved leave and authorized adjustments feed an auditable balance ledger.
- HR is authorized to make manual leave-balance adjustments. Each adjustment records actor, timestamp, employee, leave type, period where applicable, signed amount, reason, and audit linkage; it must not overwrite a remaining-balance field.
- Initial default workweek is Monday-Friday; Saturday/Sunday are non-working unless configured otherwise at organization level. Configured organization public holidays are excluded. No employee-specific schedules, half-days, or cross-year requests in the initial rules.
- Organization timezone for initial deployment: `Africa/Lagos` (UTC+1). Store instants in UTC; use an organization IANA timezone for local-day policy calculations/display so other countries can be supported.
- Proposed normal workflow is Employee → HR → approve/reject. Administrator and Super Administrator are system-management roles, not implicit approvers. Elevated roles gain employee visibility only through explicit scope/authority.
- Proposed overlap rule: pending/approved requests block intersecting dates; rejected/cancelled do not. Owner confirmation is still required.
- Default notice is **2 working days**. Submission day is excluded; Saturday/Sunday never count, even if the organization later configures weekend work for leave-duration calculations. Configured non-working weekdays/public holidays do not count. Per-leave-type exceptions may apply. This default is recorded for the initial policy; type-specific values remain configurable.
- Leave types, policies, grants, holidays, work calendars, and organization settings are configurable; no universal legal entitlement values or position/category/tenure rules are assumed.
- Submitted requests retain their applicable policy and calculation basis. Later policy/calendar changes apply to new requests; changing an existing request requires an explicitly authorized, auditable correction.

## Historical context
MTECH-ERP Access is a reference for prior business concepts only. The supplied employee template lists logical fields; it does not prove ZKBio physical table names, columns, keys, or relationships. “Area” is not assumed to mean branch.

## Decisions still TBD / owner decisions
1. Actual ZKBio physical schema, physical field/table selection, and verified data types/relationships.
2. Meaning of Area and the confirmed organizational hierarchy; Department/Area relationship.
3. Detailed HR data scope, scope inheritance, and approval authority within that scope.
4. ZKBio synchronization frequency, freshness thresholds, stale-data actions, and production operational/retry model.
5. Entitlement period/reset, accrual, carryover, and exact grant authority/evidence. HR adjustment authorization is confirmed; grant authority is not.
6. Cancellation authority, timing/window, eligible states, approval requirements, and post-approval reversal policy.
7. Authentication and deployment details.
8. Attachment retention policy. Retention means how long uploaded supporting documents linked to leave requests are stored and accessible, not the leave duration. Period remains TBD.
9. Zero-working-day request behavior and missing-holiday-calendar behavior.
10. Detailed overlap rule approval.
11. Exact organization setting effective-date and policy-version governance beyond the submitted-request snapshot rule.

## Decision notes
| Decision | Why it matters | Options | Current treatment |
|---|---|---|---|
| Area/hierarchy | Incorrect mapping can expose data or misroute reports. | Preserve source unit IDs; map verified Area semantics; keep units opaque until verified. | Preserve IDs/labels, do not infer branch or hierarchy. Confirm with owner/source evidence. |
| Sync freshness | Stale employee scope/status can affect access and requests. | Continue all local operations; restrict selected actions; pause submissions after a threshold. | Show last success/stale state and preserve last-good data; threshold/actions remain TBD. |
| Entitlement grants | Organization/type totals alone cannot determine an employee balance. | Explicit employee/type/period grants; approved import source; future accrual rules. | Model explicit auditable grants; accrual/reset/carryover and grant authority details remain TBD. |
| Cancellation | A cancelled approved request may need a linked debit reversal. | Restrict cancellation; permit HR decision; define time window/credit rules. | Model immutable events and reversal linkage; all cancellation authority/timing/reversal policy remains TBD. |
| HR scope | Overbroad scope exposes employee records. | Organization, unit/department, or explicit assigned population. | Explicit least-privilege scope; fail closed if hierarchy is absent/ambiguous. Detailed scope TBD. |
| Zero-day request | Weekend/holiday-only dates calculate to zero. | Reject; accept as zero duration. | Keep behavior TBD; no implementation choice. |
| Attachment retention | Retention controls how long supporting files remain stored/accessible. | Organization retention period and deletion/archive rules. | Support configurable policy; actual period TBD. |

## Assumptions and risks
- Organization is the tenant boundary. Database integrity must enforce same-organization relationships; authorization/isolation mechanism must also be selected and verified before implementation.
- Stable source identity includes source-instance namespace. If source employee ID changes, do not auto-merge; preserve history and require approved relinking.
- Overlap checks require transaction/locking protection; read-then-write alone is race-prone.
- Source schema, Area semantics, stale-data use, and detailed employment lifecycle remain unknown.

## Status
The repository has no application source, migrations, or executable tests. Phase 3A design corrections are documented; runtime validation is **NOT VALIDATED**. No production database connection was made.
