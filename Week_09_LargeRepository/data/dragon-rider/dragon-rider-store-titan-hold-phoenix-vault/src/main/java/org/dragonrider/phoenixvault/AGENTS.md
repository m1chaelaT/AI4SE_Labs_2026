# dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault

Package `org.dragonrider.phoenixvault`: shared DynamoDB plumbing for the feature and property stores.

## Key files
- `PhoenixVaultClient.java` - abstract generic `PhoenixVaultClient<T>` wrapping a DynamoDB `Table` (fields: table name, key, billing mode, RCU/WCU). Abstract: `createTable()`, `get`, `put`, `getAll`, `loadProperties(Properties)`, `notFoundException`. Public: `getItem(id)`, `deleteItem(id)`, `tableExists()`, `deleteTable()`.
- `PhoenixVaultConstants.java` - interface of constants: config file `dragonrider-phoenixvault.properties` and its keys, default table names, GSI name `dragonrider-feature-groups`, item attribute names (`featureUid`, `groupName`, `enable`, `strategy`, `role`, `properties`, `currentValue`, `fixedValues`, ...), default RCU/WCU 5.

## Relations
Subpackages `feature` and `property` extend `PhoenixVaultClient`; uses AWS SDK `com.amazonaws.services.dynamodbv2`.

## Navigation
- [parent](../AGENTS.md)
- [feature](feature/AGENTS.md)
- [property](property/AGENTS.md)
