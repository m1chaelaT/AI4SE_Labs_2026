# dragon-rider (repository root)

**dragon-rider** ("Feature Flipping for Java") is a multi-module Maven project, `org.dragon-rider:dragon-rider-parent:1.8.3`, Java 1.8, Apache 2.0 license. It is a renamed fork of **FF4J**, a library for the *feature toggle* practice: you can turn features on and off at runtime, limit them to user roles or groups, decide them with custom strategies, keep them in many storage backends, audit their usage, and manage them through a web console, REST API, JMX or CLI.

## Naming map (FF4J → dragon-rider)
The fork renamed many identifiers, so concepts don't always appear under their usual names.

| FF4J concept | dragon-rider name |
|---|---|
| `FF4j` facade | `org.dragonrider.DragonRider` |
| `FeatureStore` | `RelicVault` (`AbstractRelicVault`, `RelicVault<Tech>`) |
| `FlippingStrategy` | `ToggleDoctrine` |
| `FlippingExecutionContext` | `ToggleContext` |
| `PropertyString` | `EstateScroll` |
| JDBC stores | `RelicLedger` / `EstateLedger` / `SettlementLedger` (core) |
| `FF4jProvider` | `RuneProvider` |
| `ff4j-aop` / `ff4j-cli` / `ff4j-jmx` | `rune-ward` / `herald-hall` / `citadel-watch` |

Module names also hide the technology they use. The [Store modules](#store-modules) table below shows which one each store module uses.

**Rename leftovers (known pitfalls):** many resource files, XML bean class names and `META-INF` descriptors still use `dragon-rider` / `org.dragon-rider.*`. The Java code expects `dragonrider` / `org.dragonrider.*`. Some test fixtures and Spring contexts therefore fail to resolve. Example: code loads `dragonrider.xml`, but the file on disk is `dragon-rider.xml`. The renaming also changed some third-party import names, such as `org.apache.emberforge` for Ignite. Each module's AGENTS.md lists its own cases.

## Build
- Run `mvn clean install` from this folder. It builds all modules listed in [pom.xml](pom.xml). The parent POM manages dependency and plugin versions: Spring 4.3.x, Jackson 2.10, Jersey 2.22, JUnit 4, and others.
- [`src/license`](src/AGENTS.md) holds the license headers used by `license-maven-plugin`.
- `.java-version` pins the JDK version.

## Module map

### Core and shared
- [dragon-rider-core](dragon-rider-core/AGENTS.md) — the core library, with no dragon-rider dependencies. It contains:
  - the `DragonRider` facade and the `Feature` model;
  - the store contracts `RelicVault` (features), `PropertyStore` and `EventRepository`;
  - built-in strategies, the audit system and the cache proxy;
  - an XML config parser with XSDs, SQL DDL, and in-memory, JDBC and key/value stores;
  - web/API config types (`ApiConfig`, `RuneProvider`).

  Every other module depends on it.
- [dragon-rider-test](dragon-rider-test/AGENTS.md) — shared test kit, shipped in `src/main`:
  - `AssertDragonRider` (fluent assertions on a `DragonRider`);
  - the shared dataset `test-dragon-rider-features.xml`;
  - abstract contract tests that store modules extend: `RelicVaultTestSupport`, `PropertyStoreTestSupport`, `EventRepositoryTestSupport` and `AbstractCacheManagerJUnitTest`.
- [dragon-rider-utils-json](dragon-rider-utils-json/AGENTS.md) — JSON serialisation for Feature, Property and Event, built on Jackson: the `*JsonParser` classes, `DragonRiderCustomObjectMapper` and the `JsonString*Mapper` classes. Used by the web API and by many store modules.

### Integration
- [dragon-rider-rune-ward](dragon-rider-rune-ward/AGENTS.md) — Spring integration:
  - AOP: the `@Flip` annotation, handled by `FeatureAdvisor` and `FeatureAutoProxy`;
  - an XML namespace, `<dragonrider:dragonrider>`;
  - property placeholders `@dragonriderProperty{}` and `@dragonriderFeature{}`;
  - field injection with `@DRAGONRIDERFeature` and `@DRAGONRIDERProperty`.
- [dragon-rider-security-spring](dragon-rider-security-spring/AGENTS.md) — `SpringSecurityAuthorisationManager`, which takes the current user and roles from Spring Security.
- [dragon-rider-strategy-oracle-brew](dragon-rider-strategy-oracle-brew/AGENTS.md) — a Drools rule-engine `ToggleDoctrine`, `DragonRiderOracleBrewToggleDoctrine`.
- [dragon-rider-citadel-watch](dragon-rider-citadel-watch/AGENTS.md) — JMX MBeans, exposed through Spring:
  - `DRAGONRIDERMBean`, which can enable/disable features and grant roles;
  - `RelicVaultMBeanSpring`.
- [dragon-rider-herald-hall](dragon-rider-herald-hall/AGENTS.md) — an interactive command-line shell (`MainHeraldHall`, `DragonRiderHeraldHallProcessor`). It depends on rune-ward and store-rune-coffer.

### Web
- [dragon-rider-web](dragon-rider-web/AGENTS.md) — the admin web console, built with Thymeleaf and Bootstrap.
  - Entry point: `DragonRiderDispatcherServlet`, configured with the init-param `runeprovider`.
  - Also contains the legacy `HeraldServlet` console, a JSP taglib and static assets.
- [dragon-rider-webapi](dragon-rider-webapi/AGENTS.md) — the REST API definition, not tied to a runtime: JAX-RS 1.1 resources under `/dragonrider`, Swagger annotations, `*ApiBean` DTOs and a security context.
- [dragon-rider-webapi-gryphon-codex](dragon-rider-webapi-gryphon-codex/AGENTS.md) — the Jersey 2 runtime for that API.
  - `DragonRiderApiApplicationGryphonCodex` is the `ResourceConfig` you subclass.
  - Includes authentication/authorisation filters and API-key validation.
  - Includes HTTP client stores, `RelicVaultHttp` and `PropertyStoreHttp`, for using a remote server as a store.

### Store modules
Each store module implements the core contracts for one backend. The columns show which of the three stores it provides: F = FeatureStore (`RelicVault*`), P = PropertyStore, E = EventRepository.

| Module | Backend | F | P | E |
|---|---|---|---|---|
| [store-council-seal](dragon-rider-store-council-seal/AGENTS.md) | HashiCorp Consul KV | ✓ | ✓ | |
| [store-dragon-hoard](dragon-rider-store-dragon-hoard/AGENTS.md) | Apache CouchDB (Ektorp) | ✓ | ✓ | ✓ (partial) |
| [store-ember-forge](dragon-rider-store-ember-forge/AGENTS.md) | Apache Ignite (via JCache / rune-coffer) | ✓ | ✓ | |
| [store-ember-ledger](dragon-rider-store-ember-ledger/AGENTS.md) | Netflix Archaius (via guild-charter) | | ✓ | |
| [store-goblin-vault](dragon-rider-store-goblin-vault/AGENTS.md) | Apache HBase | ✓ | ✓ | ✓ |
| [store-guild-charter](dragon-rider-store-guild-charter/AGENTS.md) | Apache Commons Configuration | | ✓ | |
| [store-knot-weaver](dragon-rider-store-knot-weaver/AGENTS.md) | Neo4j | ✓ | ✓ | |
| [store-phoenix-nest](dragon-rider-store-phoenix-nest/AGENTS.md) | Redis (Jedis) + cache manager | ✓ | ✓ | ✓ |
| [store-raven-roost](dragon-rider-store-raven-roost/AGENTS.md) | Ehcache 2 / Terracotta + cache manager | ✓ | ✓ | stub |
| [store-rune-coffer](dragon-rider-store-rune-coffer/AGENTS.md) | JCache JSR-107 (generic) + cache manager | ✓ | ✓ | |
| [store-shaman-scroll-v3](dragon-rider-store-shaman-scroll-v3/AGENTS.md) | MongoDB driver 3.x | ✓ | ✓ | ✓ (save only) |
| [store-sorceress-chronicle](dragon-rider-store-sorceress-chronicle/AGENTS.md) | Apache Cassandra (DataStax) | ✓ | ✓ | ✓ |
| [store-spring-sky-charter](dragon-rider-store-spring-sky-charter/AGENTS.md) | Spring Cloud Config bridge | | ✓ | |
| [store-storm-forge](dragon-rider-store-storm-forge/AGENTS.md) | Hazelcast (via JCache / rune-coffer) | ✓ | ✓ | |
| [store-titan-hold-griffin-seal](dragon-rider-store-titan-hold-griffin-seal/AGENTS.md) | AWS SSM Parameter Store | | ✓ | |
| [store-titan-hold-phoenix-vault](dragon-rider-store-titan-hold-phoenix-vault/AGENTS.md) | AWS DynamoDB | ✓ | ✓ | |
| [store-titan-vault](dragon-rider-store-titan-vault/AGENTS.md) | Couchbase | ✓ | ✓ | stub |
| [store-willow-ledger](dragon-rider-store-willow-ledger/AGENTS.md) | Spring JDBC (`JdbcTemplate`) | ✓ | ✓ | ✓ |
| [store-wyvern-spring](dragon-rider-store-wyvern-spring/AGENTS.md) | Elasticsearch (Jest) | ✓ | ✓ | ✓ |

Most store modules also use `dragon-rider-utils-json` for serialisation and `dragon-rider-test` for their contract tests. Many of their tests are `@Ignore`d or need external infrastructure such as Docker, LocalStack or a running server.

## Dependency overview
```
core ◄── test, utils-json, rune-ward, security-spring, citadel-watch, strategy-oracle-brew, web, all stores
utils-json ◄── webapi ◄── webapi-gryphon-codex ; many stores
rune-coffer ◄── ember-forge, storm-forge, herald-hall
guild-charter ◄── ember-ledger
rune-ward ◄── herald-hall
```

## Working in this repo
- New backend: copy an existing `dragon-rider-store-*` module. Extend `AbstractRelicVault` / `AbstractPropertyStore` / `AbstractEventRepository` from core, and make the tests extend the contract tests in `dragon-rider-test`.
- New strategy: implement `ToggleDoctrine`; see `org.dragonrider.strategy` in core.
- Every folder has its own AGENTS.md. Start at the module root's file and follow the Navigation links down.

## Navigation
- [src](src/AGENTS.md)
- Modules: see the module map above. Each entry links to that module's AGENTS.md.
