# dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault/feature

Feature store on DynamoDB (package `org.dragonrider.phoenixvault.feature`).

## Key files
- `RelicVaultPhoenixVault.java` - public store, `extends AbstractRelicVault`. Constructors: default, `(tableName)`, `(AmazonDynamoDB)`, `(AmazonDynamoDB, tableName)`. Implements `exist/create/read/readAll/update/delete/enable/disable/clear/createSchema`, groups (`existGroup`, `readGroup`, `readAllGroups`, `addToGroup`, `removeFromGroup`, `enableGroup`, `disableGroup`) and roles (`grantRoleOnFeature`, `removeRoleFromFeature`).
- `FeaturePhoenixVaultClient.java` - `PhoenixVaultClient<Feature>`: put/get/scan, group queries via the GSI, table creation with billing settings.
- `FeaturePhoenixVaultMapper.java` - `FeatureMapper<Item>`: `toStore(Feature)` / `fromStore(Item)` (roles, flipping strategy, custom properties).

## Relations
Uses `../PhoenixVaultConstants`, `../PhoenixVaultClient`, core `Feature`/`AbstractRelicVault`. Tested by `src/test/.../feature/RelicVaultPhoenixVaultIT`.

## Navigation
- [parent](../AGENTS.md)
