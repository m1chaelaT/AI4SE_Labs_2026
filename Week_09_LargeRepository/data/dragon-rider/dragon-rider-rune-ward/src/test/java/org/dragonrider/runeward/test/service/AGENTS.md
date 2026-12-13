# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service

Whole-interface `@Flip` fixtures for beans registered with `@Service` and `@Repository` stereotypes (checks bean-name resolution in `FeatureAdvisor`).

## Key files
- `FlippingServiceStereotype.java` - interface `@Flip(name="language-french", alterBean="whole.french.service")`; `hello1()`, `hello2()`.
- `FlippingServiceEnglish.java` / `FlippingServiceFrench.java` - `@Service("whole.english.service")` / `@Service("whole.french.service")`.
- `FlippingRepositoryStereotype.java` - same, alterBean `whole.french.repo`.
- `FlippingRepositoryEnglish.java` / `FlippingRepositoryFrench.java` - `@Repository` beans.
- `FlippingServiceTest.java`, `FlippingRepositoryTest.java` - toggle `language-french` and assert output.
- `package-info.java` - license header only.

## Navigation
- [parent](../AGENTS.md)
