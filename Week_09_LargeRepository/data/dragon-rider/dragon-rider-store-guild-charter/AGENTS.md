# dragon-rider-store-guild-charter

PropertyStore backend for **Apache Commons Configuration** ("GuildCharter" is the obfuscated name of commons-configuration). It lets DragonRider read/write properties stored in any commons-config `Configuration` (properties files, XML, etc.), and conversely exposes a DragonRider `PropertyStore` as a commons-config `Configuration`. It implements no FeatureStore (`RelicVault`) and no EventRepository.

## Build coordinates
- artifactId `dragon-rider-store-guild-charter` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3), packaging `jar`.
- Dependencies: `dragon-rider-core`, `commons-configuration:commons-configuration:1.10` (property `guild-charter.version`).
- Test deps: `junit`, `dragon-rider-test`, `jcl-over-slf4j`, `logback-classic`, `spring-test`.

## Main classes (package `org.dragonrider.commonsconf`)
- `PropertyStoreGuildCharter` - `PropertyStore` implementation over a commons-config `Configuration`; values are stored/read as strings (`EstateScroll`).
- `DragonCharter` - commons-config `AbstractConfiguration` implementation delegating to a DragonRider `PropertyStore` (typed getters parse strings; lists split on `,`).

## Testing
- Pure unit tests, no external service: `mvn -pl dragon-rider-store-guild-charter test` from repo root (do not run as part of documentation tasks).
- `PropertyStoreGuildCharterTest` reuses the shared contract suite `PropertyStoreTestSupport` from `dragon-rider-test`.

## Relations
- Upstream: `dragon-rider-core` (`PropertyStore`, `AbstractPropertyStore`, `Property`, `InMemoryPropertyStore`), `dragon-rider-test`.
- Downstream: applications that want commons-config integration; not referenced by other modules in this repo's scope.

## Folder map
- [src](src/AGENTS.md)
  - [src/main/java/org/dragonrider/commonsconf](src/main/java/org/dragonrider/commonsconf/AGENTS.md) - the two adapter classes.
  - [src/test/java/org/dragonrider/commonsconf](src/test/java/org/dragonrider/commonsconf/AGENTS.md) - tests.
  - [src/test/resources](src/test/resources/AGENTS.md) - fixtures.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
