# dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store

Spring JDBC implementations of the three DragonRider stores.

## Key files
- `TreasuryLedger.java` - feature store (`AbstractRelicVault`, `@Repository`, `@Transactional` writes). Methods: `exist/create/read/readAll/update/delete/enable/disable`, `grantRoleOnFeature`, `removeRoleFromFeature`, group ops (`enableGroup`, `disableGroup`, `existGroup`, `readGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`), `createSchema()` (features, custom properties, roles tables), `clear()`, `setDataSource`, `getJdbcTemplate`, `get/setQueryBuilder`.
- `CustodyLedger.java` - property store (`AbstractPropertyStore`): `existProperty`, `createProperty`, `readProperty`, `updateProperty(name,value)` / `updateProperty(Property)`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`, `isTableExist(tableName)` (via `DatabaseMetaData`).
- `AuditLedger.java` - event repository (`AbstractEventRepository`): `saveEvent`, `getEventByUUID`, `getFeatureUsageHitCount`, `getHostHitCount`, `getUserHitCount`, `getSourceHitCount`, `getFeatureUsageHistory`, `searchFeatureUsageEvents`, `getAuditTrail`, `purgeAuditTrail`, `purgeFeatureUsage`, `createSchema`.
- `package-info.java` - package javadoc ("persist data into RDBMS through JDBC").

## Relations
SQL comes from core `org.dragonrider.store.JdbcQueryBuilder`; result mapping from `rowmapper/*`; hit counts via `dto/HitCountDto`. Tested in `src/test/java/org/dragonrider/test/store`.

## Navigation
- [parent](../AGENTS.md)
- [dto](dto/AGENTS.md)
- [rowmapper](rowmapper/AGENTS.md)
