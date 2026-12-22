---
name: security-review
description: Adversarially review authentication, authorization, tenant isolation, data handling, ZKBio sync, and file security in this Leave Management System.
---

# Leave Management Security Review
Review backend enforcement and data flows, not only UI. For each finding record entry point, affected data/action, trust boundary, evidence, and impact. This skill defines planned review procedures; it does not assert runtime controls exist.

## Review procedure
1. Trace authentication/session/token establishment, expiry, logout, CSRF, password/provider handling, and rate limits.
2. Enumerate Employee, HR, Administrator, and Super Administrator capabilities separately from organization/unit/department scope and approval authority. Verify HR is the normal/final approver; elevated admin roles do not inherit approval or universal visibility.
3. Trace every employee/request/approval/report/attachment/grant/adjustment/ledger API from lookup through object authorization. Try ID substitution and mass assignment of owner, organization, role, duration, decision actor, grant, and ledger fields.
4. Verify tenant consistency in API queries and database composite relationships/constraints. Cross-organization employee/request/type/grant/ledger references must fail closed.
5. Verify HR scope inheritance only follows confirmed mappings; missing or ambiguous department/unit relationships deny access.
6. Inspect SQL for parameterized values and allowlisted metadata identifiers; test search/filter/sort/sync mapping injection.
7. Review reasons/comments/names/reports/exports/errors for context-aware XSS protections.
8. For uploads, inspect type/content and size validation, randomized keys, private storage, scanning state, per-download authorization, configurable retention meaning/policy, and audit.
9. Search code/config/docs/history for secrets and production connection strings. Verify sync credentials are read-only and stored in secret management; config stores only references.
10. Review immutable approval, request lifecycle, adjustment, audit, entitlement, and balance-ledger events. Verify exactly-once idempotency keys, debit/reversal linkage, and audit read permissions.
11. Review policy/calendar snapshot and correction path: submitted results must not silently change; corrections identify actor/reason and prior/new basis/result.
12. Verify ZKBio deactivation gate requires stable approved source and mapping/filter scope, all pages/partitions, no truncation/partial extraction, and completion/reconciliation evidence.

## Adversarial cases
- Employee cannot access another's requests, balances, history, grants, or files.
- HR cannot exceed explicit scope or access ambiguous hierarchy. Admin config does not imply approval or global HR visibility; Super Administrator access is still explicit and audited.
- Forged role/org/owner/duration/status/grant/ledger fields fail safely; cross-tenant references fail at API and database boundaries.
- SQL/HTML payloads, malicious/oversized files, and crafted sync rows do not execute or expose details.
- Auth/permission/schema/DB failures return safe errors without stack traces or secrets.
- Duplicate approvals, sync retries, partial extracts, and concurrent requests cannot double-debit, deactivate valid employees, corrupt history, or alter ZKBio.

## FAIL conditions
Fail for unguarded object access, tenant escape, escalation, source-write path, committed secret, unsafe file access, injectable SQL, XSS, sensitive error leakage, mutable/duplicated financial events, unlinked reversal, or unaudited privileged mutation. State unverified areas; absence of exploit evidence is not proof of safety.

## Three-agent handoff
- **Agent 1 — Lead Developer/Architect:** use this skill while designing/implementing auth, role/scope checks, tenant constraints, APIs, uploads, audit/ledger events, and ZKBio sync.
- **Agent 2 — Independent Reviewer/Adversarial QA:** independently challenge identity/object authorization, tenant references, four-role boundaries, secret handling, file paths, query construction, event idempotency, cancellation/reversal, and unsafe sync coverage.
- **Agent 3 — Tester/Validation Gate:** execute negative authorization, cross-tenant constraint, injection/upload, secret scanning, audit immutability, idempotency/concurrency, and read-only sync tests; report evidence and PASS/FAIL. Runtime testing remains future work until an application exists.
