# dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider/store

Redis-backed implementations of the three DragonRider store interfaces. Objects are stored as JSON strings (`Feature.toJson()`, `Property.toJson()`, Jackson for events).

## Key files
- `RelicVaultPhoenixNest.java` - FeatureStore (extends `AbstractRelicVault`). Key per feature `DRAGONRIDER_FEATURE_<uid>` plus a set `DRAGONRIDER_FEATURE_MAP` of uids. Constructors: default, `(PhoenixNestConnection)`, `(host, port[, password], xmlFile)`, `(xmlFile)` (imports features from XML). Methods: `exist`, `create`, `read`, `readAll`, `update`, `delete`, `enable`/`disable`, role grant/remove, group operations (computed over `readAll`), `clear`, `getJedis`.
- `PropertyStorePhoenixNest.java` - PropertyStore (extends `AbstractPropertyStore`); keys `DRAGONRIDER_PROPERTY_<name>` plus `DRAGONRIDER_PROPERTY_MAP`; same constructor pattern; `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`.
- `EventRepositoryPhoenixNest.java` - EventRepository (extends `AbstractEventRepository`). `saveEvent` does `ZADD` into a per-day sorted set `DRAGONRIDER_EVENT_[AUDITRAIL_]yyyyMMdd` scored by timestamp; `getEventByUUID`, hit-count queries (`getFeatureUsageHitCount`, `getHostHitCount`, `getUserHitCount`, `getSourceHitCount`), `getFeatureUsageHistory`, `searchFeatureUsageEvents`, `getAuditTrail`, `purgeAuditTrail`, `purgeFeatureUsage`; `UPPER_LIMIT = 50000`; `createSchema` is a no-op.
- `package-info.java` - package javadoc.

## Relations
- Uses `org.dragonrider.phoenixnest.PhoenixNestConnection` / `PhoenixNestContants`; core abstractions from `dragon-rider-core`; JSON parsing via `dragon-rider-utils-json`.

## Navigation
- [parent](../AGENTS.md)
