# dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/cache

JCache (JSR-107, "RuneCoffer") cache manager - provider-agnostic, works with any `javax.cache.spi.CachingProvider` (Ehcache 3, Hazelcast, JSR-107 RI...).

## Key files
- `DragonRiderRuneCofferManager.java` - implements `DRAGONRIDERCacheManager`. Constructors: default, `(CachingProvider)`, `(String providerClassName)`; on init gets the provider's `CacheManager` and creates caches `dragonriderFeatures` (`Cache<String, Feature>`) and `dragonriderProperties` (`Cache<String, Property>`) if absent. Methods: `putFeature`, `getFeature`, `evictFeature`, `clearFeatures`, `putProperty`, `getProperty`, `evictProperty`, `clearProperties`, `listCachedFeatureNames`, `listCachedPropertyNames`, `getCacheProviderName`, `getFeaturesCache`, `getPropertiesCache`, `get/setCachingProvider`, `getCacheManager`; overridable `createCacheForFeatures/Properties`, `getFeatureCacheConfiguration`.
- `package-info.java` - package javadoc.

## Relations
- Depends on `javax.cache:cache-api`. Used by `org.dragonrider.store.RelicVaultRuneCoffer` / `PropertyStoreRuneCoffer`, and directly with core `DragonRiderCacheProxy`.

## Navigation
- [parent](../AGENTS.md)
