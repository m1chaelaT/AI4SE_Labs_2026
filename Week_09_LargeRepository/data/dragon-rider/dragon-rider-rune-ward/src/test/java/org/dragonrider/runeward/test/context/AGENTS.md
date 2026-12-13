# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/context

Test fixtures for `@Flip` with a `ToggleContext` (execution context) passed either as a method parameter or via the DragonRider thread-local context.

## Key files
- `ContextService.java` - interface; `sayHelloWithThreadLocal(String)` and `sayHelloWithParameter(String, ToggleContext)` annotated `@Flip(name="context-french", alterBean="context.french", ...)` with `ContextLocation.DRAGONRIDER` / `PARAMETER`.
- `ContextServiceEnglishImpl.java` - `@Component("context.english")`, returns "Hello ...".
- `ContextServiceFrenchImpl.java` - `@Component("context.french")`, returns "Bonjour ..." (alter bean).
- `ContextStrategy.java` - test toggle strategy extending core `org.dragonrider.strategy.RevolvingDoctrine`; `evaluate(featureName, RelicVault, ToggleContext)` decides from the context content.
- `package-info.java` - license header only.

## Relations
- Exercised by `../greeting/GreetingServiceTest.java` (`testRUNEWARDWithParameter`, `testRUNEWARDWithThreadLocal`).
- Uses `org.dragonrider.runeward.Flip` / `ContextLocation` from `src/main`.

## Navigation
- [parent](../AGENTS.md)
