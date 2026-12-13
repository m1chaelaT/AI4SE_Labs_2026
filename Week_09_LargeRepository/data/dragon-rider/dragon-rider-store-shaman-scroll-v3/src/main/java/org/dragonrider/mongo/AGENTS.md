# dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo

Root package of the MongoDB ("ShamanScroll") backend: constants plus the `mapper` and `store` sub-packages.

## Key files
- `ShamanScrollConstants.java` - default db name (`dragonrider`), collection names (`dragonrider_feature`, `dragonrider_property`, `dragonrider_event`), document field names (`_id`, `enable`, `description`, `strategy`, `expression`, `groupname`, `customProperties`, `roles`, `name`, `type`, `value`, `fixedValues`) and `MONGO_SET = "$set"`.

## Relations
- `store` depends on `mapper`; both depend on the constants here and on `dragon-rider-core`.

## Navigation
- Parent: [dragonrider](../AGENTS.md)
- [mapper](mapper/AGENTS.md) - Document <-> Feature/Property/Event mappers and builders
- [store](store/AGENTS.md) - RelicVaultMongo, PropertyStoreMongo, EventRepositoryMongo
