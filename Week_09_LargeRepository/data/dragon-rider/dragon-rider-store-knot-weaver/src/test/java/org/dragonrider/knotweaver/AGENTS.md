# dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver

JUnit 4 tests running against an in-memory Neo4j (`TestGraphDatabaseFactory().newImpermanentDatabaseBuilder()` from neo4j kernel test-jar); no external server needed.

## Key files
- `RelicVaultKnotWeaverTest.java` - extends `RelicVaultTestSupport` (shared FeatureStore contract from `dragon-rider-test`) for `RelicVaultKnotWeaver`; seeds graph data via Cypher.
- `RelicVaultKnotWeaverLimitTest.java` - edge cases: default init, deleting last group element, changing group, `GroupNotFoundException`.
- `RelicVaultKnotWeaverSchemaTest.java` - tests `createSchema()`.
- `PropertyStoreKnotWeaverTest.java` - extends `PropertyStoreTestSupport` for `PropertyStoreKnotWeaver`.
- `KnotWeaverMapperTest.java` - tests `KnotWeaverMapper` error cases (missing name/value).

## Navigation
- [parent](../AGENTS.md)
