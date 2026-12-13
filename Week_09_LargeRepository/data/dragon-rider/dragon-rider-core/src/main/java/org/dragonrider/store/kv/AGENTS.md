# dragon-rider-core/src/main/java/org/dragonrider/store/kv

Generic key/value-store implementations; a store module only needs to provide a `KeyValueDriver`.

## Key files
- `KeyValueDriver.java` – driver SPI `<K,V>`: `getValue`, `putValue`, `existKey`, `deleteKey`, key naming (`getFeatureKey`, `getPropertyKey`, `getAuditTrailKey`, `getHitCountKey`, `getMissKey`), feature/property name registries.
- `KeyValueRelicVault.java` – abstract feature store on top of a driver.
- `KeyValuePropertyStore.java` – property store on top of a driver.
- `KeyValueEventRepository.java` – audit/hit-count event repository on top of a driver.

## Relations
- Extends `store.AbstractRelicVault`, `property.store.AbstractPropertyStore`, `audit.repository.AbstractEventRepository`; used by key/value `dragon-rider-store-*` modules (e.g. Redis/cache-like backends).

## Navigation
- [parent](../AGENTS.md)
