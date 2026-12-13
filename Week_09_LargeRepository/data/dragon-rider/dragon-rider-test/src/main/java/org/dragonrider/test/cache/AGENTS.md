# dragon-rider-test/src/main/java/org/dragonrider/test/cache

Abstract JUnit contract test for feature/property cache managers (`DRAGONRIDERCacheManager`).

## Key files
- `AbstractCacheManagerJUnitTest.java` - subclasses implement `getCacheManager()`. Tests: `testPutOK`, `testPutSeveral`, `testPutAvoidDoublon`, `testEvictOK`, `testEvictFeatureNotExist`, `testClear`. `initialize()`/`clean()` run before/after each test.
- `package-info.java` - package doc ("SuperClasses to test CacheManager").

## Relations
- Used by cache modules (e.g. distributed-cache store modules) and by `InMemoryFeatureCache` in this module's `src/test/.../store`.

## Navigation
- [parent](../AGENTS.md)
