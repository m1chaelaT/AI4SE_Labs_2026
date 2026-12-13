# dragon-rider-store-ember-ledger

Integration of dragon-rider properties with **Netflix Archaius** dynamic configuration ("ember-ledger" is the obfuscated name for Archaius). It provides a `PropertyStore` backed by Archaius/commons-configuration, and a `PolledConfigurationSource` that feeds any dragon-rider `PropertyStore` into Archaius. Not a database backend; properties only.

## Build facts (pom.xml)
- artifactId: `dragon-rider-store-ember-ledger` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3).
- Dependencies: `dragon-rider-store-guild-charter` (commons-configuration bridge, brings core), `com.netflix.archaius:archaius-core` 0.7.3, `spring-core`, `spring-context`.
- Test: JUnit 4, `dragon-rider-test`, logback, `spring-test`.

## Main classes
- `org.dragonrider.emberledger.PropertyStoreEmberLedger` – PropertyStore over an Archaius `AbstractConfiguration` (installs it in `ConfigurationManager`).
- `org.dragonrider.emberledger.DragonRiderPolledConfigurationSource` – exposes a dragon-rider PropertyStore as an Archaius polled source.
- Implements: PropertyStore only (no FeatureStore/RelicVault, no EventRepository).

## Usage sketch
```java
PropertyStore src = new InMemoryPropertyStore("dragonrider-properties.xml");
PropertyStore archaiusStore = new PropertyStoreEmberLedger(src);
// or feed Archaius:
DynamicConfiguration dc = new DynamicConfiguration(new DragonRiderPolledConfigurationSource(src), new FixedDelayPollingScheduler(0, 1000, false));
```

## Testing
- `mvn -pl dragon-rider-store-ember-ledger test` – in-memory only, no external service. Update tests are `@Ignore`d.
- Gotcha: Archaius `ConfigurationManager` is a JVM-wide singleton; tests installing configs can interfere with each other.

## Map
- [src](src/AGENTS.md)
  - `src/main/java/org/dragonrider/emberledger` – the two classes.
  - `src/test/java/org/dragonrider/emberledger` – tests; `src/test/resources` – XML/properties fixtures.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
