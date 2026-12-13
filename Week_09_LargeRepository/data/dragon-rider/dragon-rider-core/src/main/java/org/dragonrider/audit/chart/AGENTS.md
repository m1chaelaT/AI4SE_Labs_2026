# dragon-rider-core/src/main/java/org/dragonrider/audit/chart

Serializable chart beans produced by `EventRepository` implementations to render audit/usage statistics (consumed by web console and REST API modules).

## Key files
- `AbstractChart.java` – base class: title, list of `Serie`s, `toJson()`.
- `BarChart.java` – histogram (e.g. hit counts per feature/user/host/source).
- `PieChart.java` – pie chart of hit-count distribution.
- `TimeSeriesChart.java` – usage over time, slots built from a start/end time and a `TimeUnit`.
- `Serie.java` – one chart item/series (label, value, color).

## Relations
- Built by `audit.repository.EventRepository#get*BarChart/get*PieChart/getFeatureUsageHistory`.
- Used by `dragon-rider-web` / `dragon-rider-webapi` for dashboards.

## Navigation
- [parent](../AGENTS.md)
