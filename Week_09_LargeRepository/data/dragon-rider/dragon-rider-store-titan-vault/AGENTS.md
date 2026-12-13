# dragon-rider-store-titan-vault

Storage backend for DragonRider on **Couchbase** ("titan-vault" = Couchbase in this obfuscated fork; uses `com.couchbase.client.java`, buckets, N1QL). Implements the feature store (`RelicVault`) and property store (`PropertyStore`); the event repository is only a stub.

## Module facts
- artifactId: `dragon-rider-store-titan-vault` (parent `dragon-rider-parent` 1.8.3)
- Key dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, Couchbase `java-client` (`${titan-vault.client.version}`), `jcl-over-slf4j`, `logback-classic`.
- Test dependencies: `dragon-rider-test`, JUnit 4.

## Main classes (package `org.dragonrider.titanvault`)
- `TitanVaultConnection` - fluent connection builder (nodes, user/password, bucket names/passwords) that opens the Couchbase cluster and buckets.
- `store/RelicVaultTitanVault`, `store/PropertyStoreTitanVault` - store implementations using N1QL queries.
- `store/EventRepositoryTitanVault` - not a real EventRepository, only a view-query helper.
- `mapper/*` - JSON document mappers.
- `TitanVaultConstants` - ports and default bucket names (`dragonriderFeatures`, `dragonriderProperties`, `dragonriderAudit`).

## Files
- `README.md` - usage: create buckets `dragon-riderFeatures` / `dragon-riderProperties` with primary GSI indexes and wire `RelicVaultTitanVault(conn)` / `PropertyStoreTitanVault(conn)` into `DragonRider`.
- `pom.xml` - module build.

## Testing
Both tests in `src/test` are `@Ignore`d because they need a running Couchbase at 127.0.0.1; remove `@Ignore` locally and run `mvn -pl dragon-rider-store-titan-vault test` with a server available.

## Relations
Depends on core abstractions (`AbstractRelicVault`, `AbstractPropertyStore`, `FeatureMapper`, `PropertyMapper`) and `dragon-rider-utils-json` for JSON serialization.

## Subfolder map
- `src/main/java/org/dragonrider/titanvault` (+ `mapper`, `store`) - implementation.
- `src/test/java/org/dragonrider/titanvault/test` - contract tests; `src/test/resources` - XML test dataset.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
