# dragon-rider-core/src/test/java/org/dragonrider/test/store

Tests for feature stores (`RelicVault`).

## Key files
- `CoreRelicVaultTestSupport.java` – reusable abstract contract test for any `RelicVault` (also used by store modules).
- `InMemoryRelicVaultTest.java` – in-memory store.
- `RelicLedgerCoreTest`, `RelicLedgerSchemaTest`, `RelicLedgerPrefixTest`, `RelicLedgerErrorTest`, `RelicLedgerTestInvalidData`, `RelicLedgerXmlTest`, `JdbcFeatureDataSourceTest` – JDBC store against embedded HSQLDB (scripts in `src/test/resources`).

## Navigation
- [parent](../AGENTS.md)
