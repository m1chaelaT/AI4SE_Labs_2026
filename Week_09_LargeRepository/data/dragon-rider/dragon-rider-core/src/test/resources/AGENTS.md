# dragon-rider-core/src/test/resources

Test fixtures: XML feature/property configurations, SQL scripts for embedded HSQLDB, Spring and logging configs.

## Key files
- `dragon-rider.xml` – main sample configuration (features, groups, strategies, properties) used by most tests.
- `dragon-rider-parser-all.xml`, `-features.xml`, `-properties.xml` – parser fixtures.
- `test-featureXmlParserTest-*.xml`, `test-feature-ko1..7.xml`, `test-property1..5.xml` – valid/invalid parsing cases.
- `test-*Strategy*.xml`, `test-strategy-officehour.xml`, `test-clientFilterStrategy.xml`, `test-serverFilterStrategy.xml` – strategy fixtures.
- `ff-store.sql`, `ff-invalidstore.sql`, `schemanamed-ff-store.sql`, `named-schema-ddl.sql`, `ddl-prefix-schema.sql`, `ddl-prefix-data.sql` – DDL/data for JDBC store tests (default, schema-qualified, prefixed tables).
- `applicationContext.xml` – Spring context (DataSource) for JDBC tests; `logback.xml` – test logging.

## Navigation
- [parent](../AGENTS.md)
