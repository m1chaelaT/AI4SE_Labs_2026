# dragon-rider-security-spring

Small integration module that lets DragonRider use Spring Security as its authorisation source: feature role restrictions are evaluated against the authorities of the currently authenticated Spring Security user.

## Maven
- artifactId: `dragon-rider-security-spring` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), packaging `jar`.
- Compile deps: `dragon-rider-core`, `spring-context`, `spring-security-core`, `spring-security-web`, `spring-security-config`.
- Test deps: `junit`, `jcl-over-slf4j`, `logback-classic`, `spring-test`.
- No other dragon-rider module in the repo declares it as a dependency.

## Main class / entry point
- `org.dragonrider.security.SpringSecurityAuthorisationManager` - extends core `AbstractAuthorizationManager`; implements `getCurrentUserPermissions()`, `listAllPermissions()`, `getCurrentUserName()` from `SecurityContextHolder`.

## How to use
```java
DragonRider dr = new DragonRider("features.xml");
dr.setAuthorizationsManager(new SpringSecurityAuthorisationManager());
dr.check("first"); // true only if the user holds one of the feature's roles
```
Or in Spring XML set the `authorizationsManager` property of the `DragonRider` bean (see `src/test/resources/applicationContext-dragon-rider-security.xml`).

## Testing
- `src/test/java/org/dragonrider/security/test/FlipSecurityTests*.java` set a `SecurityContext` with `user1`/`ROLE_USER` and check features `first` (allowed) and `third` (denied). Run via Maven, e.g. `mvn -pl dragon-rider-security-spring test`.
- Caveat: resource file names/classes in XML use `dragon-rider` / `org.dragon-rider` spellings while the Java code uses `dragonrider` (fork-rename artifact).

## Subfolder map
- `src/main/java/org/dragonrider/security` - the authorisation manager.
- `src/test/java/org/dragonrider/security/test` - tests.
- `src/test/resources` - feature XML, Spring context, logback config.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
