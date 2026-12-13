# dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test

Test package for the Jersey 2 API: unit tests, sample applications, and subpackages for filter, embedded-server and resource integration tests.

## Key files
- `SampleDragonRiderJersey2Application.java` - concrete `DragonRiderApiApplicationGryphonCodex` built from a given `DragonRider` (no security); used by `AbstractWebResourceTestIT`.
- `JacksonMarshallingTest.java` - JSON marshalling of API beans.
- `ApiKeyBeanTest.java` - `ApiKey` bean accessors.
- `Base64EncodingTest.java` - Basic-auth Base64 encoding/decoding.

## Navigation
- Parent: [api](../AGENTS.md)
- [embedded](embedded/AGENTS.md) - embedded Grizzly tests
- [filter](filter/AGENTS.md) - filter unit tests
- [it](it/AGENTS.md) - resource integration tests (`*TestIT`)
