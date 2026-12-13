# dragon-rider-store-storm-forge/src/main/java/org/dragonrider/stormforge

Hazelcast ("StormForge") integration: a JCache cache manager backed by an embedded Hazelcast instance, plus the stores in `store`.

## Key files
- `CacheManagerStormForge.java` - `extends DragonRiderRuneCofferManager` (from rune-coffer). Constructors: default (`XmlConfigBuilder().build()`), `(xmlConfigFileName, Properties)` using `ClasspathXmlConfig`, `(Config, Properties)` (sets system properties if given). `initCachingProvider(className)` starts a Hazelcast instance and sets a `HazelcastServerCachingProvider`; `getStormForgeConfig()/setStormForgeConfig()`.

## Navigation
- Parent: [dragonrider](../AGENTS.md)
- [store](store/AGENTS.md) - RelicVaultStormForge, PropertyStoreStormForge
