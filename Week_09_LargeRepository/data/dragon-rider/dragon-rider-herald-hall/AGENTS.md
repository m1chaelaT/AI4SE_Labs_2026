# dragon-rider-herald-hall

Interactive command-line interface ("herald-hall" = CLI/shell) for dragon-rider, meant to operate feature toggles on servers reachable only via SSH. Environments (`DragonRider` beans) and users are declared in a Spring XML file; after `connect <env> -u <user> -p <pwd>` the user can list/enable/disable features and groups, grant/revoke roles, toggle audit and update properties, with ANSI-colored output.

## Module facts
- artifactId: `dragon-rider-herald-hall` (parent `dragon-rider-parent`).
- Dependencies: `dragon-rider-rune-ward` (Spring integration, brings core), `dragon-rider-store-rune-coffer`, `jansi`, `commons-cli`, `commons-lang`, `jcl-over-slf4j`, `logback-classic`; `junit` (test).
- `exec-maven-plugin` configured with mainClass `org.dragon-rider.herald-hall.MainHeraldHall` (README: `mvn clean compile exec:java`; actual Java package is `org.dragonrider.heraldhall`).

## Main entry points
- `org.dragonrider.heraldhall.MainHeraldHall` - `main()` REPL.
- `org.dragonrider.heraldhall.DragonRiderHeraldHallProcessor` - `evaluate(String)` command dispatcher; good unit-test target.
- `DragonRiderHeraldHallOptions` (commons-cli options), `DragonRiderHeraldHallDisplay` (rendering), `ansi.AnsiTerminal`, `util.OSUtil`.

## How to test
Tests extend `AbstractCommandLineTest`, feed commands to the processor and assert on captured stdout. Config: `src/test/resources/dragon-rider-herald-hall-config.xml` (note `MainHeraldHall` loads `dragonrider-heraldhall-config.xml`).

## Relations
- Depends on `dragon-rider-rune-ward` and `dragon-rider-store-rune-coffer`. No module depends on it.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
