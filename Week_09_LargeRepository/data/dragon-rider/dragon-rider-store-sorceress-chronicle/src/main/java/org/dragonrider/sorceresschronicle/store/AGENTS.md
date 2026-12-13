# dragon-rider-store-sorceress-chronicle/src/main/java/org/dragonrider/sorceresschronicle/store

Apache Cassandra implementations of the three dragon-rider stores. Each takes a `SorceressChronicleConnection` and generates CQL through `SorceressChronicleQueryBuilder`.

## Key files
- `RelicVaultSorceressChronicle.java` - feature store (`extends AbstractRelicVault`). `createSchema()` creates the `features` table and a GROUPNAME index; implements `exist`, `enable/disable`, `create` (strategy serialized via `JsonUtils.toggledoctrineAsJson`), `read`, `readAll`, `update`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, group ops (`enableGroup`, `disableGroup`, `existGroup`, `readGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`), `clear`; getters/setters for `conn`, `builder`.
- `PropertyStoreSorceressChronicle.java` - property store (`extends AbstractPropertyStore`): `createSchema`, `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`.
- `EventRepositorySorceressChronicle.java` - event repository (`extends AbstractEventRepository`): `createSchema` (audit table), `saveEvent` (optional `ttl` in seconds for expiring columns, default -1 = none), `getEventByUUID`, hit counts (feature usage, user, host, source), `getAuditTrail`, `searchFeatureUsageEvents`, `getFeatureUsageHistory`, `purgeFeatureUsage`, `purgeAuditTrail`.

## Relations
- Uses `../SorceressChronicleConnection`, `../SorceressChronicleQueryBuilder`, `../SorceressChronicleMapper`, `../SorceressChronicleConstants`.
- Base classes from `dragon-rider-core`; JSON helpers from `dragon-rider-utils-json`.

## Navigation
- Parent: [sorceresschronicle](../AGENTS.md)
