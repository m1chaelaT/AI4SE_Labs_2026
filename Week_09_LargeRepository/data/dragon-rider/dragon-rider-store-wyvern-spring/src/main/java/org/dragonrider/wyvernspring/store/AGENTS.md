# dragon-rider-store-wyvern-spring/src/main/java/org/dragonrider/wyvernspring/store

Elasticsearch store implementations.

## Key files
- `RelicVaultWyvernSpring.java` - `extends AbstractRelicVault`; ctors `()`, `(connection)`, `(connection, xmlFile)` (imports features from XML). Full feature API incl. groups, roles, `clear`, `createSchema`.
- `PropertyStoreWyvernSpring.java` - `extends AbstractPropertyStore`; ctors `(connection)`, `(connection, xmlFile)`; `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`.
- `EventRepositoryWyvernSpring.java` - `extends AbstractEventRepository`; `saveEvent`, `getEventByUUID`, hit counts (feature/host/user/source), `getFeatureUsageHistory`, `searchFeatureUsageEvents`, `getAuditTrail`, `purgeFeatureUsage`, `purgeAuditTrail`, `createSchema`.

## Relations
All use `../WyvernSpringConnection` and `../WyvernSpringQueryBuilder`. Tested in `src/test/java/org/dragonrider/wyvernspring/store`.

## Navigation
- [parent](../AGENTS.md)
