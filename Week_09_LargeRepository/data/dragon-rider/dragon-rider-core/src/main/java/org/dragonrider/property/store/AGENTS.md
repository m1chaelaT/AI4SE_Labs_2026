# dragon-rider-core/src/main/java/org/dragonrider/property/store

Property store contract (CRUD on typed `Property` objects) and its in-memory and JDBC implementations.

## Key files
- `PropertyStore.java` – interface: `existProperty`, `createProperty`, `readProperty(name[, default])`, `updateProperty(name, value)` / `updateProperty(Property)`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `importProperties`, `isEmpty`, `clear`, `createSchema`.
- `AbstractPropertyStore.java` – shared logic (default import, JSON, `toString`, XML loading).
- `InMemoryPropertyStore.java` – map-based store, can be initialised from an XML file (default store of `DragonRider`).
- `EstateLedger.java` – JDBC (`DataSource`) property store (FF4J JdbcPropertyStore), tables `DRAGONRIDER_PROPERTIES` / `DRAGONRIDER_CUSTOM_PROPERTIES`.
- `JdbcPropertyMapper.java` – maps `ResultSet` rows to `Property` via `PropertyFactory`.

## Relations
- Wrapped by `cache.DragonRiderCacheProxy` and `audit.proxy.PropertyStoreAuditProxy`; extended by `store.kv.KeyValuePropertyStore` and `dragon-rider-store-*` modules.
- Tests: `src/test/java/org/dragonrider/test/property`.

## Navigation
- [parent](../AGENTS.md)
