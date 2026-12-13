# dragon-rider-store-willow-ledger/src/test/resources

Test fixtures for the JDBC store.

## Key files
- `ff-store.sql` - seed data for DRAGONRIDER_FEATURES, _ROLES, _CUSTOM_PROPERTIES, _PROPERTIES (tables come from core `schema-ddl.sql`).
- `schemanamed-ff-store.sql` - same data in schema `DRAGONRIDER.`.
- `ddl-prefix-schema.sql` / `ddl-prefix-data.sql` - DDL and data for tables named `T_DRAGONRIDER_*_01` (prefix/suffix tests, includes AUDIT table).
- `applicationContext-jdbc-test.xml` - Spring XML: embedded HSQL datasource `ff.jdbc.datasource`, `TreasuryLedger` bean `dbStore`, `DataSourceTransactionManager`, `DragonRider` bean.

## Navigation
- [parent](../AGENTS.md)
