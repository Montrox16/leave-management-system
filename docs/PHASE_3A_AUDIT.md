# Phase 3A — Independent Foundation Audit

**Audit date:** 2026-10-06
**Scope:** Documentation and staged foundation only. No application code, migrations, production database connection, or policy decisions were introduced during this audit.

## 1. Executive summary

The foundation is cautious about the unknown ZKBio installation schema, preserves the source/read-only boundary, proposes a simple modular monolith, and identifies many important policy decisions. The staged design is a useful architecture proposal, not an implementation or a complete implementation blueprint.

The audit found required corrections before implementation planning can safely proceed. In particular, the employee-level entitlement grant is not yet represented concretely; organization-configurable working days and the full company-administration surface are not modeled; the role set and its capability boundaries are not explicit; and cancellation/reversal history needs a logical representation. The supplied employee template and proposed two-day notice default are not fully traced into the documentation. Tenant-consistent references, audit/idempotency constraints, and skill-to-agent handoffs also need more concrete treatment.

**Final verdict: PASS WITH REQUIRED CORRECTIONS.** The architecture does not have a fatal flaw for this planning phase, but the listed design/documentation corrections must be resolved before migrations or application implementation. Existing earlier QC passes do not override this audit.

## 2. Files inspected

- `AGENTS.md`
- `PROJECT_CONTEXT.md`
- `ARCHITECTURE.md`
- `DATABASE_DESIGN.md`
- `ZKBIO_INTEGRATION.md`
- `TEST_PLAN.md`
- `TODO.md`
- `SESSION_LOG.md`
- `.gitignore`
- `skills/zkbio-database/SKILL.md`
- `skills/leave-management-qa/SKILL.md`
- `skills/security-review/SKILL.md`
- Git working tree and index (staged changes)

## 3. Requirements traceability table

Classification is about documentation coverage, not runtime implementation. Since this is Phase 3A, a design requirement may be adequately documented while all runtime behavior remains unimplemented.

| Baseline | Result | Evidence and audit note |
|---|---|---|
| A. ZKBio read-only integration, three engines, unknown schema, safe/idempotent sync, failure and outage behavior | **PARTIAL** | `ZKBIO_INTEGRATION.md` “Supported engines,” “Read-only contract,” “Schema discovery,” and “Synchronization”; `ARCHITECTURE.md` “Data flow”; `skills/zkbio-database/SKILL.md`. Strong source-write prohibition and discovery boundaries. Operational retry/recovery is future work; adapter skill's deactivation rule is less specific than the main integration contract. |
| B. Organizational structure and employee template | **PARTIAL** | `DATABASE_DESIGN.md` “Entities”; `PROJECT_CONTEXT.md` “Unresolved decisions”; `ZKBIO_INTEGRATION.md` “Adapter architecture.” Employee ID, nullable optional data, source identity, and unknown Area meaning are covered. The template fields are not enumerated/mapped one by one: first/last names and Department/Area code/name representation is ambiguous. |
| C. Employee, HR, Administrator, Super Administrator roles and HR approval | **PARTIAL** | `PROJECT_CONTEXT.md` “Confirmed constraints”; `DATABASE_DESIGN.md` “RoleAssignment”; `ARCHITECTURE.md` “Security boundaries.” HR normal approver and no implicit admin approval are stated, but the four required roles and distinct capabilities are not explicitly modeled. |
| D. Configurable leave types; no assumed legal values | **PASS** | `DATABASE_DESIGN.md` “LeaveType”; `PROJECT_CONTEXT.md` “Confirmed constraints.” Organization ownership, active state, and configurable policies are proposed without statutory assumptions. |
| E. Organization/type entitlements, no category/position/tenure rules, future extensibility | **PARTIAL** | `DATABASE_DESIGN.md` “LeaveEntitlement” and “Balance model.” Correctly avoids employee-category assumptions and flags employee allocation as necessary, but does not define the employee grant/allocation entity or how it joins the balance ledger. |
| F. Weekdays, weekends, holidays, no half days/cross-year/employee schedules | **PARTIAL** | `PROJECT_CONTEXT.md` “Confirmed constraints”; `DATABASE_DESIGN.md` “PublicHoliday”; `TEST_PLAN.md` “Unit tests.” Default calculations are covered, but organization-configurable working-day settings are absent from the logical model and tests. |
| G. Request fields and optional/type-specific attachments | **PARTIAL** | `DATABASE_DESIGN.md` “LeaveRequest,” “Attachment,” and `LeaveType`; `ARCHITECTURE.md` “Security boundaries.” Core fields and private attachment considerations are present; optionality and future per-type enforcement are only lightly described. |
| H. Employee self-visibility, scoped HR visibility, IDOR prevention and future reports | **PARTIAL** | `ARCHITECTURE.md` “Security boundaries”; `DATABASE_DESIGN.md` “RoleAssignment”; `TEST_PLAN.md` “API and authorization tests”; security skill. Self-access, explicit scope, and IDOR tests are covered. HR visibility for each request status, balances/history/reports/calendar/dashboard, and role-specific scope rules are not fully traced. |
| I. Proposed overlap behavior | **PASS** | `PROJECT_CONTEXT.md` “Confirmed constraints”; `TEST_PLAN.md` “Unit tests”; QA skill “Overlap and lifecycle.” Clearly labeled proposed pending owner approval; concurrency is called out. |
| J. Proposed two-day notice and unresolved unit | **PARTIAL** | `PROJECT_CONTEXT.md` “Unresolved decisions” and “Decision notes”; `DATABASE_DESIGN.md` “LeavePolicy”; test plan and QA skill. The ambiguity and per-type exceptions are captured, but the proposed numeric default of **2 days** is omitted. |
| K. Pending leave does not consume balance; approved leave and adjustments auditable | **PARTIAL** | `DATABASE_DESIGN.md` “Balance model”; `TEST_PLAN.md` “Balance”; QA skill “Balance ledger.” The equation and pending rule are clear; the employee grant prerequisite and exactly-once approval/debit ledger constraints remain underspecified. |
| L. Cancellation eventually supported without inventing policy | **PARTIAL** | `DATABASE_DESIGN.md` “LeaveRequest,” “LeaveApproval,” and “Balance model”; `PROJECT_CONTEXT.md` unresolved decisions. Post-approval policy remains unresolved, but actor/time cancellation events and linkage from a reversal to the original approved debit are not explicitly represented. |
| M. Company/organization administration settings | **PARTIAL** | `DATABASE_DESIGN.md` `Organization`, `LeavePolicy`, `PublicHoliday`, and `OrganizationConfiguration`; `TODO.md`. Leave types and holidays are represented. Working-day settings, approval settings, ZKBio connection/sync configuration, and explicit admin company-setting capabilities are not described sufficiently. |
| N. Security design requirements | **PASS (design only)** | `AGENTS.md`; `ARCHITECTURE.md` “Security boundaries”; `ZKBIO_INTEGRATION.md`; `TEST_PLAN.md`; security skill. Authentication, authorization, tenant/HR scope, IDOR, SQL parameterization, secrets, uploads, audit, and least privilege are addressed as plans. Runtime controls are not implemented or verified. |

## 4. Architecture findings

The proposed Django/DRF + PostgreSQL backend and Next.js/TypeScript client in a **modular monolith** are consistent with the preferred stack and keep complexity appropriate. No microservices, queues, event bus, or unnecessary infrastructure are proposed.

The separation of employee source data from locally owned leave data is clear. Engine-specific ZKBio adapters feed normalized records; business logic is not tied to a guessed source schema. Organization is identified as the future tenant boundary, and backend authorization is required.

Required corrections/clarifications:

1. Before implementation, specify organization-consistent foreign-key enforcement and verify it in PostgreSQL (for example, composite organization-scoped keys/constraints or an equivalent enforced approach). The current statement that foreign keys “should prevent” cross-organization references is an objective, not yet a concrete integrity design.
2. Define where configurable workweek and organization/company settings live, and how the calculation layer consumes them. Keep employee-specific schedules deferred.
3. Define the configuration boundary for ZKBio source instances and sync settings; actual secrets must remain in secret configuration, not the application database as plaintext.
4. Retain the stated fail-closed HR scope rule. Do not infer department/unit relationships before the actual ZKBio hierarchy is confirmed.

## 5. Database findings

The logical model includes the requested major concepts: Organization, organizational units, departments, employees, users/roles, leave types/policies/entitlements, requests/approvals, adjustments, holidays, attachments, audits, sync runs, and configuration. Source identifiers are namespaced; optional employee fields are nullable; employee deactivation preserves historical records. The balance is derived rather than stored as an unexplained mutable remainder.

Corrections needed before migrations or balance/request implementation:

- **Employee grant:** Model the per-employee, per-type, per-period entitlement grant/allocation explicitly and define its relationship to organization/type policy, approved leave, adjustments, and audit. Accrual/category rules can remain deferred.
- **Cancellation ledger:** Provide a logical append-only event/reversal path that records cancellation actor/time and links any eventual balance reversal to the original approved debit, while leaving permission/window policy undecided.
- **Role set:** Enumerate Employee, HR, Administrator, and Super Administrator. Define that role capability and scope assignments are separate; HR is the normal approver; elevated system roles do not implicitly gain approval or universal employee access.
- **Working days/settings:** Represent configurable organization workdays and public holiday dates in the organization policy model. The default remains Monday-Friday; no individual schedules are required now.
- **Source fields:** Explicitly map the supplied logical template (Employee ID, first/last name, department code/name, area code/name, hired date, gender, email, device privilege) to nullable/local source-linked attributes without assigning physical source columns.
- **Integrity/audit:** Specify tenant-consistent relationship constraints, unique/idempotent approval or ledger event identity, and how recalculation/audit behaves if holiday or policy configuration changes after a request was submitted. Do not decide policy effects silently.

Historical leave can survive synchronized employee changes because local history is separately owned and employees are deactivated, not deleted. However, the record linkage and immutable history constraints should be made explicit before schema creation.

## 6. ZKBio integration findings

No physical ZKBio table, column, key, or relationship is asserted as fact. The supplied template is correctly treated as logical only. The docs require metadata/catalog inspection and representative-record verification, confirm Area meaning, specify PostgreSQL/MySQL/SQL Server adapters, defer Oracle, use parameterized values, require a read-only account, and prohibit source writes. No credential or production connection string was found in the inspected documentation.

The main integration contract (`ZKBIO_INTEGRATION.md`) safely disables deactivation unless the source population/scope and complete extraction evidence are verified. **The ZKBio skill is weaker:** its line-level procedure only says “complete successful extraction.” Align the skill with the main contract: stable source/mapping/filter scope, complete pages/partitions, no truncation, and explicit completion/reconciliation evidence; ambiguous coverage means no deactivation.

The freshness policy is explicitly unresolved. The docs properly require last-success/stale indication and preservation of last-good local data, but the allowed actions at each freshness state must be decided before release.

## 7. Skills audit

| Skill | Purpose and concrete procedure/checks | Failure conditions | Agent handoff audit |
|---|---|---|---|
| `skills/zkbio-database/SKILL.md` | Covers source authorization, catalog discovery, representative records, engine adapters, parameterization, normalized identity, staging, duplicate/malformed rows, idempotency, recovery, and logging. | Explicitly fails source writes, guessed schema, fabricated fields, duplicate overwrite, partial deactivation, non-idempotency, corrupted prior state, and secret leakage. | Agent 1 should use during adapter/sync design and changes; Agent 2 should challenge schema provenance, source write paths, completeness, and rollback; Agent 3 should validate adapter fixtures, SELECT-only permissions, retries, and full-snapshot gates. These role handoffs are not stated in the skill; its deactivation criterion also needs the stricter wording described above. |
| `skills/leave-management-qa/SKILL.md` | Gives expected outcomes for working days, notice, overlap, balance, authorization, sync, concurrency, regression, and accessibility. | States failure cases for reversed/cross-year/client-calculated dates, races, unaudited balance edits, improper access, and unverified test claims. | Agent 1 should use while implementing domain logic; Agent 2 should attack edge cases, policy assumptions, and access boundaries; Agent 3 should run deterministic unit/integration/API/concurrency/regression checks. The role handoffs are implicit, not specified in the skill. |
| `skills/security-review/SKILL.md` | Traces auth, routes/object checks, tenant/HR scope, SQL, XSS, uploads, secrets, sync, admin privilege, and audit. | Explicit fail conditions cover IDOR, tenant escape, escalation, source writes, secrets, unsafe files, injection/XSS, error disclosure, and unaudited mutation. | Agent 1 should use before exposing endpoints or privileged operations; Agent 2 should perform the adversarial probes; Agent 3 should execute authorization/security regression checks. The skill does not explicitly assign these role handoffs. |

All three skills contain project-specific procedures beyond AGENTS.md; they are not mere copies. Add the explicit Agent 1/2/3 responsibilities to each as requested by the project's three-agent workflow.

## 8. Test-plan audit

The plan is explicitly future-facing and states no executable app/tests exist in Phase 3A. Adapter, sync, calculation, overlap, balance, IDOR, tenant/HR scope, CSRF/session, upload, injection, XSS, and concurrency cases are present. The audit itself can run documentation/index/whitespace/secret scans now; behavior tests require implementation and controlled test databases.

Missing or insufficiently direct future cases:

- Working-day configuration changes and holiday/year organization scope.
- Explicit four-role capability matrix tests, including Super Administrator restrictions and Administrator company-configuration permissions.
- HR visibility for pending/approved/rejected requests, balances/history, and scoped reporting/calendar if those are in release scope.
- Leave type create/edit/disable and per-type notice/attachment configuration.
- Explicit audit-log write/read authorization, decision immutability, and adjustment/reversal linkage.
- Per-employee entitlement grant creation, period boundaries, source of grants, and recalculation after policy/calendar changes.

Current checks during this audit were documentation-level only. No application, migration, API, adapter, or runtime behavior was executed.

## 9. Documentation consistency findings

1. `ZKBIO_INTEGRATION.md` imposes a detailed completeness gate for deactivation, but `skills/zkbio-database/SKILL.md` uses a broader “complete successful extraction” phrase. The skill must not weaken the main safety contract.
2. `PROJECT_CONTEXT.md` records the proposed two-day notice concept but omits the actual numeric proposed default of two days. Record it as proposed and keep calendar-vs-working-day unresolved.
3. `DATABASE_DESIGN.md` and `TEST_PLAN.md` make employee balance grants a prerequisite, but no grant entity/ledger has yet been proposed. The balance formula is therefore not migration-ready.
4. `TODO.md` and `SESSION_LOG.md` record earlier QC/artifact PASS results. Those are historical results, not evidence that this broader independent audit passes. Update the tracker after the corrections in this report; do not use prior PASS entries to waive these findings.
5. Status is consistent that no application, migrations, or executable tests exist. The Git index contains 12 staged foundation files; the working tree has no unstaged diff at audit time.

## 10. QC Pass 1 — Requirements traceability

Pass 1 compared each A–N baseline item against actual document sections. The table in Section 3 is the traceability record. Most safety boundaries are present, but several requirements are only partial: field-by-field employee template mapping, explicit role set, numeric proposed notice default, employee entitlement grants, configurable workdays/company administration, cancellation/reversal representation, and some future tests. None of these were silently filled in during the audit.

## 11. QC Pass 2 — Adversarial review

From a failure-oriented perspective, the highest-risk gaps are a balance with no explicit employee entitlement-grant source; cross-tenant references whose prevention is stated but not concretely constrained; post-approval cancellation with no linked debit reversal event; and an adapter skill that could permit unsafe deactivation under an ambiguously “complete” filtered extract. Other risks include missing workday configuration, incomplete admin roles/settings, audit/idempotency constraints, and incomplete field mappings. There is no evidence of guessed physical schema or unnecessary distributed architecture.

## 12. Critical findings

**High before implementation:**

1. Define the employee-level entitlement grant/ledger as the source for the balance equation.
2. Define organization-consistent relational constraints before migrations.
3. Define an auditable cancellation/reversal event path without choosing the unresolved cancellation policy.
4. Align the ZKBio skill's deactivation gate with the stricter integration document.
5. Represent configurable organization workdays/settings and map the supplied employee template fields.

## 13. Non-critical findings

- Enumerate the four named roles and their boundaries; add tests for their scopes and admin configuration permissions.
- Record the proposed two-day notice default while leaving its unit unresolved.
- Add direct tests for workday settings, holiday calendar organization/year behavior, leave-type lifecycle and per-type rules, HR status/report visibility, audit authorization/immutability, and grant/reversal links.
- Put Agent 1/2/3 use/challenge/validation responsibilities in each skill.
- Clarify snapshot/version basis for duration if policy/holiday configuration changes after submission; preserve the submitted calculation basis or define approved recalculation semantics.

## 14. Unresolved decisions

Still unresolved and must remain owner decisions: meaning of Area and actual hierarchy; physical ZKBio schema/field selection; HR scope/inheritance; notice-day unit; overlap policy approval; cancellation authority/timing/reversal; sync schedule, freshness threshold, and permitted stale actions; entitlement period/reset/accrual/carryover and grant authority; adjustment controls; authentication/deployment; attachment retention; zero-day request behavior; organization timezone; policy/calendar changes after submission; retry/operations model.

## 15. Recommended corrections

Before implementation or migration work:

1. Add an employee/type/period entitlement grant model and document how grants feed the auditable balance.
2. Add a policy-neutral cancellation event/reversal linkage design.
3. State the named role set and distinguish role assignment, scope, and approval authority.
4. Model organization workday settings and enumerate the admin configuration responsibilities; keep secrets out of persisted plain text.
5. Map each supplied logical employee-template field to nullable application attributes/source identifiers without inventing physical schema.
6. Specify tenant-consistent foreign key constraints and audit/idempotency event keys.
7. Align the ZKBio skill's completeness/deactivation rules with `ZKBIO_INTEGRATION.md`.
8. Expand test plan coverage for admin, configurable calendar/types, audit, grant/reversal, and HR views.
9. Capture the proposed two-day notice default as proposed; leave calendar-vs-working-day open.
10. Update `TODO.md`/`SESSION_LOG.md` after corrections and run a fresh audit. Do not interpret prior PASS entries as approval for the next phase.

## 16. Final Phase 3A verdict

# PASS WITH REQUIRED CORRECTIONS

The core architectural direction is suitable for continued design: modular monolith, explicit data ownership, schema-agnostic read-only adapters, backend authorization, and audit-oriented balance calculation. The foundation is **not ready to serve as an implementation blueprint** until the high-priority corrections above are incorporated and reviewed. This audit does not authorize implementation or resolve any policy question.

