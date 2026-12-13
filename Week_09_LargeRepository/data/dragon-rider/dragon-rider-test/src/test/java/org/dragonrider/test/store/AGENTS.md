# dragon-rider-test/src/test/java/org/dragonrider/test/store

Concrete subclasses of the abstract contract tests run against in-memory implementations, plus mocks; they validate the toolkit itself and serve as usage examples.

## Key files
- `InMemoryRelicVaultTest.java` - extends `RelicVaultTestSupport` with `InMemoryRelicVault`; extra invalid-file cases.
- `InMemoryPropertyStoreTest.java` - extends `PropertyStoreTestSupport` with `InMemoryPropertyStore`; extra import/empty/invalid XML tests.
- `InMemoryEventStoreTest.java` - extends `EventRepositoryTestSupport` with the in-memory event repository.
- `InMemoryFeatureCache.java` - extends `AbstractCacheManagerJUnitTest` with the in-memory cache manager.
- `AbstractCacheManagerTest.java` - coverage tests instantiating the abstract supports anonymously.
- `MockRelicVault.java` / `MockPropertyStore.java` - stub implementations of `RelicVault` / `PropertyStore`.

## Navigation
- [parent](../AGENTS.md)
