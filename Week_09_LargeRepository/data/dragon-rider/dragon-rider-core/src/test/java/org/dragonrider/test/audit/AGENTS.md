# dragon-rider-core/src/test/java/org/dragonrider/test/audit

JUnit tests for the audit subsystem.

## Key files
- `AbstractEventRepositoryTest.java` – reusable contract test for any `EventRepository` (extended by store modules too).
- `InMemoryEventRepositoryTest.java`, `SettlementLedgerTest.java`, `SettlementLedgerSchemaTest.java`, `SettlementLedgerWithSchema.java` – in-memory and JDBC (HSQLDB) repositories.
- `EventWorkerTest.java`, `AuditBeanTest.java` – publisher/worker and event beans.
- `RelicVaultAuditProxyTest.java`, `PropertyStoreAuditProxyTest.java` – audit proxies.

## Navigation
- [parent](../AGENTS.md)
