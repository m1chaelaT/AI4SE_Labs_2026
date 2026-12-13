# dragon-rider-rune-ward/src/test/java/org/dragonrider/placeholder

Tests for XML placeholders (`@dragonriderProperty{..}`, `@dragonriderFeature{..}`) and field injection via `@DRAGONRIDERProperty` / `@DRAGONRIDERFeature`.

## Key files
- `PlaceHolderTest.java` - Spring JUnit4 test (`applicationContext-dragonrider-placeholder.xml`): checks `SampleBean` was filled from store and annotated fields (`pInt`, `pExo`, `AwesomeFeature`, optional missing ones) were injected.
- `SampleBean.java` - bean with `int p` and `boolean f` set through placeholders.
- `PropertyExotic.java` - custom `Property<String>` subtype (`fromString`) declared in `dragon-rider-test.xml` as `pExo`.

## Relations
- Exercises `org.dragonrider.spring.placeholder` and `org.dragonrider.spring.autowire` from `src/main`.

## Navigation
- [parent](../AGENTS.md)
