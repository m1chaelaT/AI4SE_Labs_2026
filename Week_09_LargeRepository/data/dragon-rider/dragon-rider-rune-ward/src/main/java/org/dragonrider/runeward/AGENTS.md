# dragon-rider-rune-ward/src/main/java/org/dragonrider/runeward

Core of the module: Spring AOP feature flipping. Methods/interfaces annotated with `@Flip` are proxied and, when the feature is ON, routed to an alternative bean or class.

## Key files
- `Flip.java` - runtime annotation (METHOD/TYPE, `@Inherited`): `name` (feature uid), `alterBean`, `alterClazz`, `toggledoctrine` (overriding strategy class), `flippingInitParams`, `contextLocation`.
- `ContextLocation.java` - enum `NONE`, `PARAMETER` (first `ToggleContext` argument), `DRAGONRIDER` (`DragonRider.getCurrentContext()`).
- `FeatureAdvisor.java` - `@Component("ff.advisor")`, AOP Alliance `MethodInterceptor`. `invoke(MethodInvocation)`: finds `@Flip` (method, interface, impl class), `check()` via `DragonRider.check(featureId, ctx)` or `checkOveridingStrategy(...)`, then `invokeAlterBean` / `invokeAlterClazz`; returns `null` if feature OFF and no alternative given. Resolves bean names via `@Component`/`@Service`/`@Repository` or context scan. Honours `DragonRider.isAlterBeanThrowInvocationTargetException()`.
- `FeatureAutoProxy.java` - `@Component("ff.autoproxy")`, extends Spring `AbstractAutoProxyCreator`; proxies beans whose (non-`java.*`) interfaces carry `@Flip` on type or methods, caching scanned interfaces; handles CGLIB proxies.
- `package-info.java` - license header only.

## Relations
- Depends on dragon-rider-core: `org.dragonrider.DragonRider`, `org.dragonrider.core.ToggleContext`, `ToggleDoctrine`, `org.dragonrider.utils.Util`.
- Enable by component-scanning `org.dragonrider.runeward` or declaring both beans (see `src/test/resources/applicationContext-no-annotation.xml`). Requires a bean of type `DragonRider` in the context.

## Navigation
- [parent](../AGENTS.md)
