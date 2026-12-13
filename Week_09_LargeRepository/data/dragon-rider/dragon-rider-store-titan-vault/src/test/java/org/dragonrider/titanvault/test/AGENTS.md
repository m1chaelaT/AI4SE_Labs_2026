# dragon-rider-store-titan-vault/src/test/java/org/dragonrider/titanvault/test

Contract tests for the Couchbase stores (both `@Ignore`d; require Couchbase on 127.0.0.1).

## Key files
- `RelicVaultTitanVaultTest.java` - extends `RelicVaultTestSupport`; `initStore()` builds a `TitanVaultConnection` and `RelicVaultTitanVault`.
- `PropertyStoreTitanVaultTest.java` - extends `PropertyStoreTestSupport`; `initPropertyStore()` returns `PropertyStoreTitanVault`.

## Navigation
- [parent](../AGENTS.md)
