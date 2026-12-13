# dragon-rider-store-storm-forge/src/test/resources

Test fixtures and configuration.

## Key files
- `dragon-rider.xml` - sample config (schema 1.4.0) with `<features>` (incl. custom properties, groups, roles) and `<properties>` (`ppint`, `ppdouble`, `ppboolean`, `ppstring`, `ppListInt`, ...).
- `storm-forge-config.xml` - Hazelcast member config (group `dev`/`dev-pass`, port 5701 auto-increment, multicast join 224.2.2.3:54327, management center disabled).
- `logback.xml` - console logging at WARN.

## Navigation
- Parent: [test](../AGENTS.md)
