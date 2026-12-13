# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test

Container of test fixture packages (service interfaces with `@Flip` plus alternative implementations) and the scenario tests that exercise `FeatureAdvisor`/`FeatureAutoProxy`. Contains no files directly.

## Subfolders
- `context` - ToggleContext via parameter/thread-local.
- `exception` - `ApplicationException` for exception propagation.
- `goodbye` - alterBean vs alterClazz, exception cases.
- `greeting` - basic method flipping + `GreetingServiceTest`.
- `limit` - invalid invocation edge case.
- `noalterbean` - `@Flip` without alternative (returns null when OFF).
- `noannotation` - XML-declared beans without stereotypes.
- `service` - `@Service`/`@Repository` whole-interface flipping.
- `wholeclass` - `@Component` whole-interface flipping.

Most Spring tests load `src/test/resources/applicationContext-dragonrider-runeward-test.xml` (component scan + `DragonRider` bean with `autocreate=true`).

## Navigation
- [parent](../AGENTS.md)
- [context](context/AGENTS.md), [exception](exception/AGENTS.md), [goodbye](goodbye/AGENTS.md), [greeting](greeting/AGENTS.md), [limit](limit/AGENTS.md), [noalterbean](noalterbean/AGENTS.md), [noannotation](noannotation/AGENTS.md), [service](service/AGENTS.md), [wholeclass](wholeclass/AGENTS.md)
