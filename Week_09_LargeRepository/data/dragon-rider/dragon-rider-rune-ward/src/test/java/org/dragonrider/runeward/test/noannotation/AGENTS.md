# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/noannotation

Fixtures for beans declared in XML (no `@Component`) so `FeatureAdvisor.getExecutedBeanName` must resolve bean names from the application context.

## Key files
- `GreetingService2.java` - interface with `@Flip` on `sayHello` (alterBean `greeting.noannotation.french`), `sayHelloWithClass` (alterClazz French), `sayHallow` (alterClazz `GreetingServiceGermanImpl`, feature `language-german`).
- `GreetingServiceEnglishImpl2.java`, `GreetingServiceFrenchImpl2.java`, `GreetingServiceGermanImpl.java` - plain implementations (Hello / Bonjour / Guten Tag).
- `RuneWardWithoutAnnotationTest.java` - uses `applicationContext-no-annotation.xml` (explicit `ff.advisor` and `ff.autoproxy` beans).

## Navigation
- [parent](../AGENTS.md)
