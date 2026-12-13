# dragon-rider-store-raven-roost/src/test/java/org/dragonrider/cache

Unit tests of the Ehcache cache manager (in-process Ehcache, no server).

## Key files
- `RavenRoostCacheManagerTest.java` - runs core's `AbstractCacheManagerJUnitTest` against `FeatureCacheProviderRavenRoost`.
- `RavenRoostCacheManagerTest2.java` - uses a `DragonRider` instance with the cache, checks cached features after create.
- `RavenRoostCacheProviderTest.java` - FeatureStore contract (`RelicVaultTestSupport`) through `DragonRiderCacheProxy` over in-memory stores loaded from `test-ravenroostProvider.xml`.
- `RavenRoostCacheProviderBisTest.java` - PropertyStore contract (`PropertyStoreTestSupport`) through the same proxy.

## Navigation
- [parent](../AGENTS.md)
