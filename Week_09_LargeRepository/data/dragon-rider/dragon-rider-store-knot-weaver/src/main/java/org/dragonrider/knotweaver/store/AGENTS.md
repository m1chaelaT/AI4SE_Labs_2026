# dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver/store

The Neo4j-backed store implementations (Cypher queries over an embedded/served `GraphDatabaseService`).

## Key files
- `RelicVaultKnotWeaver.java` - FeatureStore implementation (extends `AbstractRelicVault`; "RelicVault" = FeatureStore). Constructor takes `GraphDatabaseService`. Methods: `exist`, `create`, `read`, `readAll`, `update`, `delete`, `enable`/`disable`, `grantRoleOnFeature`/`removeRoleFromFeature`, group ops (`existGroup`, `readGroup`, `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`), `clear`, `createSchema` (indexes/constraints). Features are `DRAGONRIDER_FEATURE` nodes; strategies, custom properties and groups are linked nodes. Cypher strings partly built by concatenation, partly from constants.
- `PropertyStoreKnotWeaver.java` - PropertyStore implementation (extends `AbstractPropertyStore`) on `DRAGONRIDER_PROPERTY` nodes: `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`; `get/setGraphDb`.
- `package-info.java` - package javadoc.

## Relations
- Uses `DragonRiderKnotWeaverConstants`, `DragonRiderKnotWeaverLabels`, `DragonRiderKnotWeaverRelationShips` (parent package) and `mapper.KnotWeaverMapper`; core types from `dragon-rider-core` (`Feature`, `ToggleDoctrine`, `Property`, `AbstractRelicVault`, `AbstractPropertyStore`, exceptions).

## Navigation
- [parent](../AGENTS.md)
