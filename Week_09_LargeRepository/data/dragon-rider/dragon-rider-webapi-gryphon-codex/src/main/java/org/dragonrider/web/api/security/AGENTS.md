# dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api/security

Jersey 2 authentication/authorization filters and a dragon-rider authorization manager backed by the JAX-RS security context.

## Key files
- `DragonRiderAuthenticationFilter.java` - `ContainerRequestFilter`; reads the `Authorization` header and accepts either an API key (`apiKey=<key>`, checked against `ApiConfig.getApiKeys()`) or HTTP Basic (checked against `ApiConfig.getUsers()`); sets a `DragonRiderSecurityContext` with permissions from `ApiConfig.getPermissions()`; WADL is public. Static `get/setApiConfig`.
- `DragonRiderAuthorizationFilter.java` - `ContainerRequestFilter` enforcing `@DenyAll`, `@PermitAll`, `@RolesAllowed` on the matched resource method (`ResourceInfo`), 403 otherwise. Static `get/setApiConfig`.
- `DRAGONRIDERSecurityContextAuthenticationManager.java` - extends core `AbstractAuthorizationManager`; `getCurrentUserName()` / `getCurrentUserPermissions()` from `DRAGONRIDERSecurityContextHolder`, `listAllPermissions()`.

## Relations
- Uses `ApiConfig` (dragon-rider-core, `org.dragonrider.web`) and `DragonRiderSecurityContext` / holder from dragon-rider-webapi.
- Enabled by `DragonRiderApiApplicationGryphonCodex` when `ApiConfig.isAuthenticate()` / `isAutorize()`. Tested in `src/test/.../api/test/filter` and `SecuredDRAGONRIDERResourceTestIT`.

## Navigation
- Parent: [api](../AGENTS.md)
