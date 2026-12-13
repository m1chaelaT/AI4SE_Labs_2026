# dragon-rider-test/src/main/java/org/dragonrider/test/propertystore

Abstract JUnit contract test that every `PropertyStore` implementation must pass.

## Key files
- `PropertyStoreTestSupport.java` - subclasses implement `initPropertyStore()`. `setUp()` creates a `DragonRider` with an `InMemoryRelicVault` and the tested store. Tests cover `existProperty`, `createProperty` (simple, log level, date, already exists -> `PropertyAlreadyExistException`, null), `readProperty` (with/without default), update, delete, list, clear, import. Test property names are constants (`ADD_PROPERTY_O_KSIMPLE`, `READ_OK_FIXED`, `UPDATE_OK`, `DELETE_OK`, `INVALID`).
- `package-info.java` - package doc.

## Relations
- Extended by property-store tests in `dragon-rider-store-*` modules and by `InMemoryPropertyStoreTest` in `src/test`.
- Uses the dataset in `src/main/resources/test-dragon-rider-features.xml`.

## Navigation
- [parent](../AGENTS.md)
