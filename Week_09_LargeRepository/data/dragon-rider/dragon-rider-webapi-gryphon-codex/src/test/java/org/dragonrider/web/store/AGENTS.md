# dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/store

Tests for the HTTP-backed feature store `RelicVaultHttp`.

## Key files
- `RelicVaultHttpTest.java` - extends `RelicVaultTestSupport` (dragon-rider-test) to run the generic store contract against `new RelicVaultHttp("http://localhost:9998/dragonrider")`, starting the server via `RelicVaultHttpTestIT` in `@BeforeClass`.
- `RelicVaultHttpTestIT.java` - `AbstractWebResourceTestIT` subclass used as the embedded Jersey server.

## Navigation
- Parent: [web](../AGENTS.md)
