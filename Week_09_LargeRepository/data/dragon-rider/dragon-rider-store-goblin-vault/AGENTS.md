# dragon-rider-store-goblin-vault

Storage backend that persists dragon-rider features, properties and audit events in **Apache HBase** ("goblin-vault" is the obfuscated name for HBase), using the native `hbase-client` and ZooKeeper-based connection configuration.

## Build facts (pom.xml)
- artifactId: `dragon-rider-store-goblin-vault` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), Java 1.8.
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `org.apache.hbase:hbase-client` 1.3.1 (excludes `jdk.tools`).
- Test: `dragon-rider-test`, JUnit 4, logback.

## Main classes
- `org.dragonrider.goblinvault.GoblinVaultConnection` – HBase `Configuration` holder + admin helpers (`createTable`, `truncateTable`, `listTablesName`).
- `GoblinVaultConstants` – config keys, table names `dragonrider_features` / `dragonrider_properties` / `dragonrider_audit`, families `f`/`p`, column names.
- `mapper.GoblinVault{Feature,Property,Event}Mapper` – domain <-> `Put`/`Result`.
- `store.RelicVaultGoblinVault` (FeatureStore), `store.PropertyStoreGoblinVault` (PropertyStore), `store.EventRepositoryGoblinVault` (EventRepository).

## Usage sketch
```java
GoblinVaultConnection conn = new GoblinVaultConnection("zk-host", 2181, false);
RelicVault fs = new RelicVaultGoblinVault(conn);
fs.createSchema();
```

## Testing
- `mvn -pl dragon-rider-store-goblin-vault test` – all tests are `@Ignore`d; to run them remove `@Ignore` and provide HBase with ZooKeeper at host `goblinvault:2181`.
- `README.MD` documents the HBase shell view of the tables (`list`, `describe`, `get` output) and the stored column layout.

## Key files at this level
- `pom.xml` – module build.
- `README.MD` – table/column structure examples from the HBase shell.

## Map
- [src](src/AGENTS.md)
  - `src/main/java/org/dragonrider/goblinvault` – connection + constants; `mapper/` – row mappers; `store/` – stores.
  - `src/test/java/org/dragonrider/goblinvault` – tests; `src/test/resources` – XML fixture and site config.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
