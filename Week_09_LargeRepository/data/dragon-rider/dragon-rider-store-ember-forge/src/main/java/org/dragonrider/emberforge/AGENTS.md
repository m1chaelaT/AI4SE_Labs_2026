# dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge

Root package of the Apache Ignite ("ember-forge") backend: the dragon-rider cache manager bound to an Ignite node.

## Key files
- `DragonRiderCacheManagerEmberForge.java` – extends `DragonRiderRuneCofferManager` (JSR-107 cache manager from rune-coffer). Constructors start Ignite via `Ignition.start()`, `Ignition.start(xmlConfigFileName)`, from an `EmberForgeConfiguration`, or accept an existing `EmberForge`. Overrides `initCachingProvider(className)` to return `EmberForgeCachingProviderImpl`; `getEmberForge()/setEmberForge()`.

## Relations
- Imports Ignite as `org.apache.emberforge.*` (renamed `org.apache.ignite` package by the fork's obfuscation).
- Used by `store/`; delegates JCache SPI to `runecoffer/`.

## Navigation
- [parent](../AGENTS.md)
- [runecoffer](runecoffer/AGENTS.md)
- [store](store/AGENTS.md)
