# Test and Validation Plan

No executable application or tests exist in Phase 3A. Everything below is future coverage for implementation against isolated fixtures/test databases; only documentation consistency, whitespace, and secret scans are runnable now. A test not run is NOT VALIDATED, not PASS.

## Unit tests: work calendar, notice, and duration
- Organization work-calendar weekday configuration is honored by server calculations; initial default is Monday-Friday, but organization changes are reflected for new requests.
- Saturday/Sunday are non-working by default; a configured non-working weekday and configured working weekend behave according to that organization's calendar. No employee-specific schedules initially.
- Public holidays are scoped to organization and date/year; another organization's holiday cannot affect calculation. Cover one/multiple holidays, start/end boundaries, year boundaries, missing calendar policy (blocked until decided), and duplicate dates.
- Inclusive weekday count, weekday same-day = 1, weekend/holiday-only = 0; zero-duration request acceptance/rejection remains blocked until owner decision.
- No half-days or cross-year requests initially. Reversed date range fails; backend recalculates rather than trusting client duration.
- Friday submitted, weekends excluded, no holidays: Monday day 1, Tuesday day 2, so leave normally starts Wednesday or later. Saturdays/Sundays never count for notice, even if weekend work is configured for leave duration. Submission day and configured non-working weekdays/public holidays are excluded. Test threshold, just-before/after, each leave-type exception, and per-type configured notice.

## Unit/integration tests: request policy snapshots and roles
- Submission stores the selected policy version, work-calendar version, organization timezone, applicable holiday dates/rule version, and calculated duration.
- Editing policy/calendar affects new requests but does not silently mutate submitted request basis/result.
- Explicit authorized correction records actor, reason, old/new basis and result, and any linked ledger correction; unauthorized or unlogged recalculation fails.
- Exercise capability/scope matrix for **Employee, HR, Administrator, Super Administrator**. Elevated system roles do not imply approver authority or universal employee visibility.
- Employee sees only own balance, requests, leave history, and status. HR sees employees only in permitted scope and can view pending/approved/rejected requests, balances, and history within that scope.
- HR reporting/calendar/dashboard data, if included in release scope, remains within the same authorized scope.
- Administrator may perform permitted organization configuration but cannot approve by virtue of admin role. Super Administrator restrictions and any explicit elevated scope are tested and audited.

## Leave types, attachments, and company administration
- Leave type create/edit/disable lifecycle; existing historical requests retain their type snapshot/reference and are not deleted or reinterpreted when type is disabled.
- Per-leave-type notice rules and document/attachment requirements are enforced server-side; attachments remain optional unless an approved type policy requires them.
- Admin permissions cover organization settings, workdays, public holidays, leave types/policies, notice/approval configuration where applicable, and sync configuration, without implicit leave decision or global employee access.
- Attachment security: size/type/content validation, private storage, unauthorized download denial, scanning state, audit trail, and configurable retention handling. Verify that retention describes stored supporting files; duration policy remains TBD.

## Balance grants, approvals, adjustments, cancellation, and audit
- Employee entitlement grant is scoped to employee/type/period and has approved source/evidence, actor/time where available, and audit linkage. Test multiple authorized grants only under explicit identity rules.
- Grant period boundaries; prevent cross-organization, wrong employee/type, or wrong-period grants. Reset/accrual/carryover behavior remains blocked until policy decision.
- Balance equals signed grant credits + authorized HR adjustments + future authorized reversal credits − approved leave debits. Pending/rejected leave never debits. HR adjustment requires employee/type/period where applicable, amount, reason, actor, timestamp, and audit linkage; no direct mutable remaining-balance overwrite.
- Approval/debit is atomic and exactly once under retries/concurrent duplicate commands. Unique idempotency/event identity prevents duplicate approval decisions/debits.
- Approval, rejection, adjustment, cancellation, correction, and reversal events are append-only/immutable to ordinary flows; audit reads are scoped and audit records cannot be edited by ordinary actors.
- Cancellation actor/time/event remains representable. A future reversal links to the original debit. Do not assert cancellation authority/window/reversal policy until owner decides.
- Policy/calendar edits after submission do not silently change balance debit; deliberate correction is traceable to its original calculation basis.

## Overlap and concurrency
- Proposed rule pending owner confirmation: pending/approved block inclusive intersecting ranges; rejected/cancelled do not. Test identical, containment, partial intersection, adjacent dates, and the March 10–14 / March 12–15 example.
- Two simultaneous requests cannot both commit a conflicting blocking status. Verify database transaction/locking or exclusion strategy under real PostgreSQL behavior and all status transitions.

## ZKBio adapter/synchronization tests
- PostgreSQL, MySQL, and SQL Server adapters against isolated controlled fixture databases: connectivity, catalog discovery, approved mappings, quoting, parameterized values, types, pagination, snapshot behavior, and read-only grants. Never use production credentials in fixtures.
- Initial/new employee, changed fields, inactive/missing employee, optional/missing values, malformed required ID, duplicate IDs, source ID change/relink, and preservation of leave history.
- Repeated sync is idempotent; only owner-approved synchronized fields update; absent optional values are never fabricated.
- Connection/auth/permission/schema errors, partial read, failed page/partition, truncation, changed filters/mapping, local transaction rollback, retry, and recovery preserve last-good state.
- Deactivation remains disabled if population/source scope or mapping/filter scope changes unexpectedly, any page/partition is missing, extraction is partial/filtered/truncated, or reconciliation evidence is absent/ambiguous.
- Verify ZKBio account can read required metadata/data but cannot write; no test attempts a source mutation. Verify sync never issues writes and secrets do not appear in logs/config exports.
- Freshness/status reporting shows last successful sync and failure/stale state. Allowed actions at stale thresholds remain policy-blocked until owner decision.

## API authorization and security tests
- Unauthenticated access denied; IDOR tests substitute request/employee/attachment/organization IDs.
- Employee cannot view another person's data or submit approvals/adjustments. HR cannot exceed organization/unit/department assignment. Missing/ambiguous hierarchy fails closed.
- Cross-tenant foreign-key attempts fail at database integrity boundary as well as API authorization boundary.
- Mass assignment of owner, organization, role, duration, decision, grant, or ledger fields is rejected/ignored safely.
- SQL injection, XSS, CSRF/session controls, error redaction, rate limits, upload attacks, secret leakage, source read-only, and audit authorization/immutability are tested.

## Phase gates
For implementation, run focused unit tests, integration tests on supported fixture engines, API/security tests, concurrency tests, migration checks, and startup checks. Agent 2 independently challenges assumptions and unsafe behavior; Agent 3 executes deterministic validation and returns PASS/FAIL with evidence. A documentation-only phase may pass documentation checks, but this does not imply runtime validation.
