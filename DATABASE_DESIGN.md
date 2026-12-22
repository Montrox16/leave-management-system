# Proposed Application Database Design

This is a logical PostgreSQL design proposal, not a migration or deployed schema. The actual ZKBio physical schema remains unknown and deferred; no physical names or relationships are inferred.

## Logical entities and relationships

- **Organization:** tenant boundary; initial timezone is `Africa/Lagos` (IANA name). Store timestamps in UTC and use the configured organization timezone for local policy/date boundaries. The model permits other IANA zones later.
- **OrganizationSettings:** typed company-level settings such as display/legal name, timezone, and configuration references. Avoid putting credentials or secret values here.
- **OrganizationWorkCalendar:** organization-owned calendar with effective period and configured working weekdays. Initial default Monday-Friday; Saturday/Sunday non-working unless the organization configures otherwise. No employee-specific schedules initially.
- **WorkCalendarDay:** weekday membership for a calendar; unique per calendar/weekday. A leave calculation loads the applicable organization calendar and subtracts configured `PublicHoliday` dates for the organization's local date range.
- **PublicHoliday:** organization, date, label, optional calendar/year reference. Public holidays are configurable by organization and date/year; unique organization/date unless multiple observances are explicitly required.
- **OrganizationalUnit:** opaque, source-linked organization node/area with source ID and label. Do not call it a branch or assign hierarchy semantics until verified.
- **Department:** source-linked department with ID/code and display name. Relationship to unit is optional until the installed ZKBio hierarchy is verified; never infer Department/Area membership.
- **Employee:** organization-scoped local leave subject. Stable identity is source instance + source employee ID. Optional synchronized fields are nullable. Employee has nullable relationships to a Department and an OrganizationalUnit; each relationship must reference a record from the same organization using organization-scoped composite foreign keys. These links may remain null when source values are missing or not mapped. Preserve source IDs, employee history, and local leave records when synchronized fields change or the employee becomes inactive. The Area meaning and any Department-to-Area hierarchy remain unresolved; do not infer a relationship between them.
- **User:** authentication identity; provider and lifecycle are TBD.
- **RoleAssignment:** an explicit named role assigned to a user, separately linked to explicit organization/unit/department scope and approval authority. Roles are not scopes.
- **LeaveType:** organization-owned, configurable, editable, and disableable; examples remain nonbinding. Includes optional per-type notice/document requirements. No statutory defaults.
- **LeavePolicy:** organization/type/effective period configuration for notice, approval route, calculation behavior, and other approved rules. Policy versioning/effective precedence must be explicit and non-overlapping before migrations.
- **EmployeeEntitlementGrant:** explicit employee + leave type + entitlement period grant with amount, effective dates, organization-consistent links, grant source/evidence, actor/time where known, and audit linkage. This is the employee allocation needed by a per-person balance. Grant authority/evidence details remain owner decisions except HR adjustment authority.
- **LeaveRequest:** organization, employee, type, inclusive start/end dates, reason, authoritative calculated duration, status, submitter/time, and a preserved policy/calculation basis snapshot. No half-day or cross-year request in initial rules.
- **ApprovalDecision:** immutable HR decision event, actor/time, request, outcome, comment and idempotency key. Standard final approver is HR. A unique command/event identity prevents duplicate approval processing.
- **RequestLifecycleEvent:** immutable submission/status/cancellation/correction events linked to the original request, actor, timestamp, reason, prior/new state, and unique idempotency key. Cancellation is representable without deciding who may cancel or when.
- **BalanceLedgerEntry:** immutable signed balance event scoped to organization, employee, leave type, and entitlement period. Event types include grant credit, approved/consumed leave debit, HR adjustment, and (if later authorized) reversal credit. Link to the corresponding grant, approval/request, adjustment, or original ledger debit being reversed. A unique idempotency key and unique approval-debit identity prevent duplicate processing. No mutable `remaining_balance` is the source of truth.
- **LeaveAdjustment:** HR adjustment command/record with actor, timestamp, employee, leave type, period where applicable, signed amount, reason, audit linkage, and a corresponding ledger entry. HR is authorized to create adjustments; adjustments never silently overwrite a balance.
- **Attachment:** optional private supporting file linked to a request. Track uploader, private object key, safe file metadata, size/checksum, validation/scan state, and retention-policy reference. “Retention” is how long supporting documents are stored and accessible, not leave duration; retention period/policy is TBD.
- **AuditLog:** append-oriented record of actor, action, subject/event, timestamp, correlation ID, and minimized before/after data. Approval, adjustment, cancellation, reversal, and deliberate recalculation must be attributable and access controlled.
- **ZKBioSyncConfiguration:** non-secret source-instance/engine selection, approved mapping version and population/filter scope, sync settings, and secret-manager reference. Credential values must be held by deployment secret management, never plaintext application DB fields.
- **SyncRun:** source instance, mapping/scope version, start/end, status/counts, completion/reconciliation evidence, and redacted failure category. Failed runs preserve the last known valid employee snapshot.

## Logical mapping of the supplied employee template

This mapping uses application concepts only; it does not assert upstream physical identifiers or schema.

| Supplied logical field | Local logical attribute | Nullability/notes |
|---|---|---|
| Employee ID | `Employee.source_employee_id` | Required stable identifier, unique within organization + source instance. |
| First Name | `Employee.first_name` | Nullable synchronized attribute. |
| Last Name | `Employee.last_name` | Nullable synchronized attribute. |
| Department Code | `Department.source_department_id_or_code` | Nullable source identifier; exact meaning/type verified during authorized schema discovery. |
| Department Name | `Department.display_name` | Nullable synchronized label. |
| Area Code | `OrganizationalUnit.source_unit_id_or_code` | Nullable; semantics remain unconfirmed. |
| Area Name | `OrganizationalUnit.display_name` | Nullable; do not label as branch without evidence. |
| Hired Date | `Employee.hired_date` | Nullable date; format/type verified from installed source. |
| Gender | `Employee.gender_source_value` | Nullable; preserve approved source value; normalization policy TBD. |
| Email | `Employee.email` | Nullable; validate locally, do not fabricate. |
| Device Privilege | `Employee.device_privilege_source_value` | Nullable; synchronize only if owner approves this field as necessary. |

## Balance calculation and history

For an employee, leave type, and entitlement period, available balance is the signed sum of immutable ledger entries: grant credits + authorized HR adjustments + any future authorized reversal credits − approved/consumed leave debits. Pending and rejected requests produce no debit. Cancellation before approval produces no debit; reversal after approval is representable by a new positive ledger event referencing the original debit, but whether/when/how to reverse remains TBD. Every grant/adjustment/debit/reversal is linked to its source event and audit record. Do not edit past entries to fix a balance; append an authorized correcting event.

The grant amount, approval decision, and ledger event must be written atomically. Approval processing uses a unique idempotency key/decision identity so retries cannot create a second debit. A repeated external/API command with the same idempotency key returns the prior outcome. Define uniqueness scope and transaction behavior before implementation.

## Request calculation and policy snapshot

At submission, retain the applicable policy version, organization work-calendar version, timezone, public-holiday dates used, calculation-rule version, and resulting duration. Later policy/calendar edits apply to new requests and do not silently rewrite submitted requests. A deliberate existing-request correction is an immutable event recording actor, reason, old basis/result, new basis/result, and any linked balance correction. Detailed permissible correction scenarios remain TBD.

Notice default is **2 working days**: exclude submission date and Saturday/Sunday unconditionally; also exclude configured non-working weekdays and public holidays. Count subsequent eligible Monday-Friday days. This notice counting rule is separate from leave-duration calendars that may later configure work weekends. Per-leave-type exceptions may apply. The Friday example counts Monday as day one and Tuesday as day two, so leave normally starts Wednesday or later.

## Role model and administration

Required roles:

- **Employee:** own profile/leave visibility and employee request actions within policy.
- **HR:** permitted-scope employee/leave visibility and normal/final approval; HR is authorized for audited manual balance adjustments.
- **Administrator:** organization/system configuration. Does not automatically approve leave or see every employee.
- **Super Administrator:** elevated system administration. Does not automatically approve leave or gain universal employee visibility.

Role assignment, data scope, and approval authority are separate relations/policies. Exact capabilities and HR scope/inheritance remain owner decisions. Elevated roles only receive data access from explicit scoped authority.

Administrators may configure organization settings, work calendars/holidays, leave types/policies/notice and attachment requirements, organization/type/period entitlement configuration, approval configuration where applicable, scoped access, and ZKBio sync settings. Assignment authority for employee grants remains TBD; HR-adjustment authority is separately recorded. Admin powers over employee leave decisions are not implied. ZKBio secrets are references to secret management, never plaintext database values.

## Tenant integrity and constraints required before migrations

Use organization-scoped composite identity for every tenant-owned row. Each tenant-owned table carries `organization_id` and has a unique key `(organization_id, id)`; every relationship to another tenant-owned record uses a composite foreign key `(organization_id, referenced_id)` to that record's `(organization_id, id)`. Apply this to employee/request/type/policy/grant/ledger/adjustment/holiday/calendar/attachment/approval/audit/sync and scoped role relationships. A plain foreign key on `id` alone is insufficient for tenant consistency. The selected PostgreSQL enforcement must be demonstrated by migration/schema review and cross-tenant negative tests before implementation is considered validated.

Additional logical constraints/indexes:

- Unique `(organization_id, source_instance_id, source_employee_id)` for employees; preserve source identity history if an ID changes.
- Unique workday per calendar/weekday; prevent overlapping effective calendars for the same organization unless a precedence rule is approved.
- Unique `(organization_id, leave_type_id, entitlement_period)` for policy/grant scope as appropriate; individual grants are unique by employee/type/period/grant identity, allowing separate authorized supplemental grants only through explicit event identity.
- Require request start <= end. Zero-working-day request handling remains TBD.
- Index request overlap/query by organization, employee, blocking status, and date range; enforce overlap transactionally for the proposed pending/approved rule after owner approval.
- Unique holiday by organization/date unless policy explicitly permits multiple named observances.
- Approval decision, request lifecycle event, adjustment, and ledger entry each have unique idempotency/event identity; append-only history and no cascade deletion of leave/audit records.
- Prefer restrict/protect semantics over cascading employee/org deletion through historical records; employment ends via inactive status.

## Decisions needed before migrations
Exact PostgreSQL schema implementation, user identity model, detailed role capabilities/scope inheritance, grant authority and period policy, accrual/reset/carryover, approval-setting semantics, overlap policy approval, cancellation authority/timing/reversal rules, zero-day/missing-holiday behavior, attachment retention duration/storage, audit retention/tamper controls, source-field approvals, and operational sync/retry model.

## ZKBio boundary
No physical table/column/key names, primary/foreign keys, or relationships are known. Discover these from approved installed-version metadata/catalogs and verified records. The supplied template is logical only.
