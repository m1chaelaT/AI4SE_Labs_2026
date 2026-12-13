# dragon-rider-store-knot-weaver

Storage backend for the **Neo4j** graph database ("KnotWeaver" is the obfuscated name of Neo4j; the pom depends on `org.neo4j:neo4j`). Implements a FeatureStore (`RelicVaultKnotWeaver`) and a PropertyStore (`PropertyStoreKnotWeaver`) using Cypher queries against a `GraphDatabaseService`. No EventRepository.

## Graph model
- Nodes (labels): `DRAGONRIDER_FEATURE` (`uid`, `enable`, `description`, `roles[]`), `DRAGONRIDER_FEATURE_GROUP` (`name`), `DRAGONRIDER_PROPERTY` / `DRAGONRIDER_FEATURE_PROPERTY` (`name`, `value`, `type`, `fixedValues[]`), `DRAGONRIDER_FLIPPING_STRATEGY` (`type`, `initParams[]`).
- Relationships: `(feature)-[:MEMBER_OF]->(group)`, `(property)-[:PROPERTY_OF]->(feature)`, `(strategy)-[:STRATEGY_OF]->(feature)`.
- `README.md` documents sample Cypher queries for creating this model.

## Build coordinates
- artifactId `dragon-rider-store-knot-weaver` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), Java 1.8.
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `org.neo4j:neo4j:${version.knot-weaver}`.
- Test deps: `neo4j-io` and `neo4j-kernel` test-jars, `spring-test`, `hamcrest-all` 1.3, `dragon-rider-test`, `junit`, `mockito-all`, logging.
- Build: `maven-failsafe-plugin` (integration-test/verify); extra Neo4j Maven repositories declared.

## Main classes
- `org.dragonrider.knotweaver.store.RelicVaultKnotWeaver` - FeatureStore (CRUD, roles, groups, `createSchema`).
- `org.dragonrider.knotweaver.store.PropertyStoreKnotWeaver` - PropertyStore.
- `org.dragonrider.knotweaver.mapper.KnotWeaverMapper` - Node to `Feature` / `Property` / `ToggleDoctrine`.
- `org.dragonrider.knotweaver.DragonRiderKnotWeaverConstants`, `...Labels`, `...RelationShips` - model and Cypher constants.

## Testing
- Unit tests use an impermanent in-memory Neo4j, no server needed: `mvn -pl dragon-rider-store-knot-weaver test` (don't run during doc tasks).
- Contract suites `RelicVaultTestSupport` / `PropertyStoreTestSupport` come from `dragon-rider-test`.

## Folder map
- [src/main/java/org/dragonrider/knotweaver](src/main/java/org/dragonrider/knotweaver/AGENTS.md) - model constants
  - [store](src/main/java/org/dragonrider/knotweaver/store/AGENTS.md), [mapper](src/main/java/org/dragonrider/knotweaver/mapper/AGENTS.md)
- [src/test/java/org/dragonrider/knotweaver](src/test/java/org/dragonrider/knotweaver/AGENTS.md) - tests
- [src/test/resources](src/test/resources/AGENTS.md) - fixtures

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
