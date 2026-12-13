# dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/jersey2/store

Remote store implementations that talk to a dragon-rider REST API over HTTP (Jersey 2 client), so a client app can use a remote server as its feature/property store.

## Key files
- `RelicVaultHttp.java` - extends core `AbstractRelicVault` (feature store). Constructors `(rootApiUrl)`, `(rootApiUrl, apiKey)`, `(rootApiUrl, username, password)`. Implements `read`, `readAll`, `exist`, `create`, `update`, `delete`, `enable`/`disable`, `grantRoleOnFeature`/`removeRoleFromFeature`, `addToGroup`/`removeFromGroup`, `enableGroup`/`disableGroup`, `readGroup`, `existGroup`, `readAllGroups`, `clear`, `createSchema` by calling `/store/...` endpoints; JSON via `FeatureJsonParser`.
- `PropertyStoreHttp.java` - extends core `AbstractPropertyStore`; same constructors; `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema` against `/propertyStore/...`; JSON via `PropertyJsonParser`.

## Relations
- Uses `ClientHttpUtils` (`../../api/utils`), path constants from `DragonRiderWebConstants` (dragon-rider-core), parsers from dragon-rider-utils-json.
- Tested by `src/test/java/org/dragonrider/web/store/RelicVaultHttpTest` (via `RelicVaultTestSupport` from dragon-rider-test). Example Spring wiring in `src/test/resources/spring-context.xml`.

## Navigation
- Parent: [jersey2](../AGENTS.md)
