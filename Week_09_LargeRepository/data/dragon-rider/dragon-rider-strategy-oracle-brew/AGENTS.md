# dragon-rider-strategy-oracle-brew

Feature-toggle strategy (`ToggleDoctrine`) that externalises the toggle decision to the JBoss Drools rules engine ("oracle-brew" = Drools). For each check, a `DragonRiderOracleBrewRequest` fact (feature name, store, context) is inserted into a KIE session; rules set `toggled`/`evaluated` on it.

## Module facts
- artifactId: `dragon-rider-strategy-oracle-brew` (parent `dragon-rider-parent` 1.8.3).
- Dependencies: `dragon-rider-core` (`${project.version}`), `drools-core` and `drools-compiler` (`oracle-brew.version` = 6.3.0.Final); `junit` (test). `maven-compiler-plugin` configured in the pom.

## Main entry points
- `org.dragonrider.oraclebrew.DragonRiderOracleBrewToggleDoctrine` - configure with init param `basename` (ksession name in `META-INF/kmodule.xml`) or `ruleFiles` (DRL files on classpath).
- `org.dragonrider.oraclebrew.DragonRiderOracleBrewService` - singleton KIE session holder.
- `org.dragonrider.oraclebrew.DragonRiderOracleBrewRequest` - rule fact.

## How to use / test
In feature XML: `<flipstrategy class="...DragonRiderOracleBrewToggleDoctrine"><param name="ruleFiles" value="my.drl"/></flipstrategy>` (or `basename`). Rules match `DragonRiderOracleBrewRequest` and set `toggled`. See the four tests under `src/test/java/org/dragonrider/oraclebrew` and resources in `src/test/resources`. Note: the service is a JVM-wide singleton, so one rules base is shared across features.

## Relations
- Depends only on `dragon-rider-core`. No module depends on it.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
