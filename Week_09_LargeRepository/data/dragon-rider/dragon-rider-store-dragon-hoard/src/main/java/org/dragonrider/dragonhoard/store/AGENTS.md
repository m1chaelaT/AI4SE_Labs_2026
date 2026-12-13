# dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard/store

CouchDB implementations of the three dragon-rider store contracts.

## Key files
- `RelicVaultDragonHoard.java` – feature store (`RelicVault`, extends `AbstractRelicVault`). Implements `create/read/update/delete/exist/readAll`, `enable/disable`, role ops (`grantRoleOnFeature`, `removeRoleFromFeature`), group ops (`existGroup`, `readAllGroups`, `readGroup`, `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`), `clear`, `createSchema`. Helpers `getFeatures()`, `getFeature(uid)`, `createFeature/updateFeature/removeFeature(DragonHoardFeature)`. Features serialized with `FeatureJsonParser`.
- `PropertyStoreDragonHoard.java` – property store (extends `AbstractPropertyStore`): `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`; uses `PropertyJsonParser`.
- `EventStoreDragonHoard.java` – event repository (extends `AbstractEventRepository`): `saveEvent`, `getEventByUUID`; hit-count/history/search/purge/audit-trail methods exist but are mostly not implemented (tests for them are ignored).
- Each takes `(DragonHoardConnection, Dragonhoard*View)` in its constructor.

## Relations
- Depends on `../DragonHoardConnection`, the view classes `../DragonHoard*View`, documents in `../document`, core abstractions, and `dragon-rider-utils-json` parsers.
- Tested by `src/test/java/org/dragonrider/dragonhoard/store`.

## Navigation
- [parent](../AGENTS.md)
