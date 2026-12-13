# dragon-rider-store-council-seal/src/main/java/org/dragonrider/councilseal

Root package of the Consul ("council-seal") backend: the Consul key/value driver and the key-prefix constants.

## Key files
- `CouncilSealConnection.java` – implements core's `KeyValueDriver<String,String>` on top of `com.orbitz.consul.Consul`. Default constructor uses `Consul.builder().build()` (local agent); `CouncilSealConnection(Consul)` accepts a preconfigured client. Exposes `getKeyValueClient()`, `getAgentClient()`, `getHealthClient()`, and the driver methods `existKey/getValue/putValue/deleteKey`, `registerFeature/unregisterFeature/getFeatureList`, `registerProperty/unregisterProperty/getPropertyList`, plus key builders `getFeatureKey`, `getPropertyKey`, `getHitCountKey`, `getMissKey`, `getAuditTrailKey`.
- `CouncilSealConstants.java` – key layout in Consul KV: `DRAGONRIDER`, `DRAGONRIDER/FEATURES/`, `DRAGONRIDER/PROPERTIES/`, `DRAGONRIDER/AUDIT/`, `DRAGONRIDER/HITS/`, `DRAGONRIDER/MISS/`.
- `package-info.java` – package Javadoc only.

## Relations
- Depends on `dragon-rider-core` (`org.dragonrider.store.kv.KeyValueDriver`, `org.dragonrider.audit.Event`) and `consul-client`.
- Used by the store classes in `store/`.

## Navigation
- [parent](../AGENTS.md)
- [store](store/AGENTS.md)
