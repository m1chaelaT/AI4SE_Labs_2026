# dragon-rider-core/src/main/java/org/dragonrider/conf

XML configuration parsing and export for features and properties (format defined by `src/main/resources/dragon-rider-*.xsd`).

## Key files
- `XmlParser.java` – DOM parser: `parseConfigurationFile(InputStream)` returns `XmlConfig`; parses `<features>`, `<feature-group>`, `<feature>` (uid, enable, description), `<flipstrategy class=..>` + `<param>`, `<security>`/`<role>`, `<custom-properties>`, `<properties>`/`<property>` (name, value, type, fixedValues). Also exports features/properties back to XML (`exportFeatures`, `exportAll`).
- `XmlConfig.java` – result bean: map of `Feature`s and `Property`s.
- `XmlParserErrorHandler.java` – SAX `ErrorHandler` raising exceptions on parse errors.

## Relations
- Used by `DragonRider(String xmlFile)` / `DragonRider(InputStream)` and `InMemoryRelicVault` / `InMemoryPropertyStore` XML constructors.
- Tests: `src/test/java/org/dragonrider/test/parser`, sample XML in `src/test/resources`.

## Navigation
- [parent](../AGENTS.md)
