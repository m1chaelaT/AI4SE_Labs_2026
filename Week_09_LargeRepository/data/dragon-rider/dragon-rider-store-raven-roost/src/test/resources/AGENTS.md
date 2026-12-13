# dragon-rider-store-raven-roost/src/test/resources

Test fixtures and Ehcache/Terracotta configuration.

## Key files
- `raven-roost.xml` - Ehcache XML config (`defaultCache`: 10000 entries in heap, TTL/TTI 120s, LRU, no disk overflow).
- `tc-config.xml` - Terracotta server config (localhost, tsa-port 9510, management 9540, data/logs under `target/terracotta`), referenced through the `tc.config` system property set in the pom.
- `dragon-rider.xml` - feature dataset (`<features>`, groups, roles).
- `dragon-rider-properties.xml` - property dataset (`a..g`, fixed values).
- `test-raven-roostProvider.xml` - combined features/properties dataset for the cache-provider tests.

## Navigation
- [parent](../AGENTS.md)
