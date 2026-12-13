# dragon-rider-herald-hall/src/main/java/org/dragonrider/heraldhall/ansi

ANSI terminal helpers (colors, text attributes, colored printing) used to render the CLI output.

## Key files
- `AnsiTerminal.java` - static helpers: `setup(fg, bg, attr)`, `foreGroundColor()`, `textAttribute()`, `print(text[, os | color])`, `white/yellow/red/cyan/green(text)`, `logInfo/logWarn/logError(text)`. Uses jansi and `OSUtil` to adapt to Windows.
- `AnsiForegroundColor.java` / `AnsiBackGroundColor.java` - color enums with `getCode()`.
- `AnsiTextAttribute.java` - enum `CLEAR, BOLD, LIGHT, DARK, UNDERLINE, REVERSE, HIDDEN` with `getCode()`.
- `AnsiConstants.java` - ANSI escape character constants.
- `package-info.java` - package doc.

## Relations
- Used by `DragonRiderHeraldHallDisplay` and `DragonRiderHeraldHallProcessor`; depends on `util.OSSupported`.

## Navigation
- [parent](../AGENTS.md)
