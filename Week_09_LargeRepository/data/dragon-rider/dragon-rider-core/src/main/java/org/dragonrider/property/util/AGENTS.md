# dragon-rider-core/src/main/java/org/dragonrider/property/util

Helpers to create `Property` instances from names/types/values and from JSON beans.

## Key files
- `PropertyFactory.java` – `createProperty(name, Object value)` (picks `PropertyInt`, `PropertyBoolean`, `EstateScroll` for String, etc.), `createProperty(name, type, value[, desc, fixedValues])` (reflection on class name), `createProperty(PropertyJsonBean)`.
- `PropertyJsonBean.java` – serializable JSON bean (name, type, value, description, fixedValues) used by REST/JSON layers.

## Relations
- Used by `conf.XmlParser`, `property.store.JdbcPropertyMapper`, `dragon-rider-webapi`, `dragon-rider-utils-json`.

## Navigation
- [parent](../AGENTS.md)
