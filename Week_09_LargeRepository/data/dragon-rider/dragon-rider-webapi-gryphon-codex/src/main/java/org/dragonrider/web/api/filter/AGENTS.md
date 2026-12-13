# dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api/filter

Jersey 2 request filters and event listeners (API-key validation, request logging).

## Key files
- `ApiKey.java` - bean: `userId`, `value`, `expirationTime`.
- `ApiKeyValidatorFilter.java` - `ContainerRequestFilter` requiring header `X-DRAGONRIDER-APIKEY` (`HEADER_APIKEY`); rejects (401 `WebApplicationException`) missing, unknown or expired keys. Keys held in a static map (`get/setValidApiKeysMap`). Not registered automatically by the application.
- `JerseyApplicationEventListener.java` - `@Provider` `ApplicationEventListener`; logs application lifecycle and returns a `JerseyRequestEventListener` per request.
- `JerseyRequestEventListener.java` - `@Provider` `RequestEventListener` logging request events.

## Relations
- Listeners are registered by `DragonRiderApiApplicationGryphonCodex`. Tested by `src/test/.../api/test/filter/ApiKeyValidatorFilterTest` and `ApiKeyBeanTest`.

## Navigation
- Parent: [api](../AGENTS.md)
