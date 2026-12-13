# dragon-rider-store-council-seal/src/main/java/org/dragonrider/councilseal/store

Consul-backed store implementations (feature store and property store), built on the generic key/value store base classes from core.

## Key files
- `RelicVaultCouncilSeal.java` – feature store (`RelicVault` = FF4J `FeatureStore`). Extends `KeyValueRelicVault<String>`; features are serialized as JSON via `JsonStringFeatureMapper`. Constructors: `()` and `(CouncilSealConnection)`.
- `PropertyStoreCouncilSeal.java` – property store. Extends `KeyValuePropertyStore<String>`; properties serialized via `JsonStringPropertyMapper`. Constructors: `()` and `(CouncilSealConnection)`.
- `package-info.java` – package Javadoc only (text still says "JSR107", copied from the cache module).

## Relations
- All CRUD logic lives in core's `org.dragonrider.store.kv.KeyValueRelicVault` / `KeyValuePropertyStore`; these classes only plug in the driver (`../CouncilSealConnection`) and a JSON mapper from `dragon-rider-utils-json`.
- No EventRepository is implemented in this module.
- Tested by `src/test/java/org/dragonrider/cache/store`.

## Navigation
- [parent](../AGENTS.md)
