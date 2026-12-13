# dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo/store

MongoDB implementations of the three dragon-rider persistence contracts, built on the Mongo Java driver 3.x (`MongoClient`, `MongoDatabase`, `MongoCollection<Document>`).

## Key files
- `RelicVaultMongo.java` - feature store (`extends AbstractRelicVault`, i.e. FF4J `FeatureStore`). Constructors take a `MongoClient` (+ db name, collection name), a `MongoDatabase`, or a `MongoCollection<Document>` (optionally + XML file to import at startup). Implements `enable/disable`, `exist`, `create`, `read`, `readAll`, `update`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, group ops (`existGroup`, `readAllGroups`, `readGroup`, `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`), `clear`, `createSchema`, `getFeaturesCollection`. Updates use `$set`.
- `PropertyStoreMongo.java` - property store (`extends AbstractPropertyStore`): `existProperty`, `createProperty`, `readProperty`, `updateProperty` (by name/value or Property), `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`, `getPropertiesCollection`. Same constructor variants as above.
- `EventRepositoryMongo.java` - event/audit repository (`extends AbstractEventRepository`). Only `saveEvent` (insertOne) and `createSchema` are real; all query/purge methods (`getFeatureUsageHitCount`, `getFeatureUsageHistory`, `searchFeatureUsageEvents`, `getAuditTrail`, hit counts, purges, `getEventByUUID`) are stubs returning empty results / null.
- `package-info.java` - package javadoc only.

Defaults: database `dragonrider`, collections `dragonrider_feature`, `dragonrider_property`, `dragonrider_event` (see `ShamanScrollConstants`).

## Relations
- Uses mappers/builders from `../mapper` and constants from `../ShamanScrollConstants.java`.
- Abstract bases and exceptions (`FeatureNotFoundException`, `GroupNotFoundException`, ...) come from `dragon-rider-core`.
- Tested by `src/test/java/org/dragonrider/test/store`.

## Navigation
- Parent: [mongo](../AGENTS.md)
