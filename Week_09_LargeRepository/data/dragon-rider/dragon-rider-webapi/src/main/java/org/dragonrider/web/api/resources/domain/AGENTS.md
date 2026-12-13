# dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain

Swagger-annotated (`@ApiModel`) DTO beans that represent dragon-rider objects in REST requests/responses (JSON via Jackson).

## Key files
- `FeatureApiBean.java` - feature: `uid`, `enable`, `description`, `group`, `permissions`, `toggledoctrine` (flipping strategy), `customProperties` (map of `PropertyApiBean`); converts to/from core `Feature`.
- `ToggleDoctrineApiBean.java` - flipping strategy: implementation `type` + `initParams`.
- `PropertyApiBean.java` - property: `name`, `description`, `type` (class name), `value`, `fixedValues`; converts to/from core `Property`.
- `GroupApiBean.java`, `GroupDescApiBean.java` - feature group (name + features).
- `RelicVaultApiBean.java` - feature store (RelicVault) summary: type, counts, feature and group lists, cache flag.
- `PropertyStoreApiBean.java` - property store summary.
- `CacheApiBean.java` - cache info (cached features/properties).
- `DragonRiderStatusApiBean.java` - global status: uptime, autocreate, version, store, event repository, authorization manager.
- `AuthorizationsManagerApiBean.java` - security/permissions manager info.
- `EventRepositoryApiBean.java`, `FeatureMonitoringApiBean.java` - monitoring data (hit counts, charts).
- `PieChartApiBean.java`, `PieSectorApiBean.java`, `BarChartApiBean.java`, `BarSeriesApiBean.java` - chart representations used in monitoring beans.
- `package-info.java` - package javadoc.

## Relations
- Built from dragon-rider-core objects (`Feature`, `Property`, `RelicVault`, `EventRepository`, chart/audit classes).
- Returned/consumed by the JAX-RS resources in `../` and by HTTP clients in dragon-rider-webapi-gryphon-codex (`RelicVaultHttp`, `PropertyStoreHttp`).

## Navigation
- Parent: [resources](../AGENTS.md)
