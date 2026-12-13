# dragon-rider-store-titan-hold-phoenix-vault/src/main/config

DynamoDB table definitions in AWS CLI `create-table` JSON format (not on the classpath; for manual provisioning).

## Key files
- `create-feature-phoenix-vault-table.json` - feature table: hash key `featureUid` (S), GSI on `groupName`, PROVISIONED 4/4 RCU/WCU.
- `create-property-phoenix-vault-table.json` - property table: hash key `name` (S), PROVISIONED 4/4.

## Relations
Mirrors the schema created programmatically by `FeaturePhoenixVaultClient.createTable()` / `PropertyPhoenixVaultClient.createTable()`.

## Navigation
- [parent](../AGENTS.md)
