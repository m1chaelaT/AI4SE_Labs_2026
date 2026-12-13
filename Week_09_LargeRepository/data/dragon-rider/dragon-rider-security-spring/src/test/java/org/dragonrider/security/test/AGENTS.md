# dragon-rider-security-spring/src/test/java/org/dragonrider/security/test

Tests of `SpringSecurityAuthorisationManager` with a programmatically built Spring Security context (user `user1` with role `ROLE_USER`).

## Key files
- `FlipSecurityTests.java` - builds `DragonRider` from `test-dragonrider-security-spring.xml`, sets the authorisation manager, asserts current user name and that `check("first")` is true (ROLE_USER) while `check("third")` is false (roles X/Y).
- `FlipSecurityTests2.java` - same assertions but `DragonRider` loaded from Spring context `classpath:*applicationContext-dragonrider-security.xml`.

## Relations
- Note: referenced resource names use `dragonrider` while files in `src/test/resources` use `dragon-rider` (rename artifact).

## Navigation
- [parent](../AGENTS.md)
