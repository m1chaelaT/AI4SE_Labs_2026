# dragon-rider-herald-hall/src/test/java/org/dragonrider/heraldhall

JUnit tests of the CLI processor and ANSI helpers.

## Key files
- `AbstractCommandLineTest.java` - base class: creates a `DragonRiderHeraldHallProcessor`, redirects stdout/stderr to buffers, `assertOutputContains(...)`.
- `TestNotConnected.java` - commands before connecting (help, list/ls, invalid word, connect with invalid env/credentials, connect).
- `TestConnected.java` - commands after `connect` (uses an anonymous `AuthorizationsManager`).
- `AnsiTerminalTest.java` - ANSI enums/printing, `OSUtil`, simulated `main`.
- `ParserTest.java` - commons-cli parsing of options.

## Navigation
- [parent](../AGENTS.md)
