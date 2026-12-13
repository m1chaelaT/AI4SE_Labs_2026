# dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault/store

Couchbase store implementations.

## Key files
- `RelicVaultTitanVault.java` - `extends AbstractRelicVault`; ctor `(TitanVaultConnection)`. Full feature API: `exist/create/read/readAll/update/delete/enable/disable`, roles, groups (`readGroup`, `readAllGroups`, `enableGroup`, ...), `clear()` (N1QL over the feature bucket), `createSchema()`.
- `PropertyStoreTitanVault.java` - `extends AbstractPropertyStore`: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`.
- `EventRepositoryTitanVault.java` - placeholder (not an `EventRepository`); only `queryView(bucket, design, view)` prints view rows.

## Relations
Uses `../TitanVaultConnection` and `../mapper/*`. Tested by `src/test/java/org/dragonrider/titanvault/test`.

## Navigation
- [parent](../AGENTS.md)
