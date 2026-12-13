# dragon-rider-utils-json

Small library module that provides Jackson-based JSON serialization/parsing for dragon-rider domain objects (Feature, Property, Event) and string-based store mappers. It is the shared JSON layer used by the REST API modules and by most `dragon-rider-store-*` backends.

## Maven
- artifactId: `dragon-rider-utils-json` (groupId `org.dragon-rider`, parent `dragon-rider-parent`, packaging `jar`).
- Dependencies: `dragon-rider-core` (domain model, mapper interfaces), `jackson-databind`.
- Test dependencies: `dragon-rider-test`, `junit`.

## Main packages / entry points
- `org.dragonrider.utils.json`
  - `FeatureJsonParser` - `parseFeature`, `parseFeatureArray`, `featureArrayToJson`, `parsePermissions`, `parseFlipStrategy(AsJson)` (builds `ToggleDoctrine` = flipping strategy).
  - `PropertyJsonParser` - `parseProperty`, `parsePropertyArray`, `parsePropertyMap` (supports `fixedValues`).
  - `EventJsonParser` - `parseEvent`, `parseEventArray`, `eventArrayToJson`.
  - `DragonRiderCustomObjectMapper` - preconfigured lenient Jackson `ObjectMapper` (date format `dd/MM/yyyy`).
- `org.dragonrider.utils.mapping`
  - `JsonStringFeatureMapper`, `JsonStringPropertyMapper`, `JsonStringEventMapper` - `FeatureMapper<String>` / `PropertyMapper<String>` / `EventMapper<String>` implementations (`toStore`, `fromStore`).

All parsers are static utility methods; invalid JSON raises `IllegalArgumentException`.

## Relations
- Depends on: dragon-rider-core.
- Used by: dragon-rider-webapi, dragon-rider-webapi-gryphon-codex and the store modules dragon-rider-store-council-seal, -dragon-hoard, -goblin-vault, -knot-weaver, -phoenix-nest, -raven-roost, -sorceress-chronicle, -spring-sky-charter, -titan-hold-phoenix-vault, -titan-vault.

## How to use / test
- Use: `Feature f = FeatureJsonParser.parseFeature(json);` / `String s = new JsonStringFeatureMapper().toStore(feature);`.
- Test: unit tests in `src/test/java/org/dragonrider/utils/json` (JUnit 4) with fixture `src/test/resources/test-dragon-rider-parser.xml`. Run with the module's Maven test phase (e.g. `mvn -pl dragon-rider-utils-json test`).
- When changing JSON shape of `Feature`/`Property`, keep it consistent with `toJson()` in dragon-rider-core and the REST beans in dragon-rider-webapi.

## Subfolder map
- `src/main/java/org/dragonrider/utils/json` - parsers and object mapper
- `src/main/java/org/dragonrider/utils/mapping` - string mappers
- `src/test/java/org/dragonrider/utils/json` - parser tests
- `src/test/resources` - XML fixture

## Navigation
- Parent: [repository root](../AGENTS.md)
- [src](src/AGENTS.md)
