# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/cglib

Verifies that `@Flip` AOP still works when beans are CGLIB class proxies (AspectJ auto-proxy with `proxyTargetClass=true`).

## Key files
- `Aspect.java` - `@Component` AspectJ aspect with a pass-through `@Around("execution(* org.dragonrider..*.*(..))")` advice, forcing CGLIB proxying.
- `AspectConfiguration.java` - `@Configuration @Profile("cglib") @EnableAspectJAutoProxy(proxyTargetClass = true)`.
- `FeatureAdvisorCGLIBTest.java` - `@ActiveProfiles("cglib")` copy of `FeatureAdvisorTest` (greeting/goodbye/wholeclass beans).

## Relations
- Covers the `ClassUtils.isCglibProxyClass` branch of `FeatureAutoProxy`. Needs `spring-aspects` (test scope).

## Navigation
- [parent](../AGENTS.md)
