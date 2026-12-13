# dragon-rider-test/src/main/java/org/dragonrider/test

Root package of the shared test toolkit: fluent assertions, a shared test dataset definition, and abstract contract tests per store type.

## Key files
- `AssertDragonRider.java` - fluent assertion helper built around a `DragonRider` instance. Methods return `this`, e.g. `assertThatFeatureExist`, `assertThatFeatureFlipped`, `assertThatFeatureIsEnabled/Disabled`, `assertThatStoreHasSize`, `assertThatGroupExist`, `assertThatFeatureHasRole`, `assertThatFeatureIsInGroup`, `assertThatFeatureHasToggleDoctrine`, `assertThatFeatureHasProperty`, `assertThatPropertyExist`; `setPause(int)` / `waitSomeSeconds()` for slow stores.
- `TestsDragonRiderConstants.java` - constants describing the shared dataset: `EXPECTED_FEATURES_NUMBERS = 5`, features `F1..F4` (`first`, `second`, `third`, `forth`), `AWESOME`, groups `G0`/`G1`, roles `USER`, `ADMINISTRATOR`, `BETA-TESTER`, and `TEST_FEATURES_FILE = "test-dragonrider-features.xml"` (note: the resource in this module is named `test-dragon-rider-features.xml`).
- `package-info.java` - "Provide utilities for tests."

## Relations
- Depends on `dragon-rider-core`. Consumed (test scope) by most `dragon-rider-store-*` modules and others.

## Navigation
- [parent](../AGENTS.md)
- [audit](audit/AGENTS.md)
- [cache](cache/AGENTS.md)
- [propertystore](propertystore/AGENTS.md)
- [security](security/AGENTS.md)
- [store](store/AGENTS.md)
