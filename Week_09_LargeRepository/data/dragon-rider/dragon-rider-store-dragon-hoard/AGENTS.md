# dragon-rider-store-dragon-hoard

Storage backend that persists dragon-rider features, properties and audit events in **Apache CouchDB** ("dragon-hoard" is the obfuscated name for CouchDB), using the Ektorp Java client. Each object is stored as a typed CouchDB document holding the object's JSON.

## Build facts (pom.xml)
- artifactId: `dragon-rider-store-dragon-hoard` (groupId `org.dragon-rider`, parent `dragon-rider-parent` 1.8.3).
- Dependencies: `dragon-rider-core`, `dragon-rider-utils-json`, `org.ektorp:org.ektorp` 1.5.0 + `org.ektorp.spring` 1.5.0, `org.lightcouch:lightcouch` 0.2.0, Lombok 1.18.10, `commons-codec` 1.13.
- Test: `dragon-rider-test`, `spring-test`, JUnit 4, `mockito-all`, logback, `testcontainers` 1.11.2.

## Main classes
- `org.dragonrider.dragonhoard.DragonHoardConnection` – fluent connection builder (default db `dragonrider`, port 5984).
- `DragonHoardFeatureView` / `DragonHoardPropertyView` / `DragonHoardEventView` – Ektorp repositories with an `all` view filtered by document `type`.
- `document.DragonHoardFeature|Property|Event` – Lombok document classes.
- `store.RelicVaultDragonHoard` (FeatureStore), `store.PropertyStoreDragonHoard` (PropertyStore), `store.EventStoreDragonHoard` (EventRepository, only save/read by UUID really implemented).

## Usage sketch
```java
DragonHoardConnection conn = new DragonHoardConnection().host("localhost").port(5984).userName(u).password(p).dbName("dragonrider");
conn.initClient();
RelicVault fs = new RelicVaultDragonHoard(conn, new DragonHoardFeatureView(conn.getDragonHoardConnector()));
```

## Testing
- `mvn -pl dragon-rider-store-dragon-hoard test` – needs Docker: tests start `GenericContainer("dragonhoard:latest")`. `PropertyStoreDragonHoardTest` is fully `@Ignore`d; many event query tests are ignored.
- Gotchas: Ektorp class names in imports were renamed by the fork (`DragonHoardConnector`, `DragonHoardDocument`, ...) and the Docker image name was too; tests reference `test-dragonrider-features.xml` while the fixture is `dragon-rider.xml`.

## Map
- [src](src/AGENTS.md)
  - `src/main/java/org/dragonrider/dragonhoard` – connection, constants, views; `document/` – POJOs; `store/` – store implementations.
  - `src/test/java/org/dragonrider/dragonhoard/store` – tests; `src/test/resources` – XML fixture.

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
