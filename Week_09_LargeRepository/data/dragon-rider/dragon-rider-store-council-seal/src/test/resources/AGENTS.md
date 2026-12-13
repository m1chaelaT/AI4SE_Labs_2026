# dragon-rider-store-council-seal/src/test/resources

Test fixtures for the Consul store tests.

## Key files
- `dragon-rider.xml` – dragon-rider XML config (schema `dragon-rider-1.4.0.xsd`) with 5 features (`AwesomeFeature`, `first` with custom properties and role `USER`, groups `GRP0`/`GRP1` with `second`, `third`, `forth` using `ExpressionFlipStrategy`) and properties `a`..`g` (string with fixed values, int, double, boolean, list, log level). This is the standard dataset expected by `RelicVaultTestSupport` / `PropertyStoreTestSupport`.

## Relations
- Tests load it as `"dragonrider.xml"` – the name differs from the actual file name; check this if tests fail to find the file.

## Navigation
- [parent](../AGENTS.md)
