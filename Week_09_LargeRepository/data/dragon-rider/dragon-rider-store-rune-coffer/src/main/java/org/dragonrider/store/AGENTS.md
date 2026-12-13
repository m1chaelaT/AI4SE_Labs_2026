# dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store

Stores whose persistence is a JCache (JSR-107) cache.

## Key files
- `RelicVaultRuneCoffer.java` - FeatureStore (extends `AbstractRelicVault`). Constructors: `(DragonRiderRuneCofferManager)`, `(String cachingProviderClassName)`. Methods: `exist`, `create`, `read`, `readAll`, `update`, `delete`, `enable`/`disable`, role grant/remove, group operations computed over `readAll` (`readGroup`, `existGroup`, `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`), `clear`, `get/setCacheManager`.
- `PropertyStoreRuneCoffer.java` - PropertyStore (extends `AbstractPropertyStore`), same constructors; `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`.
- `package-info.java` - package javadoc.

## Relations
- Delegates to `org.dragonrider.cache.DragonRiderRuneCofferManager`.

## Navigation
- [parent](../AGENTS.md)
