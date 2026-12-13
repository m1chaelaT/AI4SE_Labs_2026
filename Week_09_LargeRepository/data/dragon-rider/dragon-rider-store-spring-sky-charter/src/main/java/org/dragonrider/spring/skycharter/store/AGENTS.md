# dragon-rider-store-spring-sky-charter/src/main/java/org/dragonrider/spring/skycharter/store

Direction "Spring -> dragon-rider": a read-only dragon-rider `PropertyStore` backed by a Spring `PropertySource`, plus a Spring Cloud Config Server repository stub.

## Key files
- `DragonRiderPropertyStoreSpringConfig.java` - `extends AbstractPropertyStore`, constructed with a `PropertySource<Property<?>>`. Implements `existProperty`, `readProperty`, `readAllProperties`, `listPropertyNames` (only for `EnumerablePropertySource`); `createProperty`, `deleteProperty`, `clear` throw `UnsupportedOperationException` (read-only).
- `DragonRiderEnvironmentRepository.java` - implements Spring Cloud Config `EnvironmentRepository`; `findOne(application, profile, label)` is an unimplemented TODO returning `null`.

## Navigation
- Parent: [skycharter](../AGENTS.md)
