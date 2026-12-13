# dragon-rider-store-ember-ledger/src/test/java/org/dragonrider/emberledger

JUnit 4 tests for the Archaius bridge; all use an `InMemoryPropertyStore("dragonrider-properties.xml")` as source, so no external service is needed.

## Key files
- `PropertyStoreAsEmberLedgerInputTest.java` – installs `DragonRiderPolledConfigurationSource` with a `FixedDelayPollingScheduler` into Archaius and reads values via `DynamicPropertyFactory`.
- `PropertyStoreEmberLedgerCommonsConfTest.java` – `PropertyStoreTestSupport` suite on `PropertyStoreEmberLedger` built from a commons config (`DragonCharter`); update tests `@Ignore`d (read-only).
- `PropertyStoreEmberLedgerPolledSourceTest.java` – same suite using a polled `DynamicConfiguration`; checks `poll()` without store throws `IllegalStateException`.

## Navigation
- [parent](../AGENTS.md)
