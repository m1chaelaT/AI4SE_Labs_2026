# dragon-rider-herald-hall/src/test/resources

Spring config, feature dataset and a Windows launcher script for the CLI.

## Key files
- `dragon-rider-herald-hall-config.xml` - Spring beans: a users map (`admin`/`admin`, `clu`/`clu`), environment `dev` (`DragonRider` with `enableAudit=true`) and `int` (`DragonRider` using `INT.STORE`, an `InMemoryRelicVault`).
- `dragon-rider-herald-hall-features.xml` - feature dataset loaded by the environments.
- `main.cmd` - Windows batch launcher: requires `JAVA_HOME` and `DRAGONRIDER_HOME`, builds a classpath from `%DRAGONRIDER_HOME%\lib\*.jar` (core, rune-ward, store-rune-coffer, jansi, spring) and runs `MainHeraldHall`.

## Navigation
- [parent](../AGENTS.md)
