# dragon-rider-webapi

Implementation-neutral REST API layer of dragon-rider: JAX-RS 1.1 (JSR-311) resource classes with Swagger annotations, the API DTO beans, a security context abstraction, and Jackson/Swagger configuration. It contains no JAX-RS runtime; a concrete runtime (Jersey 2) is wired in dragon-rider-webapi-gryphon-codex.

## Maven
- artifactId: `dragon-rider-webapi` (groupId `org.dragon-rider`, parent `dragon-rider-parent`, packaging `jar`).
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `javax.ws.rs:jsr311-api`, `io.swagger:swagger-annotations`, `io.swagger:swagger-jaxrs`, `jackson-annotations`, `jsr250-api`; `junit` (test, unused - no tests here).

## Main packages / entry points
- `org.dragonrider.web.api` - `DragonRiderJacksonMapper` (JAX-RS ObjectMapper provider), `DragonRiderSwaggerConfiguration`.
- `org.dragonrider.web.api.resources` - endpoints under `/dragonrider`:
  - `DragonRiderResource` (status, security, `check/{uid}`),
  - `RelicVaultResource` (`/store`: features, groups, clear, createSchema, cache) - RelicVault is this fork's name for the FeatureStore,
  - `FeatureResource` (`/store/features/{uid}`: CRUD, enable/disable, roles, groups),
  - `GroupResource` (`/store/groups/{groupName}`),
  - `PropertyStoreResource`, `PropertyResource` (`/propertyStore/...`),
  - `MonitoringResource` (`/monitoring`),
  - `RuntimeExceptionMapper` (core exceptions -> 404/409/503/500),
  - `AbstractResource` base class (injected `DragonRider`).
- `org.dragonrider.web.api.resources.domain` - `*ApiBean` DTOs (Feature, Property, Group, stores, cache, monitoring charts, status).
- `org.dragonrider.web.api.security` - `DragonRiderSecurityContext`, `DRAGONRIDERSecurityContextHolder` (ThreadLocal).

## Relations
- Depends on: dragon-rider-core (domain, `DragonRiderWebConstants` path constants, `ApiConfig`), dragon-rider-utils-json.
- Used by: dragon-rider-webapi-gryphon-codex (Jersey 2 application that registers these resources, adds auth filters and HTTP client stores).

## How to use / test
- Do not deploy this module alone; extend `DragonRiderApiApplicationGryphonCodex` (gryphon-codex module) and provide an `ApiConfig` with a `DragonRider` instance.
- Adding an endpoint: create a class in `resources` extending `AbstractResource`, annotate with `@Path`/`@Api`, reuse/extend DTOs in `resources/domain`; it is picked up by package scanning.
- Tests for these resources live in `dragon-rider-webapi-gryphon-codex/src/test` (Jersey test framework, `*TestIT`).

## Subfolder map
- `src/main/java/org/dragonrider/web/api` - root package (Jackson/Swagger config)
- `.../api/resources` - REST resources
- `.../api/resources/domain` - DTO beans
- `.../api/security` - security context

## Navigation
- Parent: [repository root](../AGENTS.md)
- [src](src/AGENTS.md)
