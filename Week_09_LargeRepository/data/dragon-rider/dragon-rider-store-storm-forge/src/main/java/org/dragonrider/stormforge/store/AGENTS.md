# dragon-rider-store-storm-forge/src/main/java/org/dragonrider/stormforge/store

Hazelcast-backed feature and property stores. They add no logic of their own: they extend the JCache (JSR-107) stores from `dragon-rider-store-rune-coffer` and plug in `CacheManagerStormForge`.

## Key files
- `RelicVaultStormForge.java` - `extends RelicVaultRuneCoffer` (FeatureStore). Constructors: default (default Hazelcast XML config), `(xmlConfigFileName, systemProperties)`, `(com.hazelcast.config.Config, systemProperties)`; the `(CacheManagerStormForge)` constructor is private.
- `PropertyStoreStormForge.java` - `extends PropertyStoreRuneCoffer` (PropertyStore). Same constructors, plus a public `(CacheManagerStormForge)` one.

## Relations
- All CRUD behaviour is inherited from `dragon-rider-store-rune-coffer` (`org.dragonrider.store.*RuneCoffer`).
- Uses `../CacheManagerStormForge.java`.

## Navigation
- Parent: [stormforge](../AGENTS.md)
