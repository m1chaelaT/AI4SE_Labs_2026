# dragon-rider-test

Shared test toolkit for the whole dragon-rider project. It provides a fluent assertion API (`AssertDragonRider`), a reference feature/property dataset, and abstract JUnit "contract" tests that every store implementation (`RelicVault` feature stores, `PropertyStore`, `EventRepository`, cache managers) extends to prove it behaves like the reference in-memory implementation.

## Module facts
- artifactId: `dragon-rider-test` (groupId `org.dragon-rider`, parent `dragon-rider-parent`), packaging `jar`.
- Compile dependencies: `dragon-rider-core`, `junit` (compile scope, because test classes are in `src/main`), `jcl-over-slf4j`, `logback-classic`.
- Test-only dependencies: `hsqldb`, `mockito-all`, `spring-jdbc`.
- `.gitignore` ignores `/bin`.

## Main entry points
- `org.dragonrider.test.AssertDragonRider` - fluent assertions on a `DragonRider` instance.
- `org.dragonrider.test.TestsDragonRiderConstants` - ids of features/groups/roles in the dataset.
- `org.dragonrider.test.store.RelicVaultTestSupport` - implement `initStore()`.
- `org.dragonrider.test.propertystore.PropertyStoreTestSupport` - implement `initPropertyStore()`.
- `org.dragonrider.test.audit.EventRepositoryTestSupport` - implement `initRepository()`.
- `org.dragonrider.test.cache.AbstractCacheManagerJUnitTest` - implement `getCacheManager()`.
- `org.dragonrider.test.security.DefaultAuthorisationManager` - in-memory `AuthorizationsManager`.
- Dataset: `src/main/resources/test-dragon-rider-features.xml`.

## How to use
Add `dragon-rider-test` with `<scope>test</scope>` to a store module, create a test class extending the relevant `*TestSupport`, return your implementation from the abstract factory method, and load the dataset into it so the inherited tests see the expected 5 features. Examples: `src/test/java/org/dragonrider/test/store/InMemory*Test.java`.

Caution: `TestsDragonRiderConstants.TEST_FEATURES_FILE` is `"test-dragonrider-features.xml"` while the resource file here is `test-dragon-rider-features.xml`; check naming when fixing dataset-loading failures.

## Relations
- Used in test scope by: citadel-watch, rune-ward, utils-json, webapi-gryphon-codex and almost all `dragon-rider-store-*` modules.
- Changing the dataset or a contract test affects all of those modules.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
