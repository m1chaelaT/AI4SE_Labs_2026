# dragon-rider-store-spring-sky-charter/src/main/java/org/dragonrider/spring/skycharter/source

Direction "dragon-rider -> Spring": exposes the dragon-rider `PropertyStore` as a Spring `PropertySource` during Spring Cloud bootstrap.

## Key files
- `DragonRiderBootstrapConfiguration.java` - `@Configuration`; nested config (active unless `spring.cloud.custom.config.enabled=false`) receives the `DragonRider` bean and declares the `DragonRiderPropertySourceLocator` bean.
- `DragonRiderPropertySourceLocator.java` - implements Spring Cloud `PropertySourceLocator`; `locate(Environment)` returns a `DragonRiderPropertySource`.
- `DragonRiderPropertySource.java` - `EnumerablePropertySource` named `DRAGONRIDERSource`; `getPropertyNames()` -> `listPropertyNames()`, `getProperty(name)` -> `readProperty(name)` (null if missing).
- `package-info.java` - license header only.

## Relations
- Registered via `src/main/resources/META-INF/spring.factories` (`BootstrapConfiguration` key).
- Needs a `DragonRider` bean (from `dragon-rider-spring-boot-starter`).

## Navigation
- Parent: [skycharter](../AGENTS.md)
