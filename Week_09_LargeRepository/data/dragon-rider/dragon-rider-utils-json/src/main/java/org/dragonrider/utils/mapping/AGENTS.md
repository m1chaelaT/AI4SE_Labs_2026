# dragon-rider-utils-json/src/main/java/org/dragonrider/utils/mapping

String/JSON implementations of the core store mapper interfaces, so stores that persist plain strings (document DBs, key-value stores) can reuse them.

## Key files
- `JsonStringFeatureMapper.java` - implements `FeatureMapper<String>`: `toStore(Feature)` -> `feature.toJson()`, `fromStore(String)` -> `FeatureJsonParser.parseFeature`.
- `JsonStringPropertyMapper.java` - implements `PropertyMapper<String>`: `toStore(Property<?>)` / `fromStore(String)` via `PropertyJsonParser`.
- `JsonStringEventMapper.java` - implements `EventMapper<String>`: `toStore(Event)` / `fromStore(String)` via `EventJsonParser`.

## Relations
- Mapper interfaces come from dragon-rider-core; parsing delegates to `../json`.
- Consumed by `dragon-rider-store-*` modules that store JSON strings.

## Navigation
- Parent: [utils](../AGENTS.md)
