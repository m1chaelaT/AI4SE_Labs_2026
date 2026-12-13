# dragon-rider-store-guild-charter/src/test/java/org/dragonrider/commonsconf

JUnit 4 tests for the commons-configuration adapters.

## Key files
- `PropertyStoreGuildCharterTest.java` - extends `PropertyStoreTestSupport` (from `dragon-rider-test`); builds a `PropertiesConfiguration("application.properties")` and runs the generic PropertyStore contract; overrides tests not applicable because all values are strings (e.g. `updateOKProperties`, `readOKFixed`).
- `DragonCharterTest.java` - tests `DragonCharter` over an `InMemoryPropertyStore` loaded from the XML file: `subset`, `getProperties`, add/set/clear property, typed getters and `InvalidPropertyTypeException` cases.
- `GuildCharterWithPropertyStoreTest.java` - shows injecting DragonRider properties (`dragon-rider-properties.xml`) into a commons-config `Configuration`.

## Relations
- Uses resources from `src/test/resources`; depends on `dragon-rider-test` and `dragon-rider-core` `InMemoryPropertyStore`.

## Navigation
- [parent](../AGENTS.md)
