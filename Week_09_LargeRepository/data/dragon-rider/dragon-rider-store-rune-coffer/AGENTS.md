# dragon-rider-store-rune-coffer

Storage/cache backend for **JCache (JSR-107)** ("RuneCoffer" is the obfuscated name of JCache; pom depends on `javax.cache:cache-api`). Provider-agnostic: works with any JSR-107 `CachingProvider` (tests use the JSR-107 RI and Ehcache 3; Hazelcast is also on the test classpath). Implements a FeatureStore (`RelicVaultRuneCoffer`), a PropertyStore (`PropertyStoreRuneCoffer`) and a cache manager (`DragonRiderRuneCofferManager`) for `DragonRiderCacheProxy`. No EventRepository.

## Build coordinates
- artifactId `dragon-rider-store-rune-coffer` (groupId `org.dragon-rider`, parent `dragon-rider-parent`).
- Dependencies: `dragon-rider-core`, `javax.cache:cache-api:1.1.1`.
- Test deps: `org.jsr107.ri:cache-ri-impl:1.0.0`, `org.ehcache:ehcache:3.8.1`, `com.hazelcast:hazelcast:3.12.4`, `dragon-rider-test`, `junit`, logging; also `jansi` 1.11.
- `.gitignore` ignores `/target`.

## Main classes
- `org.dragonrider.cache.DragonRiderRuneCofferManager` - creates/gets caches `dragonriderFeatures` and `dragonriderProperties` from a `CachingProvider` (by instance or class name).
- `org.dragonrider.store.RelicVaultRuneCoffer`, `PropertyStoreRuneCoffer` - stores on top of the manager.

## Testing
- In-process unit tests: `mvn -pl dragon-rider-store-rune-coffer test` (don't run during doc tasks). Contract suites from `dragon-rider-test` / core: `RelicVaultTestSupport`, `PropertyStoreTestSupport`, `AbstractCacheManagerJUnitTest`.

## Folder map
- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md) - cache manager
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md) - stores
- [src/test/java/org/dragonrider](src/test/java/org/dragonrider/AGENTS.md) - tests
- [src/test/resources](src/test/resources/AGENTS.md) - fixtures

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
