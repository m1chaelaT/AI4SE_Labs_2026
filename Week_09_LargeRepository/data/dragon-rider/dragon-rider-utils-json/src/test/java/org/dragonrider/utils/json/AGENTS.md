# dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json

JUnit 4 unit tests for the JSON parsers and object mapper.

## Key files
- `FeatureJsonParserTest.java` - round-trips features (incl. groups, permissions, flipping strategies, custom properties) loaded from `test-dragon-rider-parser.xml`; checks `IllegalArgumentException` on invalid JSON.
- `PropertyJsonParserTest.java` - parses typed properties and arrays; invalid input case.
- `EventJsonParserTest.java` - Event / Event[] serialization and parsing; invalid input case.
- `CustomObjectMapperTest.java` - instantiates `DragonRiderCustomObjectMapper`.

## Relations
- Tests code in `dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json`; uses dragon-rider-test (test scope) and the XML fixture in `src/test/resources`.

## Navigation
- Parent: [utils](../AGENTS.md)
