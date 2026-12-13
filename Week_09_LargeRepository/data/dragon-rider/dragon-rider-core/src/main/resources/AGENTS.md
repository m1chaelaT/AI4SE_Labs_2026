# dragon-rider-core/src/main/resources

Resources packaged in the core jar: XML schemas for configuration files and SQL DDL for the JDBC stores.

## Key files
- `dragon-rider-1.2.0.xsd` ... `dragon-rider-1.6.xsd` – XSD versions of the XML config (`<dragon-rider>`, `<features>`, `<feature-group>`, `<feature uid enable description>`, `<flipstrategy class>`/`<param>`, `<security>`/`<role>`, `<custom-properties>`, `<properties>`/`<property name value type>`, `<fixedValues>`).
- `schema-ddl.sql` – tables `DRAGONRIDER_FEATURES`, `DRAGONRIDER_ROLES`, `DRAGONRIDER_CUSTOM_PROPERTIES`, `DRAGONRIDER_PROPERTIES`, `DRAGONRIDER_AUDIT`.
- `schema-ddl-db2.sql` – DB2 variant (schema `CONFIGURATION`); `schema-drop.sql` – drop statements.

## Relations
- XSD consumed by `conf.XmlParser`; DDL matches `store.JdbcQueryBuilder` / `JdbcStoreConstants`.

## Navigation
- [parent](../AGENTS.md)
