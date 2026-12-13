# dragon-rider-store-wyvern-spring/src/main/java/org/dragonrider/wyvernspring

Package `org.dragonrider.wyvernspring`: Elasticsearch connection, query building and JSON conversion.

## Key files
- `WyvernSpringConnection.java` - ctor `(WyvernSpringConnectionMode mode, String indexName, URL... url)`; builds a `JestClient` (HTTP) or ES `Client`; `execute(Action[, allowFailure])`, `search(Action[, allowFailure])`, getters/setters for client, index name, URL set.
- `WyvernSpringConnectionMode.java` - enum `NATIVE_HERALDHALLENT`, `TRANSPORT_HERALDHALLENT`, `JEST_HERALDHALLENT` (obfuscated NATIVE_CLIENT / TRANSPORT_CLIENT / JEST_CLIENT).
- `WyvernSpringQueryBuilder.java` - factory of Jest actions: `queryGetFeatureById`, `queryCreateFeature`, `queryReadAllFeatures`, `queryUpdateFeature`, `queryDeleteFeature`, `queryEnable/queryDisable`, `getFeatureTechId`, `getFeatureTechIdByGroup`, `queryReadGroup`, property equivalents (`queryCreateProperty`, `queryPropertyByName`, `queryReadAllProperties`, `queryDeletePropertyByName`, `getPropertyTechIdByName`), `queryClear`, `queryFlushIndex`.
- `FeatureConverter.java` / `PropertyConverter.java` - Gson `JsonSerializer`/`JsonDeserializer` for `Feature` and `Property<?>`.
- `WyvernSpringConstants.java` - document types `feature`, `property`, `event`.

## Relations
Used by `store/*`.

## Navigation
- [parent](../AGENTS.md)
- [store](store/AGENTS.md)
