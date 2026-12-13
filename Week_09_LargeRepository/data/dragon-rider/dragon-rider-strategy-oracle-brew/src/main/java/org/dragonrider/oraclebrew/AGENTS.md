# dragon-rider-strategy-oracle-brew/src/main/java/org/dragonrider/oraclebrew

A `ToggleDoctrine` (flipping strategy) that delegates the toggle decision to a Drools ("oracle-brew") rules engine.

## Key files
- `DragonRiderOracleBrewToggleDoctrine.java` - extends `RevolvingDoctrine`. Init params `basename` (KIE session name from `kmodule.xml`) or `ruleFiles` (comma-separated DRL classpath files); constructors `()`, `(String baseName)`, `(Set<String> files)`; `init(featureName, initParams)`, `getInitParams()`, `evaluate(uid, store, ctx)` builds a request and calls the service.
- `DragonRiderOracleBrewService.java` - synchronized singleton holding `KieServices`/`KieContainer`/`KieSession`: `initFromBaseName(name)`, `initFromRulesFiles(Set)`, `isInitialized()`, `getInstance()`, `evaluate(request)` (inserts the fact, fires rules, returns `isToggled()`).
- `DragonRiderOracleBrewRequest.java` - fact object for rules: `featureName`, `relicVault`, `executionContext` (`ToggleContext`), mutable `toggled` and `evaluated` flags.
- `package-info.java` - package doc.

## Relations
- Depends on `dragon-rider-core` (`RevolvingDoctrine`, `RelicVault`, `ToggleContext`) and `drools-core` / `drools-compiler`.

## Navigation
- [parent](../AGENTS.md)
