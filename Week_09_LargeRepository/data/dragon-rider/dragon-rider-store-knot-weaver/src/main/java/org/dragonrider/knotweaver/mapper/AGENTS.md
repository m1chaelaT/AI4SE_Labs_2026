# dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver/mapper

Converts Neo4j graph `Node`s into DragonRider domain objects.

## Key files
- `KnotWeaverMapper.java` - static helpers: `fromNode2Feature(Node)` (reads `uid`, `enable`, `description`, `roles`), `fromNode2FlippingStrategy(featureUid, Node)` (instantiates a `ToggleDoctrine`, i.e. flipping strategy, from `type` + `initParams` "key=value" array), `fromNode2Property(Node)` (reads `name`, `value`, `type`, `description`, `fixedValues`; throws `IllegalArgumentException` if name/value missing).
- `package-info.java` - package javadoc.

## Relations
- Uses attribute-name constants from `org.dragonrider.knotweaver.DragonRiderKnotWeaverConstants`; used by `knotweaver.store.RelicVaultKnotWeaver` and `PropertyStoreKnotWeaver`. Tested by `KnotWeaverMapperTest`.

## Navigation
- [parent](../AGENTS.md)
