# dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it

Integration tests (`*TestIT`, run by failsafe) that need a live Redis on localhost:6379 (started by `redis-maven-plugin` in `pre-integration-test`).

## Key files
- `RelicVaultPhoenixNestTestIT.java` - FeatureStore contract (`RelicVaultTestSupport`) on `RelicVaultPhoenixNest`.
- `PropertyStorePhoenixNestTestIT.java` - PropertyStore contract (`PropertyStoreTestSupport`) on `PropertyStorePhoenixNest`.
- `EventRepositoryTestIT.java` - tests `EventRepositoryPhoenixNest` (sorted-set based event storage and queries).

## Navigation
- [parent](../AGENTS.md)
