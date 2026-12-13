# dragon-rider-security-spring/src/test/resources

Test configuration: feature file with role-based security, Spring context, and logging.

## Key files
- `test-dragon-rider-security-spring.xml` - features `first` (enabled, role `ROLE_USER`) and `third` (enabled, roles `X`, `Y`).
- `applicationContext-dragon-rider-security.xml` - bean `dragon-rider` (`DragonRider`) with an `InMemoryRelicVault` store and `SpringSecurityAuthorisationManager` as `authorizationsManager` (class names spelled `org.dragon-rider...`).
- `logback.xml` - console appender, root and `org.springframework` at WARN.

## Navigation
- [parent](../AGENTS.md)
