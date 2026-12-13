# dragon-rider-core/src/test/java/org/dragonrider/test

Main JUnit 4 test package of the core module; sub-packages mirror main packages.

## Key files
- `DragonRiderTest.java`, `DragonRiderInitializationTest.java`, `DragonRider_autocreate_multithreaded_Test.java` – tests for the `DragonRider` facade.
- `FeatureTest.java` – `Feature` bean.
- `AbstractDragonRiderTest.java` – base class building a `DragonRider` from XML; `AssertDragonRider.java` – fluent assertions (`assertThatFeatureExist`, ...).
- `TestConstantsDragonRider.java` – feature/property names used in test XML.
- `DefinedPermissionSecurityManager.java` – fixed-permission `AuthorizationsManager` for tests.

## Relations
- Uses resources in `src/test/resources`; abstract contract tests are reused by other modules (often via `dragon-rider-test`).

## Navigation
- [parent](../AGENTS.md)
- [audit](audit/AGENTS.md)
- [cache](cache/AGENTS.md)
- [parser](parser/AGENTS.md)
- [property](property/AGENTS.md)
- [security](security/AGENTS.md)
- [store](store/AGENTS.md)
- [strategy](strategy/AGENTS.md)
- [utils](utils/AGENTS.md)
- [web](web/AGENTS.md)
