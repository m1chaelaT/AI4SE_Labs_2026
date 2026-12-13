# dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store

Testcontainers-based tests for the CouchDB stores. Each class starts a `GenericContainer("dragonhoard:latest")` (a CouchDB image, Docker required) as `@ClassRule` and builds a `DragonHoardConnection` from the mapped host/port.

## Key files
- `RelicVaultDragonHoardTest.java` – feature store tests; imports `test-dragonrider-features.xml`.
- `PropertyStoreDragonHoardTest.java` – property store tests (whole class `@Ignore`d).
- `EventStoreDragonHoardTest.java` – event repository tests; most query/purge tests `@Ignore`d ("Not Supported").

## Relations
- Uses `dragon-rider-test`, JUnit 4, Mockito, `org.testcontainers:testcontainers` 1.11.2.

## Navigation
- [parent](../AGENTS.md)
