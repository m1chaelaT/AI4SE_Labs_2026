# dragon-rider-webapi-gryphon-codex

Jersey 2 (JAX-RS 2) runtime for the dragon-rider REST API. It packages the resources from dragon-rider-webapi into a Jersey `ResourceConfig`, adds authentication (HTTP Basic / API key) and role-based authorization filters, optional Swagger documentation, a Jersey HTTP client helper, and HTTP-backed store implementations (`RelicVaultHttp`, `PropertyStoreHttp`) that let a client use a remote dragon-rider server as its store.

## Maven
- artifactId: `dragon-rider-webapi-gryphon-codex` (groupId `org.dragon-rider`, parent `dragon-rider-parent`, packaging `jar`).
- Dragon-rider dependencies: `dragon-rider-webapi` (with `jsr311-api` excluded), `dragon-rider-utils-json`; `dragon-rider-test` (test). dragon-rider-core comes transitively.
- Other dependencies: `javax.ws.rs-api`, Jersey 2 (`jersey-client`, `jersey-common`, `jersey-server`, `jersey-media-json-jackson`, `jersey-container-servlet`, `jersey-grizzly-connector`, `jersey-test-framework-core`, `jersey-test-framework-provider-grizzly2`), `grizzly-http-servlet`, Jackson (core, databind, annotations, xml/yaml dataformats, joda, jaxrs json provider), `swagger-jersey2-jaxrs`, `jsr250-api`, `javax.servlet-api` (provided).
- Test: `junit`, `mockito-all`, `spring-test`, `logback-classic`, `jcl-over-slf4j`. Surefire runs forked (`forkMode=always`, `-Xmx512M -enableassertions`).

## Main packages / entry points
- `org.dragonrider.web.api.DragonRiderApiApplicationGryphonCodex` - abstract `ResourceConfig`; extend it and implement `getWebApiConfiguration()` returning an `ApiConfig` (dragon-rider-core) that holds the `DragonRider` instance, users, API keys, permissions, and flags (authenticate, autorize, documentation, host/port/webContext).
- `org.dragonrider.web.api.security` - `DragonRiderAuthenticationFilter`, `DragonRiderAuthorizationFilter` (`@RolesAllowed`/`@PermitAll`/`@DenyAll`), `DRAGONRIDERSecurityContextAuthenticationManager`.
- `org.dragonrider.web.api.filter` - `ApiKeyValidatorFilter` (`X-DRAGONRIDER-APIKEY` header), `ApiKey`, Jersey event listeners.
- `org.dragonrider.web.api.utils.ClientHttpUtils` - Jersey client builder and auth header helpers.
- `org.dragonrider.web.jersey2.store` - `RelicVaultHttp` (remote feature store, = FeatureStore), `PropertyStoreHttp` (remote property store).

## Relations
- Depends on: dragon-rider-webapi, dragon-rider-utils-json, dragon-rider-core (transitive); dragon-rider-test for tests.
- No other module in the repo depends on it; it is the deployable REST layer for applications (e.g. register a subclass as a Jersey servlet application).

## How to use / test
- Server: `public class MyApi extends DragonRiderApiApplicationGryphonCodex { protected ApiConfig getWebApiConfiguration() { return new ApiConfigBuilder(dragonRider).withAuthentication().withAutorization().build(); } }` and expose it under `/api`.
- Client: `new DragonRider()` with `new RelicVaultHttp("http://host:port/<ctx>/api/dragonrider", apiKey)` as store.
- Tests: unit tests (filters, beans, marshalling) and Jersey Test Framework integration tests (`*TestIT`, Grizzly on port 9998) in `src/test/java/org/dragonrider/web`. Run with the module's Maven test phase (e.g. `mvn -pl dragon-rider-webapi-gryphon-codex -am test`).

## Subfolder map
- `src/main/java/org/dragonrider/web/api` - Jersey application
  - `filter/` - API-key filter + listeners
  - `security/` - authN/authZ filters
  - `utils/` - HTTP client helpers
- `src/main/java/org/dragonrider/web/jersey2/store` - HTTP stores
- `src/test/java/org/dragonrider/web/api/test` - unit tests, sample apps; `embedded/`, `filter/`, `it/`
- `src/test/java/org/dragonrider/web/store` - `RelicVaultHttp` tests
- `src/test/resources` - XML fixtures and Spring contexts

## Navigation
- Parent: [repository root](../AGENTS.md)
- [src](src/AGENTS.md)
