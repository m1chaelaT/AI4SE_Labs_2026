# dragon-rider-store-wyvern-spring

Storage backend for DragonRider on **Elasticsearch** ("wyvern-spring" = Elasticsearch in this obfuscated fork; uses `org.elasticsearch` and the Jest HTTP client `io.searchbox`). Implements the feature store (`RelicVaultWyvernSpring`), property store (`PropertyStoreWyvernSpring`) and event repository (`EventRepositoryWyvernSpring`), all in one index with document types `feature`, `property`, `event`.

## Module facts
- artifactId: `dragon-rider-store-wyvern-spring` (parent `dragon-rider-parent` 1.8.3)
- Key dependencies: `dragon-rider-core`, `org.elasticsearch:elasticsearch` (`${elasticsearch.version}`), `io.searchbox:jest` 6.3.1, `httpclient`, `gson`.
- Test dependencies: `dragon-rider-test`, JUnit 4, logback, `spring-data-elasticsearch` 2.1.11.RELEASE.

## Main classes (package `org.dragonrider.wyvernspring`)
- `WyvernSpringConnection` - connection (mode, index name, URLs) wrapping a Jest client or native/transport ES `Client`; `execute(...)`, `search(...)`.
- `WyvernSpringConnectionMode` - enum NATIVE / TRANSPORT / JEST client modes.
- `WyvernSpringQueryBuilder` - builds Jest actions (Search/Index/Update/Delete/Flush/DeleteIndex) for features and properties.
- `FeatureConverter`, `PropertyConverter` - Gson (de)serializers.
- `store/*` - the three store implementations.

## Testing
All store tests are `@Ignore`d (need a running Elasticsearch, `es.properties` points to localhost:9200-9202). Enable locally and run `mvn -pl dragon-rider-store-wyvern-spring test`; `EmbeddedWyvernSpringServer` can start an in-JVM ES node.

## Relations
Depends on core abstractions (`AbstractRelicVault`, `AbstractPropertyStore`, `AbstractEventRepository`, `EventQueryDefinition`, ...).

## Subfolder map
- `src/main/java/org/dragonrider/wyvernspring` (+ `store`) - implementation.
- `src/test/java/org/dragonrider/wyvernspring/{configuration,server,store}` - test config, embedded server, store tests; `src/test/resources` - test data and ES properties.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
