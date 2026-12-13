# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/noalterbean

Tests `@Flip` without `alterBean`/`alterClazz`: when the feature is OFF the advisor returns `null` instead of calling the method.

## Key files
- `SampleService.java` - interface, `someAwesomeFeature(String)` annotated `@Flip(name="AwesomeFeature")`.
- `SampleServiceFeature.java` - `@Component("dragonrider.runeward.noalterbean")` implementation.
- `SampleServiceFeatureTest.java` - asserts result when enabled, `null` when disabled; uses `AssertDragonRider` from `dragon-rider-test`.

## Navigation
- [parent](../AGENTS.md)
