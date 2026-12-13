# dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/embedded

Integration tests running the API in an embedded Grizzly HTTP server.

## Key files
- `AbstractEmbeddedGrizzlyIntegrationTest.java` - base class: starts/stops a Grizzly server (`@BeforeClass`/`@Before`/`@After`) and exposes a Jersey `WebTarget` on `http://HOST:PORT`.
- `DRAGONRIDERIntegrationTest.java` - calls API endpoints against the embedded server.

## Navigation
- Parent: [test](../AGENTS.md)
