# dragon-rider-core/src/main/java/org/dragonrider/strategy/time

Time-based flipping strategies.

## Key files
- `ReleaseDateFlipStrategy.java` – ON after `releaseDate` param (pattern `yyyy-MM-dd-HH:mm`).
- `OfficeHourStrategy.java` – ON during configured hours per weekday (`monday`..`sunday` params like `08:00-12:00,13:30-18:00`), plus `publicHolidays`, `specialOpenings`; `overridedDate` context key for tests.
- `HourInterval.java` – parsed `HH:mm-HH:mm` interval with `matches(...)`.

## Relations
- Extend `strategy.RevolvingDoctrine`; tests `test/strategy/OfficeHourStrategyTest`, `ReleaseDateFlipStrategyTest`.

## Navigation
- [parent](../AGENTS.md)
