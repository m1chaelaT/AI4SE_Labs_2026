# dragon-rider-citadel-watch/src/test/resources

Spring context and feature dataset for the MBean tests.

## Key files
- `applicationContext-dragon-rider-citadel-watch-test.xml` - Spring JMX setup: `MBeanExporter` (`exporter`, autodetect, not lazy), `AnnotationJmxAttributeSource`, `MetadataMBeanInfoAssembler`, `MetadataNamingStrategy`, and a `DragonRider` bean (`autocreate=false`) loaded from the test XML.
- `test-dragon-rider-citadel-watch.xml` - features `citadel-watchEnabledFeature` (enabled), `citadel-watchDisabledFeature` (disabled), `citadel-watchFeatureWithAuth` (with security roles).

## Navigation
- [parent](../AGENTS.md)
