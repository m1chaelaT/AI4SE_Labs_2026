# dragon-rider-webapi/src/main/java/org/dragonrider/web/api/security

Security-context primitives for the REST API (user, auth scheme, roles).

## Key files
- `DragonRiderSecurityContext.java` - JAX-RS `SecurityContext` implementation holding `userName`, auth scheme (`AUTH_SCHEME_BASIC` = "BASIC", `AUTH_SCHEME_APIKEY` = "APIKEY") and a set of user roles; `isUserInRole(role)`, `getUserPrincipal()`.
- `DRAGONRIDERSecurityContextHolder.java` - `ThreadLocal` holder: static `save(SecurityContext)` / `getSecurityContext()`.
- `package-info.java` - package javadoc.

## Relations
- Populated by `DragonRiderAuthenticationFilter` and read by `DragonRiderAuthorizationFilter` / `DRAGONRIDERSecurityContextAuthenticationManager` in dragon-rider-webapi-gryphon-codex.

## Navigation
- Parent: [api](../AGENTS.md)
