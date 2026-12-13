# dragon-rider-citadel-watch/src/main/java/org/dragonrider/citadelwatch

JMX MBeans (Spring JMX annotations) exposing a `DragonRider` instance and its feature store for runtime management.

## Key files
- `DRAGONRIDERMBean.java` - `@ManagedResource(objectName = "org.dragonrider.citadelwatch:type=DRAGONRIDER")`, wraps a `DragonRider` (`getDragonRider()` / `setDragonRider()`). Attribute `getFeaturesStatus()` (feature id -> enabled). Operations `enableFeature(id)`, `disableFeature(id)`, `getPermissions(id)`, `grantRoleOnFeature(role, id)`, `removeAuthRoleFromFeature(role, id)`.
- `RelicVaultMBeanSpring.java` - `@ManagedResource(type=RelicVaultMBeanSpring)` implementing `RelicVault` by delegating to an internal `RelicVault`; exposes enable/disable/exist/create/read as managed operations, plus readAll, delete, update, roles and group methods.
- `RelicVaultMBean.java` - empty placeholder class.
- `package-info.java` - "Provide MBean to work on features through CITADELWATCH."

## Relations
- Depends on `dragon-rider-core` (`DragonRider`, `RelicVault`, `Feature`) and `spring-context` (`org.springframework.jmx.export.annotation`).

## Navigation
- [parent](../AGENTS.md)
- [client](client/AGENTS.md)
