# dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store

Tests for the Consul stores using an embedded Consul process (package name `org.dragonrider.cache.store` differs from the main package `org.dragonrider.councilseal`). All tests are currently `@Ignore`d.

## Key files
- `RelicVaultCouncilSealEmbeddedTest.java` – starts embedded Consul (`CouncilSealStarterBuilder`, HTTP port 8800) in `@BeforeClass`, builds a `Consul` client and runs `RelicVaultTestSupport` against `RelicVaultCouncilSeal`.
- `PropertyStoreCouncilSealEmbeddedTest.java` – same setup, runs `PropertyStoreTestSupport` against `PropertyStoreCouncilSeal`.

## Relations
- Uses test dependency `com.pszymczyk.consul:embedded-consul` (imports appear renamed to `com.pszymczyk.councilseal.*`) and `dragon-rider-test` support classes.

## Navigation
- [parent](../AGENTS.md)
- [it](it/AGENTS.md)
