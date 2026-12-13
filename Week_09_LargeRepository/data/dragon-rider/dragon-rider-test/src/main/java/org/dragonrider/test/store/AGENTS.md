# dragon-rider-test/src/main/java/org/dragonrider/test/store

Abstract JUnit contract test that every `RelicVault` (feature store) implementation must pass.

## Key files
- `RelicVaultTestSupport.java` - subclasses implement `initStore()`; optional `enablePause()` for eventually-consistent stores. `setUp()` builds a `DragonRider` and an `AssertDragonRider`. Large test suite: read / readAll, enable / disable, create, update, delete, roles (grant/remove), groups (enableGroup, addToGroup, readGroup, ...), toggle strategies and custom properties, with argument-validation (`IllegalArgumentException`) and `FeatureNotFoundException` cases. Reference store is `new InMemoryRelicVault(TEST_FEATURES_FILE)`.
- `package-info.java` - package doc.

## Relations
- Extended by `dragon-rider-store-*` modules' store tests and by `InMemoryRelicVaultTest` in `src/test`.
- Uses constants from `TestsDragonRiderConstants` (feature ids F1..F4, groups, roles).

## Navigation
- [parent](../AGENTS.md)
