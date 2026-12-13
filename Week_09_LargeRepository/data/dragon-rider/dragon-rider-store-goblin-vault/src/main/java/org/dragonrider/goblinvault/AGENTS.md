# dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault

Root package of the Apache HBase ("goblin-vault") backend: connection/configuration helper and the schema constants.

## Key files
- `GoblinVaultConnection.java` – wraps a Hadoop `Configuration` (`HBaseConfiguration`). Constructors: default, `(xmlConf, checkConfig)` from an XML site file, `(checkConfig)`, `(zooKeeperQuorum, zooKeeperClientPort, checkConfig)`, `(Configuration, checkConfig)`. Methods `checkGoblinVaultConfiguration()`, `createTable(name, columnFamilies)`, `truncateTable(name)`, `listTablesName()`, `getConfig()`.
- `GoblinVaultConstants.java` – config keys (`goblinvault.zookeeper.quorum` default `localhost`, `goblinvault.zookeeper.property.clientPort` default 2181, master/region/rest/thrift ports); tables `dragonrider_features` (families `f` core, `p` properties), `dragonrider_properties` (family `p`), `dragonrider_audit`; column names (`UID`, `ENABLE`, `DESCRIPTION`, `GROUPNAME`, `STRATEGY`, `ROLES`, ...) with `byte[]` variants.

## Relations
- Depends on `org.apache.hbase:hbase-client` and core `org.dragonrider.utils.Util`.
- Used by `mapper/` and `store/`.

## Navigation
- [parent](../AGENTS.md)
- [mapper](mapper/AGENTS.md)
- [store](store/AGENTS.md)
