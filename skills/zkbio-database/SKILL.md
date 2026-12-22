---
name: zkbio-database
description: Safely design, inspect, implement, or review this system's read-only ZKBio employee integration across PostgreSQL, MySQL, and SQL Server.
---

# ZKBio Database Integration
Use this skill for source schema discovery, adapter changes, synchronization, and ZKBio failure handling.

## Non-negotiable rules
- **NEVER GUESS THE PHYSICAL ZKBIO SCHEMA.** The employee template and online examples are logical only, not proof of physical tables, columns, keys, or relationships.
- ZKBio is read-only. Use a dedicated least-privilege account. Never issue INSERT, UPDATE, DELETE, ALTER, DROP, TRUNCATE, DDL, side-effecting routines, or other source mutations.
- Do not connect to production during architecture work. Never put credentials in code, docs, tests, fixtures, Git, logs, or plaintext application DB fields.
- Employee ID is stable and required. Optional fields may be missing/null; do not invent them or fail solely because an optional field is absent.

## Schema discovery procedure
1. Confirm approved environment, installed ZKBio version, engine, and source-owner authorization.
2. Inspect actual engine catalogs for schemas/tables/views, columns/types/nullability, primary/foreign keys, and relationships.
3. Verify identifier stability and field meaning from appropriately protected records; ask owner to confirm Area and Department relationships.
4. Record mapping evidence/version and distinguish facts from unknowns. Stop where mappings remain ambiguous.
5. Confirm SELECT-only permissions in a controlled environment with the source owner. Never test by attempting a write.

## Adapter procedure
- Keep one normalized interface; isolate PostgreSQL/MySQL/SQL Server driver setup, catalog queries, quoting, conversion, and pagination.
- Bind values as parameters. Since identifiers generally cannot be bound, allow only owner-approved identifiers discovered from metadata and quote through the engine driver/API.
- Use explicit approved field allowlists, bounded reads, and consistent snapshots/watermarks where supported. Document engine limits.
- Normalize source instance + employee ID, nullable approved employee fields, optional department/area identifiers and labels, mapping/scope version, and snapshot metadata. Do not pass raw engine rows into domain logic.

## Synchronization and deactivation gate
1. Validate required IDs/types and reject duplicate IDs before local application.
2. Stage the intended population and validate schema mapping, optional nulls, and required values before changing local data.
3. Upsert idempotently by organization + source instance + employee ID. Preserve leave history and only update approved synced fields.
4. **Deactivation is disabled unless all applicable evidence is verified:** authoritative source population/scope is approved and stable; source instance and mapping/filter scope are stable; all pages/partitions completed; no filtering, truncation, or partial extraction occurred; and a completion marker/watermark or owner-approved per-engine reconciliation evidence confirms complete coverage.
5. Any ambiguous or changed scope/mapping/filter, missing page/partition, truncation, partial read, or absent reconciliation evidence means **do not deactivate any local employee**. A successful connection alone is not complete coverage.
6. Apply local updates atomically; on source/local failure retain last valid employee state and leave history. Only a fully validated snapshot may replace authoritative sync state.
7. Record status/counts/timing/redacted failure category; never log credentials, connection strings, or unnecessary full employee rows. Retry safely; operational retry limits remain TBD.

## Failure conditions
FAIL if any source write is possible/attempted, physical schema is guessed, optional fields fabricated, duplicate IDs silently overwrite, uncertain coverage deactivates employees, sync is non-idempotent, rollback corrupts last-good state/history, or secrets/personal data leak.

## Three-agent handoff
- **Agent 1 — Lead Developer/Architect:** use this skill while designing or implementing schema discovery, adapters, mappings, credentials/configuration, and sync/recovery paths.
- **Agent 2 — Independent Reviewer/Adversarial QA:** independently challenge schema provenance, source write paths, identifier stability, filtered/incomplete snapshots, deactivation evidence, optional-field handling, race/failure recovery, and secret exposure.
- **Agent 3 — Tester/Validation Gate:** deterministically validate adapter fixtures for all supported engines, catalog mapping, parameterization, read-only permissions, idempotency, rollback/last-good retention, and every deactivation-gate negative case; report evidence and PASS/FAIL. Never use production for tests in this phase.
