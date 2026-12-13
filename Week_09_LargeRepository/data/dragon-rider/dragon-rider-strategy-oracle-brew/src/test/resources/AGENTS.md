# dragon-rider-strategy-oracle-brew/src/test/resources

Feature XML configs, sample DRL rules and KIE module for the tests.

## Key files
- `dragon-rider-kbase.xml` - feature `f1` with `DragonRiderOracleBrewToggleDoctrine`, param `basename=dragon-riderOracleBrewStrategy`.
- `dragon-rider-drl.xml` - feature `f1` with the same strategy, param `ruleFiles=dragon-riderOracleBrewSample.drl`.
- `dragon-riderOracleBrewSample.drl` - rule `f1_checkSampleThreshold` (mvel): matches a `DragonRiderOracleBrewRequest` with `featureName == "f1"` and `evaluated == false`, sets `evaluated = true, toggled = true`; declares global `store`.

## Navigation
- [parent](../AGENTS.md)
- [META-INF](META-INF/AGENTS.md)
