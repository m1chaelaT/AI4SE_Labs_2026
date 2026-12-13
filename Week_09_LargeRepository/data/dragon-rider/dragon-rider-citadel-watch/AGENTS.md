# dragon-rider-citadel-watch

JMX integration ("citadel-watch" = JMX) for dragon-rider: Spring-annotated MBeans that let operators read feature states and enable/disable features or manage feature roles at runtime through any JMX console.

## Module facts
- artifactId: `dragon-rider-citadel-watch` (parent `dragon-rider-parent`).
- Dependencies: `dragon-rider-core`, `spring-context` (Spring JMX export annotations).
- Test dependencies: `junit`, `dragon-rider-test`, `spring-test`, `jcl-over-slf4j`, `logback-classic`.
- `README.md` documents the MBean attributes/operations and two ways to register it with Spring (`MBeanExporter` with annotation assembler, or `context:mbean-export`).

## Main entry points
- `org.dragonrider.citadelwatch.DRAGONRIDERMBean` - ObjectName `org.dragonrider.citadelwatch:type=DRAGONRIDER`; inject a `DragonRider` via `setDragonRider`. Attribute `FeaturesStatus`; operations `enableFeature`, `disableFeature`, `getPermissions`, `grantRoleOnFeature`, `removeAuthRoleFromFeature`.
- `org.dragonrider.citadelwatch.RelicVaultMBeanSpring` - `RelicVault` decorator exposed as MBean.
- `client` package and `RelicVaultMBean` are empty placeholders.

## How to use / test
Declare a `DragonRider` bean and a `DRAGONRIDERMBean` bean in Spring along with an annotation-driven `MBeanExporter` (see `src/test/resources/applicationContext-dragon-rider-citadel-watch-test.xml`). Tests: `DRAGONRIDERMBeanTest`.

## Relations
- Depends on `dragon-rider-core`; uses `dragon-rider-test` in tests. No other module depends on it.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md) - `main/java` MBeans, `test` Spring JMX tests and resources
