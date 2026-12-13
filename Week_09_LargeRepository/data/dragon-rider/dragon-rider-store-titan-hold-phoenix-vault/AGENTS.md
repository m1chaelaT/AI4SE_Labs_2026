# dragon-rider-store-titan-hold-phoenix-vault

Storage backend for DragonRider that persists features (`RelicVault`, the renamed FF4J FeatureStore) and properties (`PropertyStore`) in **Amazon DynamoDB** ("titan-hold" = AWS, "phoenix-vault" = DynamoDB in this obfuscated fork). No EventRepository is implemented here.

## Module facts
- artifactId: `dragon-rider-store-titan-hold-phoenix-vault` (parent `dragon-rider-parent` 1.8.3)
- Key dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `com.amazonaws:aws-java-sdk-dynamodb` (`${titan-hold.sdk.phoenix-vault.version}`), `httpclient`, `slf4j-api`.
- Test dependencies: `dragon-rider-test` (shared store contract tests), JUnit 4, Mockito, logback, `spring-test`, `localstack-utils` 0.1.18 (DynamoDB in Docker via LocalStack).

## Main classes (package `org.dragonrider.phoenixvault`)
- `feature/RelicVaultPhoenixVault` - feature store (`extends AbstractRelicVault`): CRUD, enable/disable, groups, roles, `createSchema()`.
- `property/PropertyStorePhoenixVault` - property store (`extends AbstractPropertyStore`).
- `PhoenixVaultClient<T>` - abstract table wrapper (DynamoDB document API), subclassed by `FeaturePhoenixVaultClient` / `PropertyPhoenixVaultClient`.
- `PhoenixVaultConstants` - table names (`dragonrider-features`, `dragonrider-properties`), GSI `dragonrider-feature-groups`, attribute names, config keys.
- `*PhoenixVaultMapper` - convert `Feature`/`Property` to/from DynamoDB `Item`.

## Configuration
Optional classpath file `dragonrider-phoenixvault.properties` (keys `dragonrider.store.phoenixvault.{feature|property}.table.name|billing|billing.rcu|billing.wcu`; defaults RCU/WCU = 5). Table JSON definitions for the AWS CLI live in `src/main/config`.

## Testing
Tests are integration tests (`*IT`) run with `LocalstackDockerTestRunner`; they need Docker (image `localstack/localstack`). They extend `RelicVaultTestSupport` / `PropertyStoreTestSupport` from `dragon-rider-test`. Run with Maven failsafe/IT profile, e.g. `mvn -pl dragon-rider-store-titan-hold-phoenix-vault verify` (requires Docker).

## Relations
Depends on `dragon-rider-core` (Feature, Property, AbstractRelicVault, AbstractPropertyStore, FeatureMapper/PropertyMapper) and `dragon-rider-utils-json`. Used by applications wiring `DragonRider.setRelicVault(...)` / `setPropertiesStore(...)`.

## Subfolder map
- `src/main/java` - store implementation; `src/main/config` - DynamoDB table JSON; `src/site` - Maven site docs; `src/test` - LocalStack integration tests and test properties.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
