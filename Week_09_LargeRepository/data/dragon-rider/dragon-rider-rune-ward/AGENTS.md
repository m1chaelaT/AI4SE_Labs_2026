# dragon-rider-rune-ward

Spring integration module for DragonRider (the FF4J "aop" module renamed). It provides annotation-driven feature flipping through Spring AOP (`@Flip`), a custom Spring XML namespace to declare the `DragonRider` bean, XML placeholders resolved from the feature/property stores, and annotation-based field injection of features and properties.

## Maven
- artifactId: `dragon-rider-rune-ward` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), packaging `jar`.
- Compile deps: `dragon-rider-core`, `slf4j-api`, `spring-context`.
- Test deps: `dragon-rider-test` (e.g. `AssertDragonRider`), `spring-test`, `spring-aspects`.
- Consumed by: `dragon-rider-herald-hall` (declares it as a dependency).

## Main packages / entry points
- `org.dragonrider.runeward` - `@Flip` annotation, `ContextLocation`, `FeatureAdvisor` (`ff.advisor`, the `MethodInterceptor` that routes calls to `alterBean`/`alterClazz` when the feature is ON) and `FeatureAutoProxy` (`ff.autoproxy`, auto-proxy creator for `@Flip`-annotated interfaces).
- `org.dragonrider.spring.autowire` - `@DRAGONRIDERFeature`, `@DRAGONRIDERProperty`, `AutowiredDRAGONRIDERBeanPostProcessor`.
- `org.dragonrider.spring.namespace` - `DragonRiderNameSpaceHandler` and parsers for `<dragonrider:dragonrider fileName=".." authManager=".."/>` and `<dragonrider:property-placeholder/>`.
- `org.dragonrider.spring.placeholder` - `DragonRiderPropertiesPlaceHolderConfigurer` + visitor resolving `@dragonriderProperty{name}` and `@dragonriderFeature{uid}`.

## How to use
1. Declare a `DragonRider` bean (plain `<bean>` or the namespace tag).
2. Component-scan `org.dragonrider.runeward` (or declare `FeatureAdvisor` + `FeatureAutoProxy` beans).
3. Annotate a service interface or its methods: `@Flip(name="feature-x", alterBean="impl.b")`. Proxying is interface-based (the annotation is looked up on interfaces).
4. Optionally scan `org.dragonrider.spring.autowire` to inject features/properties into fields.

## Testing
- JUnit 4 + `SpringJUnit4ClassRunner`; contexts in `src/test/resources`. Run with Maven from the repo root (e.g. `mvn -pl dragon-rider-rune-ward test`).
- Caveat: the fork rename left mixed spellings (`dragon-rider` vs `dragonrider`, `org.dragon-rider` vs `org.dragonrider`) in XML resources, `META-INF/spring.handlers` and test resource names; check these first if Spring contexts fail to load.

## Subfolder map
- `src/main/java/org/dragonrider/runeward` - AOP flipping.
- `src/main/java/org/dragonrider/spring/{autowire,namespace,placeholder}` - Spring helpers.
- `src/main/resources` - `springns-tags-1.4.xsd`, `META-INF/spring.handlers|schemas`.
- `src/test/java/org/dragonrider/runeward/test/*` - fixture services (greeting, goodbye, context, wholeclass, service, noannotation, noalterbean, limit, exception).
- `src/test/java/org/dragonrider/placeholder` - placeholder/autowire tests.
- `.gitignore` ignores `/target/`.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
