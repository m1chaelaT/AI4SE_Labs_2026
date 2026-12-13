# dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api/utils

Jersey 2 HTTP client helpers.

## Key files
- `ClientHttpUtils.java` - `buildJerseyClient()` (registers `JacksonJsonProvider` + `DragonRiderJacksonMapper`), `createRequest(target, auth, mediaType)`, `invokeGetMethod` / `invokeDeleteMethod` / `invokePostMethod(target, auth)`, `buildAuthorization4ApiKey(key)`, `buildAuthorization4UserName(user, pwd)` (Basic header).

## Relations
- Used by the HTTP stores in `org.dragonrider.web.jersey2.store` and by the integration tests (`AbstractWebResourceTestIT`).

## Navigation
- Parent: [api](../AGENTS.md)
