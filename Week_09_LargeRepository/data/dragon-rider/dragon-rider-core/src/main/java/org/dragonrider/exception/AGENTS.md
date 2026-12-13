# dragon-rider-core/src/main/java/org/dragonrider/exception

Unchecked exceptions thrown by stores and the `DragonRider` API.

## Key files
- `FeatureNotFoundException`, `FeatureAlreadyExistException`, `FeatureAccessException` – feature store errors.
- `PropertyNotFoundException`, `PropertyAlreadyExistException`, `PropertyAccessException`, `InvalidPropertyTypeException` – property store errors.
- `GroupNotFoundException` – group operations on unknown group.
- `AuditAccessException` – audit/event repository access errors.

## Relations
- Thrown across core and all store modules; tested in `test/utils/ExceptionsTest`.

## Navigation
- [parent](../AGENTS.md)
