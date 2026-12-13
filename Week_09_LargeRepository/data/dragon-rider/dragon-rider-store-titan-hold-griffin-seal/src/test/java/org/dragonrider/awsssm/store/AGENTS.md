# dragon-rider-store-titan-hold-griffin-seal/src/test/java/org/dragonrider/awsssm/store

Tests for the SSM property store. Both classes are `@Ignore`d because they need real AWS credentials and talk to SSM under path `/Dev/dragonrider`.

## Key files
- `PropertyStoreTitanHoldGRIFFINSEALTest.java` - extends `PropertyStoreTestSupport`; seeds properties `a`, `b`; tests path validation, `readOKFixed`, `updateOK`, `clear`; skips typed/fixed-value tests.
- `PropertyStoreTitanHoldGRIFFINSEALIT.java` - same suite as an integration test, plus `loadXML` (`dragonrider-properties.xml`) and `loadXMLNotExist`.

## Navigation
- Parent: [awsssm](../AGENTS.md)
