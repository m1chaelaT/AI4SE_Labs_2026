# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/wholeclass

Whole-interface `@Flip` fixtures with `@Component` beans: every method of the interface switches implementation together.

## Key files
- `WholeClassFlipping.java` - interface `@Flip(name="language-french", alterBean="whole.french")`; `hello1()`, `hello2()`.
- `WholeClassFlippingEnglish.java` - `@Component("whole.english")`.
- `WholeClassFlippingFrench.java` - `@Component("whole.french")`.
- `WholeClassFlippingTest.java` - toggles `language-french` and asserts both methods switch.
- `package-info.java` - license header only.

## Relations
- `whole.english` is also injected in `../../cglib/FeatureAdvisorCGLIBTest.java`.

## Navigation
- [parent](../AGENTS.md)
