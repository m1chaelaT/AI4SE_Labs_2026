# dragon-rider-store-sorceress-chronicle/src/main/java/org/dragonrider/sorceresschronicle

Root package of the Apache Cassandra ("SorceressChronicle") backend: connection management, CQL generation, row mapping and constants. Store classes live in `store`.

## Key files
- `SorceressChronicleConnection.java` - wraps DataStax driver `Cluster`/`Session`. Constructors: default (127.0.0.1:9042), (user, password), (host, port), (host, port, user, password), or an existing `Cluster`. Methods: `initSession()`, `getSession()`, `createKeySpace()` / `createKeySpace(name, replicationFactor)`, `dropSchema()`, `isColumnFamilyExist(name)`, `close()`, plus getters/setters (keySpace, replicationFactor, hostName, port, userName, userPassword).
- `SorceressChronicleQueryBuilder.java` - builds CQL strings/`Statement`s for keyspace-qualified tables: create/drop/truncate of `features`, `properties`, `audit`; feature CRUD, roles, groups; property CRUD; event insert (with TTL), hit-count and audit-trail queries from `EventQueryDefinition`.
- `SorceressChronicleMapper.java` - static `mapFeature(Row)`, `mapFeaturePermissions(Row)`, `mapProperty(Row)`, `mapEvent(Row)`; strategy and properties are parsed from JSON via `FeatureJsonParser` / `PropertyJsonParser` (dragon-rider-utils-json).
- `SorceressChronicleConstants.java` - keyspace default `dragonrider`, host `127.0.0.1`, ports (CQL native 9042, 7000/7001/7199/9160), default replication factor 3, admin login, table names `features`/`properties`/`audit`, column names, `CQL_CREATEKEYSPACE` template.

## Navigation
- Parent: [dragonrider](../AGENTS.md)
- [store](store/AGENTS.md) - RelicVault / PropertyStore / EventRepository implementations
