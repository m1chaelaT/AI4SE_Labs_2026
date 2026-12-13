# dragon-rider-store-spring-sky-charter

Bridge between dragon-rider properties and **Spring Cloud Config** ("SkyCharter" = Spring Cloud Config). It is a property-only integration: it exposes the dragon-rider `PropertyStore` as a Spring `PropertySource` at bootstrap, and offers a read-only `PropertyStore` backed by a Spring `PropertySource`. It implements no FeatureStore or EventRepository. Corresponds to FF4J's `ff4j-store-springcloudconfig`; it looks experimental/incomplete.

## Maven
- artifactId: `dragon-rider-store-spring-sky-charter` (jar). Parent `org.dragon-rider:dragon-rider-parent:**1.6.6-SNAPSHOT**` (older than the 1.8.3 used by other modules; dragon-rider deps are also pinned to 1.6.6-SNAPSHOT).
- Dependencies: `dragon-rider-spring-boot-starter`, `dragon-rider-utils-json`, `org.springframework.cloud:spring-cloud-config-server:1.4.6`, `commons-logging:1.2`.
- Test dependencies: JUnit, `dragon-rider-test`, logback, jcl-over-slf4j, `spring-test` (but there are no tests).
- `.springBeans` - Eclipse Spring IDE project descriptor (no configs).

## Main classes
- `source.DragonRiderBootstrapConfiguration`, `source.DragonRiderPropertySourceLocator`, `source.DragonRiderPropertySource` - feed dragon-rider properties into the Spring Environment (property `spring.cloud.custom.config.enabled` toggles it).
- `store.DragonRiderPropertyStoreSpringConfig` - read-only PropertyStore over a Spring PropertySource.
- `store.DragonRiderEnvironmentRepository` - Config Server `EnvironmentRepository`, unimplemented (returns null).

## Testing
- No tests in this module. Building requires the 1.6.6-SNAPSHOT parent/artifacts to be resolvable; known issue: `META-INF/spring.factories` references a hyphenated package name that does not match the Java package.

## Navigation
- Parent: [repo root](../AGENTS.md)
- [src](src/AGENTS.md)
  - [source package](src/main/java/org/dragonrider/spring/skycharter/source/AGENTS.md)
  - [store package](src/main/java/org/dragonrider/spring/skycharter/store/AGENTS.md)
  - [resources](src/main/resources/AGENTS.md) and [META-INF](src/main/resources/META-INF/AGENTS.md)
