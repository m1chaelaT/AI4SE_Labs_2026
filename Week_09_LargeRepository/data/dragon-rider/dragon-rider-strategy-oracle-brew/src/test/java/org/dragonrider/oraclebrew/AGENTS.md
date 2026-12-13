# dragon-rider-strategy-oracle-brew/src/test/java/org/dragonrider/oraclebrew

Tests showing the four ways to configure the Drools strategy; each checks that feature `f1` is toggled on by the sample rule.

## Key files
- `DragonRiderOracleBrewKBaseProgrammatic.java` - strategy built in code with a KIE base/session name.
- `DragonRiderOracleBrewKBaseXml.java` - loaded from `dragon-rider-kbase.xml` (`basename` param).
- `DragonRiderOracleBrewDRLFilesProgrammatic.java` - strategy built in code with DRL files.
- `DragonRiderOracleBrewDRLFilesXml.java` - loaded from `dragon-rider-drl.xml` (`ruleFiles` param).

## Navigation
- [parent](../AGENTS.md)
