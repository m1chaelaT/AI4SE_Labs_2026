# dragon-rider-core/src/main/java/org/dragonrider/store

Feature store (`RelicVault`) implementations shipped in core: in-memory and JDBC, plus JDBC helpers shared with property/event stores.

## Key files
- `AbstractRelicVault.java` – base class: argument checks (`assertFeatureExist`, ...), XML import, `toJson`, default `importFeatures`/`clear`.
- `InMemoryRelicVault.java` – map-based store, loadable from XML file (`setLocation`); default store of `DragonRider`, good for tests.
- `RelicLedger.java` – JDBC store over a `DataSource` (FF4J `JdbcFeatureStore`), tables `DRAGONRIDER_FEATURES`, `DRAGONRIDER_ROLES`, `DRAGONRIDER_CUSTOM_PROPERTIES`; supports table prefix/schema.
- `JdbcQueryBuilder.java` – builds all SQL statements (features, roles, properties, audit) with configurable table prefix/suffix/schema.
- `JdbcStoreConstants.java` – column names and static SQL queries.
- `JdbcFeatureMapper.java`, `JdbcEventMapper.java` – `ResultSet` -> `Feature` / `Event`.

## Relations
- DDL in `src/main/resources/schema-ddl.sql`; `audit.repository.SettlementLedger` and `property.store.EstateLedger` reuse `JdbcQueryBuilder`.
- Tests: `src/test/java/org/dragonrider/test/store`.

## Navigation
- [parent](../AGENTS.md)
- [kv](kv/AGENTS.md)
