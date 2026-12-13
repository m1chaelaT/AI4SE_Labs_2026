# dragon-rider-test/src/main/java/org/dragonrider/test/security

Test double for the security layer.

## Key files
- `DefaultAuthorisationManager.java` - simple `AuthorizationsManager` backed by in-memory sets. Constructors `()`, `(userPerms, allPerms)`, `(userPerms, allPerms, userName)`; methods `getCurrentUserName()`, `getCurrentUserPermissions()` / `setCurrentUserPermissions()`, `listAllPermissions()` / `setAllPermissions()`, `toJson()`.
- `package-info.java` - placeholder package doc.

## Relations
- Used with `AssertDragonRider.assertThatCurrentUserIsAllowedOnFeature(...)`; tested in `src/test/java/org/dragonrider/test/security`.

## Navigation
- [parent](../AGENTS.md)
