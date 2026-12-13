# dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/filter

Unit tests (JUnit 4 + Mockito) for the request filters.

## Key files
- `ApiKeyValidatorFilterTest.java` - `ApiKeyValidatorFilter`: missing/invalid/expired key -> `WebApplicationException`, valid key passes.
- `SecurityAuthenticationFilterTest.java` - `DragonRiderAuthenticationFilter`: Basic and apiKey headers, invalid/missing credentials.
- `SecurityAuthorizationFilterTest.java` - `DragonRiderAuthorizationFilter`: `@DenyAll` / `@PermitAll` / `@RolesAllowed` handling.
- `MockResourceClass.java` - annotated dummy resource used to build `ResourceInfo` in the authorization tests.

## Navigation
- Parent: [test](../AGENTS.md)
