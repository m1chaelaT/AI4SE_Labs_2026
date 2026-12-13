# dragon-rider-store-raven-roost/src/main/java/org/dragonrider/store

Ehcache-backed stores: features and properties live as `Element`s in Ehcache caches (in-memory, or clustered through Terracotta).

## Key files
- `RelicVaultRavenRoost.java` - FeatureStore (extends `AbstractRelicVault`). Constructors: default, `(net.sf.ehcache.config.Configuration)`, `(String xmlRavenRoostConfig)`. Methods: `exist`, `create`, `read`, `readAll`, `update`, `delete`, `enable`/`disable`, role grant/remove, group operations (`readGroup`, `existGroup`, `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`) computed by scanning the cache, `clear`.
- `PropertyStoreRavenRoost.java` - PropertyStore (extends `AbstractPropertyStore`), same constructors; `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`.
- `EventRepositoryRavenRoost.java` - EventRepository stub (extends `AbstractEventRepository`): every method is a no-op returning `false`/`null`; events are NOT persisted.
- `package-info.java` - package javadoc.

## Relations
- Uses `ravenroost.DragonRiderRavenRoostWrapper`; core abstractions from `dragon-rider-core`.

## Navigation
- [parent](../AGENTS.md)
