---
name: leave-management-qa
description: Test leave calculations, balances, request lifecycle, permissions, and synchronization for this Leave Management System.
---

# Leave Management QA
Use explicit organization, timezone, work calendar, holiday set, employee, entitlement period/grant, policy version, and status fixtures. Server-side calculations are authoritative. All behavior below is future application validation, not a claim of current runtime behavior.

## Calendar, duration, and notice checks
- PASS: organization-configured workdays drive calculations. Default Monday-Friday; Saturday/Sunday non-working unless organization configuration changes them. Employee-specific schedules are out of scope initially.
- PASS: only that organization's applicable public holidays are excluded. Test year/organization scope, multiple holidays, endpoints, and another organization's holiday isolation.
- Inclusive weekdays count once; weekday same-day = 1; weekend/holiday-only = 0. Zero-duration request disposition and missing-calendar fallback remain unresolved; mark those assertions blocked.
- Reversed ranges fail; server recalculates duration; no half-days or cross-year requests initially.
- Default notice is 2 working days: exclude submission day and Saturday/Sunday unconditionally, even if weekend work is configured for leave duration. Also exclude configured non-working weekdays/public holidays. Friday submitted with no holidays: Monday is day 1 and Tuesday day 2, so leave normally starts Wednesday or later. Test exact threshold and per-type exceptions.

## Request snapshot and lifecycle
- New request captures policy/work-calendar version, timezone, applicable holidays/rules, and duration result.
- Later configuration changes affect new requests but do not silently rewrite submitted requests. Deliberate correction must preserve old/new basis/result, actor, reason, and linked ledger correction.
- Proposed overlap policy remains pending owner confirmation: pending/approved block inclusive intersecting dates; rejected/cancelled do not. Test same, contained, partial, adjacent, and concurrent requests.
- Cancellation actor/time/history and future reversal linkage must be recorded; cancellation authority/window and post-approval balance policy remain unresolved.

## Grants, balances, approvals, and adjustments
- Employee/type/period grant amount and its approved source/evidence must be auditable. Test wrong employee/type/org/period, period boundaries, duplicate grants, and grant authority only after owner decision.
- Balance is ledger-derived: grants + authorized HR adjustments + any future authorized reversal credits − approved leave debits. Pending/rejected leave do not debit.
- HR can make manual balance adjustments; require employee/type/period where applicable, signed amount, reason, actor, timestamp, and audit linkage. FAIL silent mutable remaining-balance edits.
- Approval/debit is atomic and exactly once under retries/concurrent processing. Idempotency event identity prevents duplicate entries.
- Ledger, approval, cancellation, correction, and audit history are append-only; reversal references original debit. Do not decide reversal policy.

## Roles and authorization
- Test Employee, HR, Administrator, and Super Administrator capability/scope matrix.
- Employee A denied Employee B's profile, balance, requests, status, attachments, and history despite guessed IDs.
- HR sees pending/approved/rejected requests, balances/history only within explicit assigned organization/unit/department scope; missing/ambiguous mappings fail closed. Reports/calendar/dashboard, if included, preserve scope.
- Admin configuration authority does not grant approval or universal employee visibility. Super Administrator elevation does not bypass explicit scope or audit controls.
- Cross-tenant relation/API attempts fail. Mass assignment of owner, org, duration, role, approval, grant, or ledger fields is rejected.

## Administration, attachments, and synchronization
- Test leave-type create/edit/disable, per-type notice, attachment requirement configuration, work calendar, holidays, organization settings, approval and sync configuration permissions.
- Files use size/type/content controls, private storage, authorized downloads, scan state, configurable retention, and auditable access. Retention means storage/access duration of supporting documents, not leave duration; period TBD.
- Sync covers new/changed/inactive, duplicate IDs, nullable fields, malformed IDs, schema mismatch, connection/auth failure, incomplete pages/scope, retries, rollback, read-only behavior, and history preservation.

## Evidence and regression
Run deterministic unit, DB integration, API authorization, and concurrency tests applicable to the implementation. Record commands/results and limits. Not run = NOT VALIDATED, never PASS. Accessibility: keyboard-only flows, focus, labels, announced errors/status, focus management, contrast, and zoom/reflow.

## Three-agent handoff
- **Agent 1 — Lead Developer/Architect:** use this skill while designing/implementing calculation, notice, request lifecycle, grant/ledger, approval, adjustment, scope, and sync behavior.
- **Agent 2 — Independent Reviewer/Adversarial QA:** challenge boundary dates, policy snapshots, grant/debit duplication, race conditions, unauthorized HR/admin access, cancellation assumptions, stale sync, accessibility, and history loss.
- **Agent 3 — Tester/Validation Gate:** execute deterministic unit/integration/API/security/concurrency/regression tests with fixtures; verify migrations/startup as applicable; provide exact evidence and PASS/FAIL. Do not label planned tests as passed.
