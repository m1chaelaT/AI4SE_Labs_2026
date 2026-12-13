# dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json

Jackson-based JSON (de)serialization helpers for core dragon-rider domain objects (Feature, Property, Event).

## Key files
- `DragonRiderCustomObjectMapper.java` - base class holding a lenient Jackson `ObjectMapper` (`defaultObjectMapper`): single quotes and unquoted field names allowed, unknown properties / null primitives ignored, empty beans allowed, date format `dd/MM/yyyy`. Extended by `DragonRiderJacksonMapper` in dragon-rider-webapi.
- `FeatureJsonParser.java` - static `parseFeature(json)`, `parseFeatureArray(json)`, `featureArrayToJson(Feature[])`, `parsePermissions(json)`, `parseFlipStrategy(uid, Map)` / `parseFlipStrategyAsJson(uid, json)` (builds a `ToggleDoctrine`, i.e. the flipping strategy, from its class name + init params). Throws `IllegalArgumentException` on bad JSON.
- `PropertyJsonParser.java` - static `parseProperty(json)`, `parsePropertyArray(json)`, `parsePropertyMap(Map)`; handles the `fixedValues` key (`FIXED_VALUES`).
- `EventJsonParser.java` - static `parseEvent(json)`, `parseEventArray(json)`, `eventArrayToJson(Event[])` for monitoring events.
- `package-info.java` - package javadoc.

## Relations
- Depends on dragon-rider-core (`Feature`, `ToggleDoctrine`, `Property` hierarchy, `Event`) and jackson-databind.
- Used by `../mapping` (JsonString*Mapper), by dragon-rider-webapi / dragon-rider-webapi-gryphon-codex (HTTP stores and Jackson provider) and by many `dragon-rider-store-*` modules that persist features/properties as JSON.
- Tests: `dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json`.

## Navigation
- Parent: [utils](../AGENTS.md)
