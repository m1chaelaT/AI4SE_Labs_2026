# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward

Tests for the `org.dragonrider.runeward` AOP feature-flipping package (`@Flip`, `FeatureAdvisor`, `FeatureAutoProxy`).

## Key files
- `FeatureAdvisorTest.java` - Spring JUnit4 test (`applicationContext-dragonrider-runeward-test.xml`): creates/enables features, asserts alterBean switching ("Hello" -> "Bonjour") and qualified implementation ordering (goodbye).
- `FeatureAdvisorBisTest.java` - `@Ignore`d check that an invalid `@Flip` setup raises `IllegalArgumentException`.

## Navigation
- [parent](../AGENTS.md)
- [cglib](cglib/AGENTS.md), [tag](tag/AGENTS.md), [test](test/AGENTS.md)
