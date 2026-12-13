# dragon-rider-store-storm-forge

Storage backend that keeps dragon-rider features and properties in **Hazelcast** (in-memory data grid, "StormForge"), accessed through the **JCache / JSR-107** API. It is a thin specialisation of `dragon-rider-store-rune-coffer` (the generic JCache store) that supplies a Hazelcast-backed `CachingProvider`. Corresponds to FF4J's `ff4j-store-hazelcast`.

## Maven
- artifactId: `dragon-rider-store-storm-forge` (jar), parent `org.dragon-rider:dragon-rider-parent:1.8.3`; compiled for Java 1.8.
- Dependencies: `dragon-rider-store-rune-coffer`, `com.hazelcast:hazelcast:3.5.3`, `org.fusesource.jansi:jansi:1.11`.
- Test dependencies: `dragon-rider-test`, JUnit 4, logback / jcl-over-slf4j.

## Main classes (package `org.dragonrider.stormforge`)
- `CacheManagerStormForge` - creates an embedded Hazelcast instance from a `Config` / classpath XML and exposes it as a JCache provider.
- `store.RelicVaultStormForge` (FeatureStore) and `store.PropertyStoreStormForge` (PropertyStore) - inherit all behaviour from the rune-coffer stores.
- No EventRepository implementation.

## Testing
- `mvn -pl dragon-rider-store-storm-forge test` - starts an embedded Hazelcast member (multicast join), no external server required.

## Navigation
- Parent: [repo root](../AGENTS.md)
- [src](src/AGENTS.md)
  - [main stormforge package](src/main/java/org/dragonrider/stormforge/AGENTS.md), [store](src/main/java/org/dragonrider/stormforge/store/AGENTS.md)
  - [test stormforge package](src/test/java/org/dragonrider/stormforge/AGENTS.md), [test store](src/test/java/org/dragonrider/stormforge/store/AGENTS.md), [test resources](src/test/resources/AGENTS.md)
