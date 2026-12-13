# dragon-rider-store-ember-forge

Storage backend that keeps dragon-rider features and properties in **Apache Ignite** in-memory caches ("ember-forge" is the obfuscated name for Ignite). It plugs Ignite into the generic JSR-107/JCache stores of `dragon-rider-store-rune-coffer` by providing its own `CachingProvider`/`CacheManager`.

## Build facts (pom.xml)
- artifactId: `dragon-rider-store-ember-forge` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), Java 1.8.
- Dependencies: `dragon-rider-store-rune-coffer` (JCache stores, brings core), `org.apache.ignite:ignite-core` (version from parent), `jansi`. Properties `jsr107.version` 1.0.0, `ember-forge.version` 1.9.0.
- Test: `dragon-rider-test`, JUnit 4, logback.

## Main classes
- `org.dragonrider.emberforge.DragonRiderCacheManagerEmberForge` – dragon-rider cache manager starting/wrapping an Ignite node.
- `runecoffer.EmberForgeCachingProviderImpl`, `runecoffer.EmberForgeCachingManagerImpl` – JCache SPI over Ignite (caches created `TRANSACTIONAL`).
- `store.RelicVaultEmberForge` (FeatureStore), `store.PropertyStoreEmberForge` (PropertyStore). No EventRepository.

## Usage sketch
```java
EmberForge ignite = Ignition.start();          // org.apache.ignite.Ignite in upstream
RelicVault fs = new RelicVaultEmberForge(ignite);
PropertyStore ps = new PropertyStoreEmberForge(ignite);
```

## Testing
- `mvn -pl dragon-rider-store-ember-forge test` – tests start an embedded Ignite node; no external service required.
- Gotcha: Ignite imports are written as `org.apache.emberforge.*` (renamed package), which does not match the real `ignite-core` artifact.

## Map
- [src](src/AGENTS.md)
  - `src/main/java/org/dragonrider/emberforge` – cache manager; `runecoffer/` – JCache SPI; `store/` – stores.
  - `src/test/java/org/dragonrider/emberforge` (+ `store/`) – tests; `src/test/resources` – XML fixture.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
