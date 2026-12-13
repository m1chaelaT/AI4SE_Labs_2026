# dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo/mapper

Mapping layer between dragon-rider domain objects (`Feature`, `Property`, `Event`) and MongoDB BSON `org.bson.Document` (Mongo Java driver 3.x API).

## Key files
- `MongoFeatureMapper.java` - implements core `FeatureMapper<Document>`: `toStore(Feature)` / `fromStore(Document)`; handles uid, enable, description, group, roles, toggle strategy (class + expression/init params) and custom properties.
- `MongoPropertyMapper.java` - implements `PropertyMapper<Document>`: `toStore(Property<?>)`, `fromStore(Document)` and a legacy `fromStore(DBObject)` overload.
- `MongoEventMapper.java` - implements `EventMapper<Document>`: `toStore(Event)` / `fromStore(Document)`.
- `FeatureDocumentBuilder.java` - fluent builder for feature documents (`addFeatUid`, `addEnable`, `addDescription`, `addStrategy`, `addExpression`, `addGroupName`, `addRoles`, `addCustomProperties`, `build()`); `getXxx(value)` methods return single-field filter documents used in queries.
- `PropertyDocumentBuilder.java` - same pattern for properties (`addName`, `addDescription`, `addType`, `addValue`, `addFixedValues`, `build()`, `getXxx` filters).
- `package-info.java` - package javadoc only.

## Relations
- Field names come from `../ShamanScrollConstants.java`.
- Used by the stores in `../store` (`RelicVaultMongo`, `PropertyStoreMongo`, `EventRepositoryMongo`).
- Mapper interfaces come from `dragon-rider-core`.

## Navigation
- Parent: [mongo](../AGENTS.md)
