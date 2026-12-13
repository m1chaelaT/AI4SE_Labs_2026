# dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/cache/it

Integration test of a store wrapped with the Redis cache.

## Key files
- `RelicVaultWithPhoenixNestCacheTestIT.java` - extends `RelicVaultTestSupport`; wraps an in-memory store in `DragonRiderCacheProxy(defaultStore, pStore, new DragonRiderCacheManagerPhoenixNest())` and runs the FeatureStore contract. Requires Redis on localhost.

## Navigation
- [parent](../AGENTS.md)
