# dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api

Jersey 2 binding of the dragon-rider REST API (same package as dragon-rider-webapi, which provides the resources).

## Key files
- `DragonRiderApiApplicationGryphonCodex.java` - abstract Jersey `ResourceConfig`. Subclasses implement `protected abstract ApiConfig getWebApiConfiguration()`. `init()` scans the `org.dragonrider.web.api.resources` package, binds the `DragonRider` instance via HK2 `DragonRiderBinder`, registers the Jersey event listeners, enables authentication/authorization filters based on `ApiConfig.isAuthenticate()` / `isAutorize()`, and registers Swagger (`ApiListingResource`, `SwaggerSerializers`) when `ApiConfig.isDocumentation()` (base path `/<webContext>/api`).
- `package-info.java` - package javadoc.

## Relations
- Depends on dragon-rider-webapi (resources, DTOs, Jackson mapper) and dragon-rider-core (`ApiConfig`, `DragonRider`).
- Test subclasses: `SampleDragonRiderJersey2Application`, `SecuredJersey2Application` (src/test).

## Navigation
- Parent: [web](../AGENTS.md)
- [filter](filter/AGENTS.md) - API-key filter, Jersey event listeners
- [security](security/AGENTS.md) - authentication/authorization filters
- [utils](utils/AGENTS.md) - Jersey client helpers
