# dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver

Root package of the Neo4j ("KnotWeaver") backend: graph model definitions (labels, relationship types, Cypher constants) plus `store` and `mapper` sub-packages.

## Key files
- `DragonRiderKnotWeaverConstants.java` - node attribute names (`uid`, `enable`, `roles`, `description`, `type`, `initParams`, `name`, `value`, `fixedValues`) and parameterised Cypher queries (`QUERY_CYPHER_EXISTS`, `QUERY_CYPHER_READ_FEATURE`, `QUERY_CYPHER_READ_ALL`, `QUERY_CYPHER_ENABLE`/`DISABLE`, `QUERY_CYPHER_ADDTO_GROUP`, `QUERY_READ_GROUPS`, `QUERY_CYPHER_UPDATE_PROPERTYVALUE`, ...).
- `DragonRiderKnotWeaverLabels.java` - enum implementing Neo4j `Label`: `DRAGONRIDER_FEATURE`, `DRAGONRIDER_FEATURE_GROUP`, `DRAGONRIDER_PROPERTY`, `DRAGONRIDER_FEATURE_PROPERTY`, `DRAGONRIDER_FLIPPING_STRATEGY`.
- `DragonRiderKnotWeaverRelationShips.java` - enum implementing `RelationshipType`: `STRATEGY_OF`, `MEMBER_OF`, `PROPERTY_OF`.
- `package-info.java` - package javadoc.

## Relations
- Depends on `org.neo4j.graphdb`. Consumed by `store` and `mapper`.

## Navigation
- [parent](../AGENTS.md)
- [mapper](mapper/AGENTS.md) - Node -> Feature/Property/strategy mapping.
- [store](store/AGENTS.md) - `RelicVaultKnotWeaver`, `PropertyStoreKnotWeaver`.
