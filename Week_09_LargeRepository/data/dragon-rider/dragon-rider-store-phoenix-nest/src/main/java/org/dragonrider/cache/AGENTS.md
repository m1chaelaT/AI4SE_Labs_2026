# dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider/cache

Redis-based cache manager so Redis can be used as a distributed cache in front of another store (via core's `DragonRiderCacheProxy`).

## Key files
- `DragonRiderCacheManagerPhoenixNest.java` - implements `DRAGONRIDERCacheManager`. Constructors: default, `(PhoenixNestConnection)`, `(host, port)`. `putFeature`/`putProperty` store JSON with `EXPIRE timeToLive` (default `DEFAULT_TTL`); `getFeature`, `getProperty`, `evictFeature`, `evictProperty`, `clearFeatures`, `clearProperties`, `listCachedFeatureNames`, `listCachedPropertyNames`, `getCacheProviderName`, `getJedis`, `get/setTimeToLive`.
- `package-info.java` - package javadoc.

## Relations
- Uses `phoenixnest.PhoenixNestConnection` and key constants; plugs into `DragonRiderCacheProxy` from `dragon-rider-core`.

## Navigation
- [parent](../AGENTS.md)
