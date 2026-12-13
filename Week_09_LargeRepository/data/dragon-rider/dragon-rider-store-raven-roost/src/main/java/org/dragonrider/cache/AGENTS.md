# dragon-rider-store-raven-roost/src/main/java/org/dragonrider/cache

Ehcache-based cache manager, for using Ehcache as a cache layer in front of another store via `DragonRiderCacheProxy`.

## Key files
- `FeatureCacheProviderRavenRoost.java` - implements `DRAGONRIDERCacheManager`. Constructors: default, `(Configuration)`. Methods: `putFeature`, `getFeature`, `evictFeature`, `clearFeatures`, `putProperty`, `getProperty`, `evictProperty`, `clearProperties`, `listCachedFeatureNames`, `listCachedPropertyNames`, `getCacheProviderName`, native cache accessors, get/set `CacheManager`, `Cache` instances and `Configuration`.
- `package-info.java` - package javadoc.

## Navigation
- [parent](../AGENTS.md)
