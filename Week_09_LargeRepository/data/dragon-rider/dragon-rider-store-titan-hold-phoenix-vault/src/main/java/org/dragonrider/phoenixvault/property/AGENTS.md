# dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault/property

Property store on DynamoDB (package `org.dragonrider.phoenixvault.property`).

## Key files
- `PropertyStorePhoenixVault.java` - public store, `extends AbstractPropertyStore`. Same 4 constructor variants as the feature store. Methods: `existProperty`, `createProperty`, `readProperty`, `updateProperty(name, value)`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`.
- `PropertyPhoenixVaultClient.java` - package-private `PhoenixVaultClient<Property<?>>`: item put/get/scan and table creation (hash key `name`).
- `PropertyPhoenixVaultMapper.java` - `PropertyMapper<Item>`: `toStore` / `fromStore` (type, value, fixedValues, description).

## Relations
Uses `../PhoenixVaultClient`, `../PhoenixVaultConstants`, core `Property`. Tested by `src/test/.../property/PropertyStorePhoenixVaultIT`.

## Navigation
- [parent](../AGENTS.md)
