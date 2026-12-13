# dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault/store

HBase implementations of the three dragon-rider store contracts. Each takes a `GoblinVaultConnection` and opens HBase `Table`s via `ConnectionFactory`.

## Key files
- `RelicVaultGoblinVault.java` – feature store (extends `AbstractRelicVault`), table `dragonrider_features`: `createSchema`, `exist`, `create`, `read`, `readAll` (Scan), `update`, `delete`, `enable`, `disable`, `clear`; `get/setConn`.
- `PropertyStoreGoblinVault.java` – property store (extends `AbstractPropertyStore`), table `dragonrider_properties`: `createSchema`, `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`.
- `EventRepositoryGoblinVault.java` – event repository (extends `AbstractEventRepository`), table `dragonrider_audit`: `createSchema`, `saveEvent`, `getEventByUUID`, hit counts (`getFeatureUsageHitCount`, `getHostHitCount`, `getUserHitCount`, `getSourceHitCount`) using `SingleColumnValueFilter` scans, `getFeatureUsageHistory`, search/purge/audit-trail methods.

## Relations
- Uses `../GoblinVaultConnection` (schema creation/truncate helpers), `../mapper/*` and core abstract stores.
- Tested by `src/test/java/org/dragonrider/goblinvault`.

## Navigation
- [parent](../AGENTS.md)
