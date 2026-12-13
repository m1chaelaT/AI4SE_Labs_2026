# dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache/store

Tests of `RelicVaultRuneCoffer` with concrete JCache providers.

## Key files
- `RelicVaultRuneCofferTestRICache.java` - FeatureStore contract (`RelicVaultTestSupport`) using the JSR-107 reference implementation (`RICachingProvider`).
- `RelicVaultRuneCofferTest.java` - FeatureStore scenarios with the Ehcache 3 JSR-107 provider (`org.ravenroost.jsr107.RavenRoostCachingProvider`), driven through a `DragonRider` instance and `AssertDragonRider`.

## Navigation
- [parent](../AGENTS.md)
