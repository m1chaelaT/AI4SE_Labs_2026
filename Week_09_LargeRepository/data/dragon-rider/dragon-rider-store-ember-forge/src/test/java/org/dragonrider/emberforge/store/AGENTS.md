# dragon-rider-store-ember-forge/src/test/java/org/dragonrider/emberforge/store

Contract tests for the Ignite stores; each starts a local Ignite node with `Ignition.start()` in `@BeforeClass` and closes it in `@AfterClass`.

## Key files
- `RelicVaultEmberForgeTest.java` – extends `RelicVaultTestSupport`; `initStore()` builds `RelicVaultEmberForge(ignite)` and imports `"dragonrider.xml"`.
- `PropertyStoreEmberForgeTest.java` – extends `PropertyStoreTestSupport` with `PropertyStoreEmberForge`.

## Navigation
- [parent](../AGENTS.md)
