# dragon-rider-test/src/main/resources

Resources shipped with the test toolkit jar: logging config and the shared feature dataset.

## Key files
- `test-dragon-rider-features.xml` - reference dataset (dragon-rider XML schema 1.4.0): 5 features `AwesomeFeature`, `first` (role `USER`, typed custom properties such as `ppint`, `ppdouble`, `ppboolean`, `ppstring`, `ppListInt`, `myLogLevel`, `digitValue`, `regionIdentifier`), `second`, `third`, `forth` (expression flip strategies), groups, plus global properties `a`..`l` of many types (int, short, double, boolean, string, list, log level, float, byte, biginteger, bigdecimal, long, ...). Must stay consistent with `TestsDragonRiderConstants`.
- `logback.xml` - console appender; `org.springframework` ERROR, `org.dragon-rider` WARN, root WARN.
- `logback-test.xml` - console appender; `org.springframework` WARN, `org.dragon-rider` WARN, root ERROR.

## Navigation
- [parent](../AGENTS.md)
