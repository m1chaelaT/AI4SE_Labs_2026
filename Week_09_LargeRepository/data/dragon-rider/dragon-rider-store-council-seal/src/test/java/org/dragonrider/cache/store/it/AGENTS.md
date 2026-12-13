# dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store/it

Integration tests that need a real Consul agent running on the default local address. Both classes are `@Ignore`d.

## Key files
- `RelicVaultCouncilSealTestIT.java` – runs core's `RelicVaultTestSupport` contract suite against `RelicVaultCouncilSeal(new CouncilSealConnection())`.
- `PropertyStoreCouncilSealTestIT.java` – runs `PropertyStoreTestSupport` against `PropertyStoreCouncilSeal`.

## Relations
- Base suites come from `dragon-rider-test`. Data is imported from `"dragonrider.xml"` (note: the file in `src/test/resources` is named `dragon-rider.xml`).

## Navigation
- [parent](../AGENTS.md)
