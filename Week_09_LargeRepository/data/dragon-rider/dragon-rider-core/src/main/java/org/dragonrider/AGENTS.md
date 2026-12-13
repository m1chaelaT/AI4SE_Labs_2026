# dragon-rider-core/src/main/java/org/dragonrider

Root package of the core library. Contains the main facade `DragonRider` and all core sub-packages.

## Key files
- `DragonRider.java` – public API (FF4J `FF4j` class). Constructors: `DragonRider()`, `DragonRider(String xmlFile)`, `DragonRider(InputStream)`. Main methods: `check(featureId[, ToggleContext])`, `checkOveridingStrategy(...)`, `enable/disable`, `enableGroup/disableGroup`, `createFeature(...)`, `delete`, `exist`, `getFeature`, `getFeatures`, `createProperty`, `getProperty`, `getPropertyAsString`, `importFeatures`, `exportFeatures`, `autoCreate()`, `audit()`, `cache(DRAGONRIDERCacheManager)`, `createSchema()`, setters for `RelicVault`, `PropertyStore`, `EventRepository`, `AuthorizationsManager`. Defaults: `InMemoryRelicVault`, `InMemoryPropertyStore`, `InMemoryEventRepository`.
- `package-info.java` – package doc.

## Relations
- Everything else in this module supports this facade; nearly every other dragon-rider module depends on it.

## Navigation
- [parent](../AGENTS.md)
- [audit](audit/AGENTS.md)
- [cache](cache/AGENTS.md)
- [conf](conf/AGENTS.md)
- [core](core/AGENTS.md)
- [exception](exception/AGENTS.md)
- [mapper](mapper/AGENTS.md)
- [property](property/AGENTS.md)
- [security](security/AGENTS.md)
- [store](store/AGENTS.md)
- [strategy](strategy/AGENTS.md)
- [utils](utils/AGENTS.md)
- [web](web/AGENTS.md)
