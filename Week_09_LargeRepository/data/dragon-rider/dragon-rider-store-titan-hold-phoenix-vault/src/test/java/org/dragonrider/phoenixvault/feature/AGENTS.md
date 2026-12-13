# dragon-rider-store-titan-hold-phoenix-vault/src/test/java/org/dragonrider/phoenixvault/feature

Integration tests for the DynamoDB feature store.

## Key files
- `RelicVaultPhoenixVaultIT.java` - `@RunWith(LocalstackDockerTestRunner)`, extends `RelicVaultTestSupport` (contract tests from `dragon-rider-test`); `initStore()` builds `RelicVaultPhoenixVault` against the LocalStack DynamoDB endpoint; extra tests for adding roles (`addRoleToFeatureWithoutRole`, `addEmptyStringAsRole`). Needs Docker.

## Navigation
- [parent](../AGENTS.md)
