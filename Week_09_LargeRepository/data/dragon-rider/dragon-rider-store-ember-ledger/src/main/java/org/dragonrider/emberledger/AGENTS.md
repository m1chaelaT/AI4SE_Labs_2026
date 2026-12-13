# dragon-rider-store-ember-ledger/src/main/java/org/dragonrider/emberledger

Bridge between dragon-rider properties and **Netflix Archaius** ("ember-ledger") dynamic configuration, in both directions.

## Key files
- `PropertyStoreEmberLedger.java` – `PropertyStore` reading from Archaius. Extends `PropertyStoreGuildCharter` (commons-configuration backed store). `PropertyStoreEmberLedger(AbstractConfiguration dc)` installs `dc` into Archaius `ConfigurationManager` if none installed; `PropertyStoreEmberLedger(PropertyStore source)` wraps a store via `DragonCharter` (commons-config adapter).
- `DragonRiderPolledConfigurationSource.java` – Archaius `PolledConfigurationSource` that exposes a dragon-rider `PropertyStore` to Archaius: `poll()` returns a full `PollResult` of all properties as strings (throws `IllegalStateException` if no store is set). Getter/setter `get/setDragonRiderStore`.

## Relations
- Depends on `dragon-rider-store-guild-charter` (`org.dragonrider.commonsconf.PropertyStoreGuildCharter`, `DragonCharter`) and `com.netflix.archaius:archaius-core`.
- Implements only PropertyStore (no feature store, no event repository).

## Navigation
- [parent](../AGENTS.md)
