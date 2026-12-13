# dragon-rider-core/src/main/java/org/dragonrider/cache

Caching layer placed in front of feature (`RelicVault`) and property stores to reduce store round-trips.

## Key files
- `DRAGONRIDERCacheManager.java` – cache SPI: `getFeature/putFeature/evictFeature/clearFeatures`, same for properties, `listCachedFeatureNames`, `getCacheProviderName`, native cache accessors.
- `DragonRiderCacheProxy.java` – implements both `RelicVault` and `PropertyStore`; reads from cache, falls back to target store, evicts on write; optional polling (`startPolling`).
- `InMemoryCacheManager.java` – local in-memory cache with TTL (not cluster-safe).
- `InMemoryCacheEntry.java` – cached value + insertion date.
- `Store2CachePollingScheduler.java` / `Store2CachePollingWorker.java` – periodically copy store content into cache.

## Relations
- Enabled with `DragonRider.cache(DRAGONRIDERCacheManager)`.
- Other cache implementations (EhCache, Redis, etc.) live in `dragon-rider-store-*` modules and implement `DRAGONRIDERCacheManager`.
- Tests: `src/test/java/org/dragonrider/test/cache`.

## Navigation
- [parent](../AGENTS.md)
