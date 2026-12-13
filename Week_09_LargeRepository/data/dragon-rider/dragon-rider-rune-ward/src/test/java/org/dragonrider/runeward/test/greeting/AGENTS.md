# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/greeting

Basic method-level `@Flip` fixtures (English default, French alternative) plus the main end-to-end test of AOP flipping and context handling.

## Key files
- `GreetingService.java` - interface: `sayHello` with `@Flip(name="language-french", alterBean="greeting.french")`, `sayHelloWithClass` with `alterClazz=GreetingServiceFrenchImpl.class`.
- `GreetingServiceEnglishImpl.java` - `@Component("greeting.english")` ("Hello"/"Hi").
- `GreetingServiceFrenchImpl.java` - `@Component("greeting.french")` ("Bonjour"/"Salut").
- `GreetingServiceTest.java` - Spring JUnit4 test (`applicationContext-dragonrider-runeward-test.xml`): toggles `language-french` / `context-french` and asserts output switches; covers `ContextLocation.PARAMETER` and thread-local context.
- `package-info.java` - license header only.

## Relations
- Uses fixtures from `../context`. Also used by `../../FeatureAdvisorTest.java` and `../../cglib`.

## Navigation
- [parent](../AGENTS.md)
