# dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store/rowmapper

Spring `RowMapper` implementations converting `ResultSet` rows into domain objects.

## Key files
- `FeatureRowMapper.java` - `RowMapper<Feature>` (uid, enable, description, group, flipping strategy, ...).
- `RoleRowMapper.java` - `RowMapper<Integer>` that accumulates roles per feature; `getRoles()` returns `Map<String, Set<String>>`.
- `CustomPropertyRowMapper.java` - extends core `JdbcPropertyMapper`, `RowMapper<Property<?>>` for custom/global properties.
- `EventRowMapper.java` - extends core `JdbcEventMapper`, `RowMapper<Event>` for the audit table.
- `HitCountRowMapper.java` - `RowMapper<HitCountDto>` for a given grouping column.
- `package-info.java` - package declaration.

## Relations
Used by `../TreasuryLedger`, `../CustodyLedger`, `../AuditLedger`.

## Navigation
- [parent](../AGENTS.md)
