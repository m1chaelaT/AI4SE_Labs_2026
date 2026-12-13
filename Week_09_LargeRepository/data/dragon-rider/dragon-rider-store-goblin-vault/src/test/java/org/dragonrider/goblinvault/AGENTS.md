# dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault

Contract tests for the HBase stores. All three classes are `@Ignore`d because they need a running HBase reachable via ZooKeeper host `goblinvault`, port 2181.

## Key files
- `RelicVaultGoblinVaultTest.java` – `RelicVaultTestSupport` on `RelicVaultGoblinVault`; imports `"dragonrider.xml"`.
- `PropertyStoreGoblinVaultTest.java` – `PropertyStoreTestSupport` on `PropertyStoreGoblinVault`, plus `testCreateSchema`.
- `EventRepositoryGoblinVaultTest.java` – `EventRepositoryTestSupport` on `EventRepositoryGoblinVault`.

## Navigation
- [parent](../AGENTS.md)
