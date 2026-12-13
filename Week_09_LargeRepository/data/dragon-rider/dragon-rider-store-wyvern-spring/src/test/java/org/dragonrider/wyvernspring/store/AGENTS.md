# dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/store

Contract tests for the Elasticsearch stores (all classes `@Ignore`d; need Elasticsearch).

## Key files
- `RelicVaultWyvernSpringTest.java` - extends `RelicVaultTestSupport`; `initStore()` builds `RelicVaultWyvernSpring` with `dragon-rider.xml`; overrides `enablePause()` for ES refresh latency.
- `PropertyStoreWyvernSpringTest.java` - extends `PropertyStoreTestSupport`.
- `EventRepositoryWyvernSpringTest.java` - extends `EventRepositoryTestSupport`.

## Navigation
- [parent](../AGENTS.md)
