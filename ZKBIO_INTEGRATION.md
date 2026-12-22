# ZKBio Integration Boundaries

## Supported engines
PostgreSQL, MySQL, and Microsoft SQL Server initially. Oracle is deferred. Keep engine-specific behavior in adapters and expose normalized records to domain code.

## Read-only contract
- Use a dedicated, least-privilege account with only required SELECT/catalog permissions.
- Never issue INSERT, UPDATE, DELETE, ALTER, DROP, TRUNCATE, DDL, side-effecting routines, or any other source mutation.
- Do not connect to production during Phase 3A. Never place credentials or connection strings in source, docs, fixtures, Git, or logs.
- Parameterize values. SQL identifiers generally cannot be parameters: allow only owner-approved identifiers discovered from actual metadata and quote safely per engine.

## Schema discovery and field mapping
Physical discovery is deferred until the user provides relevant installed-version documentation/actual schema or explicitly authorizes a later controlled discovery phase. At that point, discover actual schemas/tables/views, columns, types, nullability, keys, and relationships from installed-version metadata/catalogs and verified records. Verify field meaning with the organization. In particular, confirm “Area” semantics and Department/Area relationship. **NEVER GUESS THE PHYSICAL ZKBIO SCHEMA.** Online examples and the supplied template do not establish physical schema. Record evidence/mapping version without sensitive row dumps.

The supplied fields are logical candidates only: Employee ID; First Name; Last Name; Department Code/Name; Area Code/Name; Hired Date; Gender; Email; Device Privilege. Employee ID is required; each optional value is nullable. Logical mapping is documented in `DATABASE_DESIGN.md`; physical names and field selection remain deferred until evidence and owner approval exist.

## Adapter architecture
Define a shared contract for connectivity, metadata discovery, read-only health checks, and bounded/consistent reads. PostgreSQL, MySQL, and SQL Server adapters isolate drivers, quoting, catalog queries, and type conversion. Return source-instance ID, stable employee ID, nullable approved employee fields, optional department/area identifiers and labels, mapping/scope version, and snapshot metadata. Raw engine rows stay inside the adapter boundary. Bind values as parameters and use allowlisted/quoted discovered identifiers.

## Synchronization
- Require stable Employee ID; optional/missing fields remain null and are never fabricated.
- Stage and validate the whole intended population. Duplicate IDs, malformed required data, mapping/schema mismatch, or incomplete extraction fail before authoritative updates.
- Idempotently upsert by organization + source instance + source employee ID. Update only approved synchronized attributes; never overwrite leave-owned data or history.
- **Deactivation gate:** deactivation is disabled unless the authoritative population/scope is approved and stable, source instance/mapping/filter scope has not changed unexpectedly, every page/partition is verified complete, extraction is not filtered/truncated/partial, and a completion marker/watermark or approved per-engine reconciliation evidence confirms coverage. Ambiguous or uncertain coverage must never deactivate employees.
- Apply local updates atomically. Failure preserves the last valid employee snapshot and leave history. Only successful complete syncs may publish a new authoritative state.
- Expose last-success timestamp and stale/fresh state. Failed runs never replace last-good state. Freshness threshold and permitted stale actions remain owner decisions.

## Failure, recovery, and secrets
Classify authentication, network, permission, schema/mapping, malformed/duplicate data, incomplete extraction, and local transaction failures. Retry safely with idempotency; retry limits and production operations remain TBD. Log run status/counts/timing and redacted error categories, never credentials, full connection strings, or full employee rows. Store secret material in deployment secret management; any DB configuration stores only a reference.
