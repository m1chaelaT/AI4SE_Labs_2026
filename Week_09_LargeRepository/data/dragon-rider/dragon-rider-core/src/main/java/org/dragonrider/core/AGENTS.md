# dragon-rider-core/src/main/java/org/dragonrider/core

Central domain model of the toggle library: the `Feature`, the feature store contract and the flipping-strategy contract (renamed FF4J concepts).

## Key files
- `Feature.java` – feature flag: `uid`, `enable`, `description`, `group`, `permissions` (roles), `flippingStrategy` (`getToggleDoctrine()`), `customProperties`; `toJson()`.
- `RelicVault.java` – feature store interface (FF4J `FeatureStore`): `create`, `read`, `readAll`, `update`, `delete`, `exist`, `enable/disable`, group ops (`enableGroup`, `readGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`), `grantRoleOnFeature`, `removeRoleFromFeature`, `importFeatures`, `clear`, `createSchema`.
- `ToggleDoctrine.java` – flipping strategy interface (FF4J `FlippingStrategy`): `init(featureName, initParams)`, `getInitParams()`, `evaluate(featureName, RelicVault, ToggleContext)`.
- `ToggleContext.java` – execution context (key/value parameters) passed to strategies (FF4J `FlippingExecutionContext`).

## Relations
- Implemented by `store` (in-memory, JDBC, KV), `cache.DragonRiderCacheProxy`, `audit.proxy`, and all `dragon-rider-store-*` modules; strategies in `strategy` implement `ToggleDoctrine`.

## Navigation
- [parent](../AGENTS.md)
