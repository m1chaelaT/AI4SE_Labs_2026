# dragon-rider-store-sorceress-chronicle

Storage backend that persists dragon-rider features, properties and audit events in **Apache Cassandra** via the DataStax Java driver and CQL. "SorceressChronicle" is the obfuscated name for Cassandra; this corresponds to FF4J's `ff4j-store-cassandra`.

## Maven
- artifactId: `dragon-rider-store-sorceress-chronicle` (jar), parent `org.dragon-rider:dragon-rider-parent:1.8.3`.
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json` (JSON (de)serialization of strategies/properties), `com.datastax.cassandra:cassandra-driver-core:3.5.1`.
- Test dependencies: `dragon-rider-test`, JUnit 4, logback / jcl-over-slf4j, `org.cassandraunit:cassandra-unit:3.0.0.1`.
- A `cassandra-maven-plugin` build section is present but commented out.
- `.toDelete` is an empty marker file at the module root.

## Main classes (package `org.dragonrider.sorceresschronicle`)
- `SorceressChronicleConnection` - Cluster/Session wrapper, keyspace creation (default keyspace `dragonrider`, RF 3, host 127.0.0.1:9042).
- `SorceressChronicleQueryBuilder` - CQL generation; `SorceressChronicleMapper` - `Row` -> Feature/Property/Event; `SorceressChronicleConstants` - table/column names.
- `store.RelicVaultSorceressChronicle` (FeatureStore), `store.PropertyStoreSorceressChronicle` (PropertyStore), `store.EventRepositorySorceressChronicle` (EventRepository, with optional TTL).
- Tables: `features`, `properties`, `audit` (see `src/main/resources/ddl-create.-cql.sql`).

Typical usage: `conn = new SorceressChronicleConnection(host, port); conn.createKeySpace(); store = new RelicVaultSorceressChronicle(conn); store.createSchema();`

## Testing
- `mvn -pl dragon-rider-store-sorceress-chronicle test`. All tests are `@Ignore`d; to run them remove `@Ignore` and use an embedded Cassandra (cassandra-unit, port 9142) or a real cluster. The helper class import name is obfuscated and may need fixing.

## Navigation
- Parent: [repo root](../AGENTS.md)
- [src](src/AGENTS.md)
  - [main/java/.../sorceresschronicle](src/main/java/org/dragonrider/sorceresschronicle/AGENTS.md) and its [store](src/main/java/org/dragonrider/sorceresschronicle/store/AGENTS.md)
  - [main/resources](src/main/resources/AGENTS.md) - CQL DDL
  - [test/java/.../sorceresschronicle](src/test/java/org/dragonrider/sorceresschronicle/AGENTS.md), [test/resources](src/test/resources/AGENTS.md)
