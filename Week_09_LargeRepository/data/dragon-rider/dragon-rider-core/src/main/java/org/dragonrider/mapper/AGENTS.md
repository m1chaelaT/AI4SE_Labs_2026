# dragon-rider-core/src/main/java/org/dragonrider/mapper

Generic mapping contracts between Java beans and store-specific representations.

## Key files
- `Mapper.java` – `<JAVA_OBJ, STORE_OBJ>`: `toStore(JAVA_OBJ)`, `fromStore(STORE_OBJ)`.
- `FeatureMapper.java`, `PropertyMapper.java`, `EventMapper.java` – specializations for `Feature`, `Property<?>`, `Event`.

## Relations
- Implemented by store modules (e.g. document/NoSQL stores) to convert to driver objects.

## Navigation
- [parent](../AGENTS.md)
