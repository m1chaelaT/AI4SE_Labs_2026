# dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault/mapper

Mappers between DragonRider domain objects and Couchbase `JsonDocument`s.

## Key files
- `FeatureTitanVaultMapper.java` - `FeatureMapper<JsonDocument>`: `toStore(Feature)`, `fromStore(JsonDocument)` (JSON via `Feature.toJson` / core JSON parser).
- `PropertyTitanVaultMapper.java` - `PropertyMapper<JsonDocument>`: same for `Property<?>`.

## Relations
Used by `../store/RelicVaultTitanVault` and `../store/PropertyStoreTitanVault`.

## Navigation
- [parent](../AGENTS.md)
