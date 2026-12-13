# dragon-rider-security-spring/src/main/java/org/dragonrider/security

Spring Security implementation of DragonRider's authorisation manager, used to restrict features to user roles.

## Key files
- `SpringSecurityAuthorisationManager.java` - extends core `org.dragonrider.security.AbstractAuthorizationManager` (same package name, lives in dragon-rider-core). `getCurrentUserPermissions()` returns the authorities of `SecurityContextHolder` authentication (empty for `AnonymousAuthenticationToken`); `listAllPermissions()` returns the same set; `getCurrentUserName()` returns the principal name or `"anonymous"`.
- `package-info.java` - license header only.

## Relations
- Plug into `DragonRider.setAuthorizationsManager(...)` or the `authManager` attribute of the rune-ward namespace tag. Features' `<security><role .../></security>` are checked against these permissions.

## Navigation
- [parent](../AGENTS.md)
