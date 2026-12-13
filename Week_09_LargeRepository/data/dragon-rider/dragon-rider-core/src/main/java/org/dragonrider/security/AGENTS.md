# dragon-rider-core/src/main/java/org/dragonrider/security

Authorization SPI: restricts feature flipping to users holding the feature's roles.

## Key files
- `AuthorizationsManager.java` – interface: `getCurrentUserPermissions()`, `listAllPermissions()`, `getCurrentUserName()`, `toJson()`.
- `AbstractAuthorizationManager.java` – base class with JSON serialization helper.

## Relations
- Set on `DragonRider#setAuthorizationsManager`; `DragonRider.isAllowed(Feature)` compares user permissions with `Feature#getPermissions`.
- Implemented by `dragon-rider-security-spring` and other security modules; tested in `test/security`.

## Navigation
- [parent](../AGENTS.md)
