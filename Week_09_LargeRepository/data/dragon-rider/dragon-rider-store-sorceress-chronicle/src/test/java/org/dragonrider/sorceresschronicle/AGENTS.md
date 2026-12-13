# dragon-rider-store-sorceress-chronicle/src/test/java/org/dragonrider/sorceresschronicle

Tests for the Cassandra stores, designed to run against an embedded Cassandra (cassandra-unit, started on 127.0.0.1:9142). **All test classes are annotated `@Ignore`.**

## Key files
- `RelicVaultSorceressChronicleTest.java` - extends `RelicVaultTestSupport` (feature-store contract tests).
- `PropertyStoreSorceressChronicleTest.java` - extends `PropertyStoreTestSupport`.
- `EventRepositorySorceressChronicleTest.java` - extends `EventRepositoryTestSupport`.
- `SorceressChronicleTest.java` - tests constants, mapper, query builder and connection constructors / error cases.

Note: imports `org.cassandraunit.utils.EmbeddedSorceressChronicleServerHelper`, a renamed (obfuscated) form of cassandra-unit's `EmbeddedCassandraServerHelper`; it may not resolve against the real cassandra-unit jar.

## Navigation
- Parent: [dragonrider](../AGENTS.md)
