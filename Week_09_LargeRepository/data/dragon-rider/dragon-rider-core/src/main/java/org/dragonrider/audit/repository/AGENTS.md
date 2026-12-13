# dragon-rider-core/src/main/java/org/dragonrider/audit/repository

Persistence abstraction for audit/usage `Event`s plus the in-memory and JDBC implementations shipped in core.

## Key files
- `EventRepository.java` – interface: `saveEvent(Event)`, `getEventByUUID`, `searchFeatureUsageEvents`, `getAuditTrail`, `get*HitCount` (feature/host/user/source), `get*PieChart` / `get*BarChart`, `getFeatureUsageHistory(query, TimeUnit)`, `purgeAuditTrail`, `purgeFeatureUsage`, `createSchema()`.
- `AbstractEventRepository.java` – shared logic: chart building from hit counts, JSON serialization.
- `InMemoryEventRepository.java` – bounded in-memory event storage (default repository of `DragonRider`).
- `SettlementLedger.java` – JDBC (`DataSource`) implementation (FF4J's JdbcEventRepository), table `DRAGONRIDER_AUDIT` (see `src/main/resources/schema-ddl.sql`), uses `store.JdbcQueryBuilder` and `store.JdbcEventMapper`.

## Relations
- Fed asynchronously by `audit.EventPublisher` / `EventWorker`.
- Extended by store modules (`dragon-rider-store-*`) and `store.kv.KeyValueEventRepository`.
- Tests: `src/test/java/org/dragonrider/test/audit`.

## Navigation
- [parent](../AGENTS.md)
