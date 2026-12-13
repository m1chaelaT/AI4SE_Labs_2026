# dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge/runecoffer

JSR-107 (JCache, "rune-coffer") SPI adapters around an Apache Ignite instance, because the store needs a `javax.cache` provider/manager bound to a given Ignite node.

## Key files
- `EmberForgeCachingProviderImpl.java` – `javax.cache.spi.CachingProvider` wrapping an `EmberForge` (Ignite) instance; `getCacheManager(...)` returns an `EmberForgeCachingManagerImpl`; `getEmberForge()`.
- `EmberForgeCachingManagerImpl.java` – `javax.cache.CacheManager`; `createCache(name, conf)` casts to Ignite `CacheConfiguration`, sets `TRANSACTIONAL` atomicity and calls `getOrCreateCache`; `getCache`, `getCacheNames`, `destroyCache`, `close`, `unwrap`.

## Relations
- Instantiated by `../DragonRiderCacheManagerEmberForge.initCachingProvider()`.

## Navigation
- [parent](../AGENTS.md)
