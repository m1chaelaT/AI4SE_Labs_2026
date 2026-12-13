# dragon-rider-store-willow-ledger/src/test/java/org/dragonrider/test/store

JUnit tests for the Spring JDBC stores, run on embedded HSQLDB.

## Key files
- `WillowLedgerRelicVaultTest.java`, `WillowLedgerEmbedDataSourceStoreTest.java`, `WillowLedgerRelicVaultTestInitXml.java` - `RelicVaultTestSupport` contract tests on `TreasuryLedger` (scripts `schema-ddl.sql` + `ff-store.sql`).
- `WillowLedgerRelicVaultPrefixTest.java`, `WillowLedgerPropertyStorePrefixTest.java` - same contracts with prefixed tables (`ddl-prefix-schema.sql`, `ddl-prefix-data.sql`, custom `JdbcQueryBuilder`).
- `WillowLedgerPropertyStoreTest.java` - `PropertyStoreTestSupport` on `CustodyLedger`.
- `WillowLedgerEventRepositoryTest.java` - `EventRepositoryTestSupport` on `AuditLedger`.
- `WillowLedgerXMLDataSourceStoreTest.java` - Spring context `applicationContext-jdbc-test.xml`; extra group/role/property-edit tests.
- `WillowLedgerStoresCreateSchema.java` - verifies `createSchema()` with and without a DB schema name.
- `TestWillowLedgerErrors.java` - expects `IllegalStateException` when no DataSource is set.

## Navigation
- [parent](../AGENTS.md)
