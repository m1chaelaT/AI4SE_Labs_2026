# dragon-rider-store-sorceress-chronicle/src/main/resources

Reference CQL scripts shipped with the module (not executed automatically; stores create their own schema via `createSchema()`).

## Key files
- `ddl-create.-cql.sql` - CQL DDL: keyspace (SimpleStrategy, RF 3), tables `features` (UID, ENABLE, DESCRIPTION, STRATEGY, GROUPNAME, ROLES set, PROPERTIES map), `properties` (UID, CLAZZ, VALUE, DESCRIPTION, FIXEDVALUES set), `audit` (uid, date, time, type, name, action, hostName, source, duration, user, value, custom map), sample audit inserts and a query.

## Navigation
- Parent: [main](../AGENTS.md)
