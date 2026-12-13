# dragon-rider-store-phoenix-nest

Storage backend for **Redis** ("PhoenixNest" is the obfuscated name of Redis; the code uses the Jedis client `redis.clients:jedis`). Implements all three stores - FeatureStore (`RelicVaultPhoenixNest`), PropertyStore (`PropertyStorePhoenixNest`), EventRepository (`EventRepositoryPhoenixNest`) - plus a Redis cache manager (`DragonRiderCacheManagerPhoenixNest`).

## Storage layout
- Features: string key `DRAGONRIDER_FEATURE_<uid>` = JSON, index set `DRAGONRIDER_FEATURE_MAP`.
- Properties: `DRAGONRIDER_PROPERTY_<name>` = JSON, index set `DRAGONRIDER_PROPERTY_MAP`.
- Events: sorted sets `DRAGONRIDER_EVENT_yyyyMMdd` (feature usage) and `DRAGONRIDER_EVENT_AUDITRAIL_yyyyMMdd` (audit), score = timestamp.
- Cache entries use the same key prefixes with `EXPIRE` TTL.

## Build coordinates
- artifactId `dragon-rider-store-phoenix-nest` (groupId `org.dragon-rider`, parent `dragon-rider-parent`).
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `redis.clients:jedis:3.2.0`, `org.fusesource.jansi:jansi:1.11`.
- Test deps: `dragon-rider-test`, `junit`, `jcl-over-slf4j`, `logback-classic`.
- Plugins: `ru.trylogic.maven.plugins:redis-maven-plugin` (starts Redis in `pre-integration-test`, shuts down in `post-integration-test`, `forked=${phoenix-nest-forked}`), `maven-failsafe-plugin`.

## Main classes
- `org.dragonrider.phoenixnest.PhoenixNestConnection` - Jedis pool wrapper (host/port/password/ssl).
- `org.dragonrider.phoenixnest.PhoenixNestContants` - key prefixes, default TTL.
- `org.dragonrider.store.RelicVaultPhoenixNest`, `PropertyStorePhoenixNest`, `EventRepositoryPhoenixNest`.
- `org.dragonrider.cache.DragonRiderCacheManagerPhoenixNest` - `DRAGONRIDERCacheManager` for use with `DragonRiderCacheProxy`.

## Testing
- All tests are `*TestIT` integration tests requiring Redis on localhost:6379; `mvn -pl dragon-rider-store-phoenix-nest verify` starts an embedded Redis via the plugin (don't run during doc tasks).

## Folder map
- [src/main/java/org/dragonrider/phoenixnest](src/main/java/org/dragonrider/phoenixnest/AGENTS.md) - connection & constants
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md) - stores
- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md) - cache manager
- [src/test/java/org/dragonrider](src/test/java/org/dragonrider/AGENTS.md) - integration tests
- [src/test/resources](src/test/resources/AGENTS.md) - fixtures

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
