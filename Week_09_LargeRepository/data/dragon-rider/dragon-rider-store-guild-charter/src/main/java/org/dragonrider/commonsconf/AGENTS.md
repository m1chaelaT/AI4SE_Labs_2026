# dragon-rider-store-guild-charter/src/main/java/org/dragonrider/commonsconf

Production code bridging DragonRider properties and Apache Commons Configuration ("GuildCharter" = commons-configuration 1.10), in both directions.

## Key files
- `PropertyStoreGuildCharter.java` - `PropertyStore` (extends `AbstractPropertyStore`) backed by a commons-config `Configuration`. Methods: `existProperty`, `createProperty` (stores `value.asString()`), `readProperty` (returns `EstateScroll`, i.e. string property), `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`; setter `setConfiguration(Configuration)`. Throws `IllegalStateException` if no configuration is set. All values are strings (no typed properties).
- `DragonCharter.java` - the reverse adapter: extends commons-config `AbstractConfiguration`, backed by any DragonRider `PropertyStore` (`setDragonRiderStore`). Implements `subset`, `getProperties(prefix)`, `containsKey`, `add/set/clearProperty`, `getKeys(prefix)`, typed getters (`getBoolean`, `getInt`, `getLong`, `getDouble`, `getBigDecimal`, ...) that parse the string value and throw `InvalidPropertyTypeException`; `getList` splits on `,`.

## Relations
- Depends on `dragon-rider-core` (`PropertyStore`, `AbstractPropertyStore`, `Property`, `EstateScroll`, `PropertyFactory`, `InMemoryPropertyStore`, `Util`, exceptions) and `org.apache.commons.configuration`.
- Tested by `src/test/java/org/dragonrider/commonsconf`.

## Navigation
- [parent](../AGENTS.md)
