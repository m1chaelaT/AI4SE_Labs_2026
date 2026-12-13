# dragon-rider-rune-ward/src/test/resources

Spring XML contexts and a DragonRider feature/property file used by the module tests.

## Key files
- `applicationContext-dragon-rider-rune-ward-test.xml` - component-scan of the runeward package and a `DragonRider` bean with `autocreate=true` (main AOP test context).
- `applicationContext-no-annotation.xml` - `DragonRider` bean, XML-declared greeting beans, explicit `ff.advisor` (`FeatureAdvisor`) and `ff.autoproxy` (`FeatureAutoProxy`).
- `applicationContext-dragon-rider-placeholder.xml` - uses the `dragon-rider:` namespace (`<dragon-rider:dragon-rider fileName="dragon-rider-test.xml">`, `<dragon-rider:property-placeholder/>`) and bean `pp` (`SampleBean`) with `@dragon-riderProperty{pInt}` / `@dragon-riderFeature{AwesomeFeature}`.
- `springctx-dragonridertags-1.xml` / `-2.xml` / `-3.xml` - namespace tag variants: with `fileName`, empty, and with `authManager="refManager"`.
- `dragon-rider-test.xml` - in-memory store: feature `AwesomeFeature` (enabled) and properties `a`, `today`, `pExo`, `c`, `d`, `e`, `pInt`, `logLevel`.

## Relations
- Caution: these XMLs (and file names) use `dragon-rider` / `org.dragon-rider...` spellings, while the Java tests reference `applicationContext-dragonrider-*.xml` and packages `org.dragonrider...`; this mismatch comes from the fork rename and may break test loading.

## Navigation
- [parent](../AGENTS.md)
