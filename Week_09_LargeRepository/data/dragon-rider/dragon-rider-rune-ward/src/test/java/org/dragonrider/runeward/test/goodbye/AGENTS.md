# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/goodbye

Test fixtures for `@Flip` with both `alterBean` and `alterClazz`, including exception propagation from the alternative implementation.

## Key files
- `GoodbyeService.java` - interface whose methods carry `@Flip(name="language-english", alterBean="goodbye.english")` or `@Flip(..., alterClazz=GoodbyeServiceEnglishImpl.class)`: `sayGoodbye`, `sayGoodbyeWithClass`, `sayGoodbyeThrowException`, `sayGoodbyeWithClassThrowException`, `sayGoodbye*InvocationTargetExceptionNull`.
- `GoodbyeServiceEnglishImpl.java` - `@Component("goodbye.english")`, "Goodbye"/"See you" + throwing variants.
- `GoodbyeServiceFrenchImpl.java` - `@Component("goodbye.french")`, default implementation ("Au revoir"/"A plus").
- `package-info.java` - license header only.

## Relations
- Used by `../../FeatureAdvisorTest.java` and `../../cglib/FeatureAdvisorCGLIBTest.java`; throws `../exception/ApplicationException`.
- Tests `DragonRider.isAlterBeanThrowInvocationTargetException()` behaviour in `FeatureAdvisor`.

## Navigation
- [parent](../AGENTS.md)
