# dragon-rider-herald-hall/src/main/java/org/dragonrider/heraldhall

Interactive command-line shell ("herald-hall" = CLI) to operate one or more `DragonRider` environments defined in a Spring XML file.

## Key files
- `MainHeraldHall.java` - `main()`: shows banner, creates `DragonRiderHeraldHallProcessor("dragonrider-heraldhall-config.xml")` and runs a read-eval loop on stdin (note: the test resource is named `dragon-rider-herald-hall-config.xml`).
- `DragonRiderHeraldHallProcessor.java` - parses the Spring context (`parseSpringContext`) to collect `DragonRider` beans (environments) and a user/password map; `evaluate(commandLine)` dispatches commands. Not connected: `help`/`?`, `list`/`ls`, `connect <env> -u <user> -p <pwd>`, `exit`/`quit`. Connected: `features`, `properties`, `conf`, `enable`/`disable -f`, `enableGroup`/`disableGroup -g`, `addToGroup`/`removeFromGroup -f -g`, `grant`/`revoke -f -r`, `enableAudit`/`disableAudit`, `update -p -v`, `exit`, `quit`. Getters `getCurrentEnv()`, `getCurrentDRAGONRIDER()`.
- `DragonRiderHeraldHallOptions.java` - commons-cli `Options` factories: `connectOptions`, `enableFeatureOptions`, `enableGroupOptions`, `grantOptions`, `addGroupOptions`, `propertyOptions`.
- `DragonRiderHeraldHallDisplay.java` - rendering: `displayBanner`, `displayPrompt`, `displayHelpNotConnected/Connected`, `displayEnvironments`, `displayConf`, `displayFeatures`, `displayProperties`.
- `package-info.java` - "Main package for HERALDHALL".

## Relations
- Depends on `dragon-rider-core` (via rune-ward), Spring context, commons-cli, jansi.

## Navigation
- [parent](../AGENTS.md)
- [ansi](ansi/AGENTS.md)
- [util](util/AGENTS.md)
