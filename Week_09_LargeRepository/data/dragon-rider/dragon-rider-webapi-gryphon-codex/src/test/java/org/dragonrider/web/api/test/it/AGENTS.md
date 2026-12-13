# dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it

Jersey Test Framework (`JerseyTest`, Grizzly provider) integration tests for every REST resource; names end in `TestIT`.

## Key files
- `AbstractWebResourceTestIT.java` - base `JerseyTest`: `configure()` enables traffic logging, sets client from `ClientHttpUtils.buildJerseyClient()`, and deploys `SampleDragonRiderJersey2Application` with a test `DragonRider`.
- `DRAGONRIDERResource2TestIT.java` - `/dragonrider` status and check endpoints.
- `FeatureResource2GetTestIT`, `...PostTestIT`, `...PutCreateTestIT`, `...PutUpdateAuth1/2TestIT`, `...PutUpdateGroup1/2TestIT`, `...DeleteTestIT` - `FeatureResource` operations.
- `FeaturesResource2TestIT.java`, `RelicVaultResource2TestIT.java` - `/store` and feature list.
- `GroupResourceTestIT.java`, `GroupsResourceGetTestIT.java` - group endpoints.
- `SecuredJersey2Application.java` - application with authentication + authorization (`ApiConfigBuilder...withAuthentication().withAutorization()`, test api keys and users).
- `SecuredDRAGONRIDERResourceTestIT.java` - exercises the secured application (401/403 paths).

## Navigation
- Parent: [test](../AGENTS.md)
