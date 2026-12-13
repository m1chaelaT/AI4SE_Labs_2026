# dragon-rider-core/src/main/java/org/dragonrider/strategy

Built-in flipping strategies (`ToggleDoctrine` implementations) that decide at runtime whether an enabled feature is really ON.

## Key files
- `RevolvingDoctrine.java` – abstract base (FF4J `AbstractFlipStrategy`): `init(featureName, initParams)`, `getInitParams()`, `assertRequiredParameter`, `toJson()`.
- `PonderationStrategy.java` – random ON for a ratio of calls, param `weight` (0..1).
- `DarkLaunchStrategy.java` – Dark Launch pattern, specialisation of ponderation.
- `ClientFilterStrategy.java` – ON if context key `clientHostName` is in param `grantedClients` (comma-separated).
- `WhiteListStrategy.java` / `BlackListStrategy.java` – allow / block listed clients.
- `ServerFilterStrategy.java` – ON if current server hostname is in param `grantedServers` (context key `serverHostName`).

## Relations
- Instantiated from XML `<flipstrategy class=...>` (`conf.XmlParser`) or `utils.MappingUtil.instanceToggleDoctrine`; evaluated in `DragonRider.check(...)`.
- More strategies in `dragon-rider-strategy-*` modules; tests in `src/test/java/org/dragonrider/test/strategy`.

## Navigation
- [parent](../AGENTS.md)
- [el](el/AGENTS.md)
- [time](time/AGENTS.md)
