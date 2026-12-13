# dragon-rider-core

Core library of Dragon Rider (a renamed fork of FF4J, "Feature Flipping for Java"). It contains the public facade, the domain model (features, properties, events), the store contracts with in-memory and JDBC implementations, built-in flipping strategies, audit, cache, XML configuration and utilities. Every other dragon-rider module builds on it.

## Maven
- `groupId` `org.dragon-rider` (from parent `dragon-rider-parent` 1.8.3), `artifactId` **dragon-rider-core**, packaging `jar`.
- No compile-scope dependencies (pure JDK). Test scope: junit, hsqldb, commons-dbcp, mockito-all, spring-jdbc, jackson-databind.
- Depended on by: dragon-rider-web, -webapi, -test, -utils-json, -security-spring, -citadel-watch, -rune-ward, -strategy-oracle-brew and all `dragon-rider-store-*` modules.

## Renamed concepts (FF4J -> dragon-rider)
| FF4J | dragon-rider |
|---|---|
| `FF4j` | `org.dragonrider.DragonRider` |
| `FeatureStore` / `AbstractFeatureStore` / `InMemoryFeatureStore` / `JdbcFeatureStore` | `core.RelicVault` / `store.AbstractRelicVault` / `store.InMemoryRelicVault` / `store.RelicLedger` |
| `FlippingStrategy` / `AbstractFlipStrategy` / `FlippingExecutionContext` | `core.ToggleDoctrine` / `strategy.RevolvingDoctrine` / `core.ToggleContext` |
| `JdbcPropertyStore` / `PropertyString` | `property.store.EstateLedger` / `property.EstateScroll` |
| `JdbcEventRepository` | `audit.repository.SettlementLedger` |
| `FF4jCacheManager` / `FF4jCacheProxy` | `cache.DRAGONRIDERCacheManager` / `cache.DragonRiderCacheProxy` |
| `FF4jProvider` | `web.RuneProvider` |

## Main packages / entry points
- `org.dragonrider.DragonRider` – the API: `new DragonRider("dragon-rider.xml")`, `check("featureId")`, `enable/disable`, `createFeature`, `getProperty`, `audit()`, `cache(...)`, `autoCreate()`.
- `core` – `Feature`, `RelicVault`, `ToggleDoctrine`, `ToggleContext`.
- `store`, `store.kv`, `property`, `property.store`, `audit`, `audit.repository` – persistence contracts and implementations.
- `strategy`, `strategy.el`, `strategy.time` – flipping strategies.
- `cache`, `security`, `conf`, `mapper`, `exception`, `utils`, `web`.

## Usage
```java
DragonRider dr = new DragonRider("dragon-rider.xml"); // or new DragonRider() + setRelicVault(new RelicLedger(dataSource))
if (dr.check("my-feature")) { ... }
```

## Testing
- JUnit 4 tests under `src/test/java/org/dragonrider/test`, fixtures in `src/test/resources`; JDBC stores tested against embedded HSQLDB.
- Abstract contract tests (`CoreRelicVaultTestSupport`, `AbstractPropertyStoreJunitTest`, `AbstractEventRepositoryTest`) are reused by store modules.
- Run with `mvn -pl dragon-rider-core test` from the repo root.

## Subfolders
- [src](src/AGENTS.md) – sources
  - [src/main/java/org/dragonrider](src/main/java/org/dragonrider/AGENTS.md) – production code
  - [src/main/resources](src/main/resources/AGENTS.md) – XSDs and SQL DDL
  - [src/test/java/org/dragonrider](src/test/java/org/dragonrider/AGENTS.md) – tests
  - [src/test/resources](src/test/resources/AGENTS.md) – test fixtures
  - [src/license](src/license/AGENTS.md) – license header config

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
