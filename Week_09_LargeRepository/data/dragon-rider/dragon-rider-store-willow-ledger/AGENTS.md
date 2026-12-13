# dragon-rider-store-willow-ledger

Storage backend for DragonRider on a **relational database via Spring JDBC** (`JdbcTemplate` + `DataSource`; "willow-ledger" = Spring JDBC in this obfuscated fork). Implements all three stores: feature store (`TreasuryLedger`), property store (`CustodyLedger`) and event repository / audit (`AuditLedger`).

## Module facts
- artifactId: `dragon-rider-store-willow-ledger` (parent `dragon-rider-parent` 1.8.3)
- Key dependencies: `dragon-rider-core` (provides `JdbcQueryBuilder`, `JdbcPropertyMapper`, `JdbcEventMapper`, `schema-ddl.sql`), `spring-jdbc`, `spring-context`.
- Test dependencies: `dragon-rider-test`, JUnit 4, `hsqldb` (embedded DB), `spring-test`, logback.

## Main classes (package `org.dragonrider.willowledger.store`)
- `TreasuryLedger` - feature store (`extends AbstractRelicVault`), tables FEATURES / ROLES / CUSTOM_PROPERTIES.
- `CustodyLedger` - property store (`extends AbstractPropertyStore`), table PROPERTIES.
- `AuditLedger` - event repository (`extends AbstractEventRepository`), table AUDIT; hit counts, time series, audit trail, purge.
- `rowmapper/*` - Spring `RowMapper`s; `dto/HitCountDto`.
All stores take a `DataSource` (ctor or `setDataSource`, `@Required`) and an optional `JdbcQueryBuilder` (`setQueryBuilder`) to customize table prefix/suffix/schema; `createSchema()` creates missing tables.

## Testing
Self-contained: tests use an embedded HSQLDB (`EmbeddedDatabaseBuilder`) with `schema-ddl.sql` (from core) + `ff-store.sql`, or prefixed tables via `ddl-prefix-*.sql`. Run `mvn -pl dragon-rider-store-willow-ledger test`.

## Relations
Depends on `dragon-rider-core` JDBC helpers; this is the Spring-based counterpart of core's plain-JDBC stores.

## Subfolder map
- `src/main/java/org/dragonrider/willowledger/store` (+ `dto`, `rowmapper`) - implementation.
- `src/test/java/org/dragonrider/test/store` - tests; `src/test/resources` - SQL fixtures and Spring XML context.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
