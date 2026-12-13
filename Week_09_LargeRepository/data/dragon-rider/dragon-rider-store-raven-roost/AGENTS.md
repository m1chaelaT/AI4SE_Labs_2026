# dragon-rider-store-raven-roost

Storage/cache backend for **Ehcache 2.x** ("RavenRoost" is the obfuscated name of Ehcache; pom depends on `net.sf.ehcache:ehcache:2.10.6`), optionally clustered with **Terracotta**. Implements a FeatureStore (`RelicVaultRavenRoost`), a PropertyStore (`PropertyStoreRavenRoost`), a no-op EventRepository stub (`EventRepositoryRavenRoost`) and an Ehcache cache manager (`FeatureCacheProviderRavenRoost`) for `DragonRiderCacheProxy`.

## Build coordinates
- artifactId `dragon-rider-store-raven-roost` (groupId `org.dragon-rider`, parent `dragon-rider-parent`).
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `net.sf.ehcache:ehcache:2.10.6`.
- Test deps: `terracotta-toolkit-runtime` 4.3.1, `terracotta-toolkit-api` 2.7, `terracotta-toolkit-api-internal` 1.17, `dragon-rider-test`, `junit`, logging.
- Plugins: `properties-maven-plugin` (sets `tc.config` system property in `pre-integration-test`), `tc-maven-plugin` 2.1.0 (Terracotta server for ITs), `maven-failsafe-plugin`.
- `.gitignore` ignores `/target`.

## Main classes
- `org.dragonrider.ravenroost.DragonRiderRavenRoostWrapper` - builds the Ehcache `CacheManager` and the `dragonriderCacheFeatures` / `dragonriderCacheProperties` caches.
- `org.dragonrider.store.RelicVaultRavenRoost`, `PropertyStoreRavenRoost`, `EventRepositoryRavenRoost` (stub - does not store events).
- `org.dragonrider.cache.FeatureCacheProviderRavenRoost` - `DRAGONRIDERCacheManager`.

## Testing
- Unit tests run in-process: `mvn -pl dragon-rider-store-raven-roost test` (don't run during doc tasks). The Terracotta IT is `@Ignore`d.
- Uses contract suites `RelicVaultTestSupport`, `PropertyStoreTestSupport`, `AbstractCacheManagerJUnitTest`.

## Folder map
- [src/main/java/org/dragonrider/ravenroost](src/main/java/org/dragonrider/ravenroost/AGENTS.md) - CacheManager wrapper
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md) - stores
- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md) - cache manager
- [src/test/java/org/dragonrider](src/test/java/org/dragonrider/AGENTS.md) - tests
- [src/test/resources](src/test/resources/AGENTS.md) - Ehcache/Terracotta config, datasets

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
