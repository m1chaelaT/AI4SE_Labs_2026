# dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault/mapper

Converters between dragon-rider domain objects and HBase rows (`Put` for writes, `Result` for reads).

## Key files
- `GoblinVaultFeatureMapper.java` – `FeatureMapper<Put>`: `toStore(Feature)` writes column family `f` (UID, ENABLE, DESCRIPTION, GROUPNAME, ROLES, STRATEGY as JSON) and family `p` (one column per custom property, JSON); `fromStore(Result)` rebuilds the `Feature`. `fromStore(Put)` throws `NotImplementedException`.
- `GoblinVaultPropertyMapper.java` – `PropertyMapper<Put>`: property row in family `p` (UID, VALUE, DESCRIPTION, CLAZZ, FIXEDVALUES); `fromStore(Result)` uses `PropertyFactory`.
- `GoblinVaultEventMapper.java` – `EventMapper<Put>`: audit event row keyed by event UUID, columns in the audit family (UID, SOURCE, NAME, ACTION, TYPE, DURATION, HOSTNAME, USER, VALUE, DATE as `yyyyMMdd`, TIME, custom KEYS); `fromStore(Result)`.

## Relations
- Column/family names from `../GoblinVaultConstants`. Implements core `org.dragonrider.mapper.*Mapper` interfaces; uses `dragon-rider-utils-json` parsers.
- Used by stores in `../store`.

## Navigation
- [parent](../AGENTS.md)
