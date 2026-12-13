# dragon-rider-store-raven-roost/src/main/java/org/dragonrider/ravenroost

Ehcache ("RavenRoost") bootstrap helpers shared by the stores in this module.

## Key files
- `DragonRiderRavenRoostWrapper.java` - lazily creates an Ehcache `CacheManager` from a `Configuration`, from an XML resource on the classpath (`(String xmlRavenRoostConfig)`, throws `IllegalArgumentException` if missing) or from the default config file; exposes `getCacheFeatures()` and `getCacheProperties()` (caches `dragonriderCacheFeatures` / `dragonriderCacheProperties`, created if absent).
- `DRAGONRIDERRavenRoostConstants.java` - `DEFAULT_TIME_TO_LIVE = 120`, `DEFAULT_TIME_TO_IDLE = 120`, cache names `dragonriderCacheFeatures`, `dragonriderCacheProperties`.
- `package-info.java` - package javadoc.

## Relations
- Depends on `net.sf.ehcache`. Used by `org.dragonrider.store.RelicVaultRavenRoost` / `PropertyStoreRavenRoost`.

## Navigation
- [parent](../AGENTS.md)
