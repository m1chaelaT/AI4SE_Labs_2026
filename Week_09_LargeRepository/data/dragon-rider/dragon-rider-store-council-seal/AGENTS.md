# dragon-rider-store-council-seal

Storage backend that persists dragon-rider features and properties in the **HashiCorp Consul** key/value store ("council-seal" is the obfuscated name for Consul). It is a thin adapter: core's generic key/value stores do the work, this module supplies a Consul `KeyValueDriver`.

## Build facts (pom.xml)
- artifactId: `dragon-rider-store-council-seal` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), Java 1.8.
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `com.orbitz.consul:consul-client` 0.14.0, Jackson (annotations/core/databind/datatype-guava), `jansi`.
- Test: `dragon-rider-test`, JUnit 4, logback, `com.pszymczyk.consul:embedded-consul` 0.3.1.

## Main classes
- `org.dragonrider.councilseal.CouncilSealConnection` – `KeyValueDriver<String,String>` over the Consul `KeyValueClient`; keys under `DRAGONRIDER/FEATURES/`, `/PROPERTIES/`, `/AUDIT/`, `/HITS/`, `/MISS/` (`CouncilSealConstants`).
- `org.dragonrider.councilseal.store.RelicVaultCouncilSeal` – feature store (`RelicVault`, extends `KeyValueRelicVault`).
- `org.dragonrider.councilseal.store.PropertyStoreCouncilSeal` – property store (extends `KeyValuePropertyStore`).
- Implements: FeatureStore (RelicVault) + PropertyStore. No EventRepository.

## Usage sketch
```java
CouncilSealConnection conn = new CouncilSealConnection(Consul.builder().withUrl("http://localhost:8500").build());
RelicVault features = new RelicVaultCouncilSeal(conn);
PropertyStore props = new PropertyStoreCouncilSeal(conn);
```

## Testing
- `mvn -pl dragon-rider-store-council-seal test` (from repo root). All four test classes are `@Ignore`d: `*EmbeddedTest` start an embedded Consul on port 8800, `it/*TestIT` expect a local Consul agent. Remove `@Ignore` to run them.
- Tests extend the contract suites `RelicVaultTestSupport` / `PropertyStoreTestSupport` from `dragon-rider-test`.
- Gotchas: tests import `"dragonrider.xml"` while the fixture is `dragon-rider.xml`; test package is `org.dragonrider.cache.store` (not `councilseal`); embedded-consul imports look renamed (`com.pszymczyk.councilseal`).

## Map
- [src](src/AGENTS.md)
  - `src/main/java/org/dragonrider/councilseal` – driver + constants; `.../store` – store classes.
  - `src/test/java/org/dragonrider/cache/store` (+ `it/`) – tests; `src/test/resources` – XML fixture.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
