# Project Rules

## Scope
- Current phase: Phase 3A, architecture, project foundation, database design. Do not build the full application or connect production ZKBio in this phase.
- Inspect the repository and preserve user work. Do not initialize another Git repository.
- **NEVER GUESS THE PHYSICAL ZKBIO SCHEMA.**
- Preferred stack is Django/DRF, PostgreSQL, and Next.js/TypeScript, subject to repository inspection and owner decisions. Prefer a modular monolith and avoid unnecessary infrastructure.

## Data ownership
- ZKBio is read-only and authoritative for selected employee/organizational attributes. The leave system owns leave types, policies, entitlements, balances, requests, approvals, holidays, adjustments, audit, permissions, and configuration.
- Preserve stable source identifiers and local leave history. Optional source attributes remain nullable; never invent values.
- Backend enforces employee self-access, HR scope, and organization boundaries. UI visibility is not authorization.

## Security
- When integration is approved, use a separate least-privilege read-only source account. Never issue source writes.
- Never commit credentials, production connection strings, or secret-bearing environment files. Keep secrets out of logs and fixtures.
- Parameterize values; validate and authorize API operations. Treat file uploads as sensitive.
- Audit consequential decisions and changes; use least privilege.

## Workflow
- Keep changes focused; review diffs for consistency, unsupported assumptions, and secrets.
- During implementation phases, run relevant tests before claiming behavior is verified. State when checks were not run.
- Important deliverables receive technical/structural and distinct adversarial/usability QC; address findings and revalidate.
- Use `skills/zkbio-database`, `skills/leave-management-qa`, and `skills/security-review` when relevant.
- Roles: Lead Developer/Architect creates and fixes; Independent Reviewer challenges assumptions; Tester/Validation Gate executes checks. Do not call a deliverable complete if the applicable gate cannot validate it.

## Prohibited
- Do not modify employee source data in ZKBio.
- Do not fabricate source schema, organizational meaning, legal entitlements, or unresolved policy decisions.
- Do not delete historical employees/leave records as a sync shortcut.
- Do not make administrators automatic leave approvers or grant them implicit universal data access.
- Do not implement broad application code during Phase 3A.
