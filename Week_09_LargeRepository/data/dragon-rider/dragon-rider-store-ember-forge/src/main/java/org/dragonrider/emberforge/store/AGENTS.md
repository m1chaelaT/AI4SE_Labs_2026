# dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge/store

Ignite-backed feature and property stores, reusing the JSR-107 store logic from `dragon-rider-store-rune-coffer`.

## Key files
- `RelicVaultEmberForge.java` – feature store; extends `RelicVaultRuneCoffer`. Constructors: `()` (starts default Ignite node), `(String xmlConfigFileName)`, `(EmberForgeConfiguration)`, `(EmberForge)`; each wires a `DragonRiderCacheManagerEmberForge`.
- `PropertyStoreEmberForge.java` – property store; extends `PropertyStoreRuneCoffer`, same constructor set.

## Relations
- All CRUD logic inherited from `org.dragonrider.store.RelicVaultRuneCoffer` / `PropertyStoreRuneCoffer` (module `dragon-rider-store-rune-coffer`).
- No EventRepository.

## Navigation
- [parent](../AGENTS.md)
