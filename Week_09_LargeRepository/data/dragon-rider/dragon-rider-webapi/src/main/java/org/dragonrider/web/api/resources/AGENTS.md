# dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources

JAX-RS (JSR-311) resource classes exposing the dragon-rider REST API, documented with Swagger annotations. Path constants come from `org.dragonrider.web.DragonRiderWebConstants` (dragon-rider-core).

## Key files
- `AbstractResource.java` - base class; `@Context`-injected `DragonRider`, `UriInfo`, `Request`, `SecurityContext`; lazy `getRelicVault()`, `getPropertyStore()`, `getRepo()` (EventRepository).
- `DragonRiderResource.java` - `/dragonrider`: `GET` status (`DragonRiderStatusApiBean`), `GET /security`, `GET|POST /check/{uid}` (simple / parameterized feature check).
- `RelicVaultResource.java` - `/dragonrider/store`: store info, `GET /features`, `GET /groups`, `POST /clear`, `POST /createSchema`, `GET|POST /cache` (status / clear).
- `FeatureResource.java` - `/dragonrider/store/features/{uid}`: `GET` read, `PUT` upsert, `DELETE`, `POST enable|disable|grantrole/{role}|removerole/{role}|addGroup/{groupName}|removeGroup/{groupName}`.
- `GroupResource.java` - `/dragonrider/store/groups/{groupName}`: `GET` read, `POST enable|disable`.
- `PropertyStoreResource.java` - `/dragonrider/propertyStore`: store info, `GET /properties`, `POST /clear`, `POST /createSchema`, cache status/clear.
- `PropertyResource.java` - `/dragonrider/propertyStore/properties/{name}`: `GET`, `PUT` upsert, `DELETE`, `POST update`.
- `MonitoringResource.java` - `/dragonrider/monitoring` and `/{uid}`: hit statistics with optional `start`/`end` window.
- `RuntimeExceptionMapper.java` - maps core exceptions to HTTP status: not found -> 404, already exist -> 409, access exceptions -> 503, `WebApplicationException` -> its status, else 500.
- `package-info.java` - package javadoc.

## Relations
- Uses DTOs in `domain/`, JSON parsers from dragon-rider-utils-json, and core API (`DragonRider`, `RelicVault`, `PropertyStore`, `EventRepository`).
- Registered as a package by `DragonRiderApiApplicationGryphonCodex` (dragon-rider-webapi-gryphon-codex) and scanned by Swagger (`DragonRiderSwaggerConfiguration`).

## Navigation
- Parent: [api](../AGENTS.md)
- [domain](domain/AGENTS.md) - API beans (DTOs)
