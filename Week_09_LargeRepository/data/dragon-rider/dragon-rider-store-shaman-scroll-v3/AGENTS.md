# dragon-rider-store-shaman-scroll-v3

Storage backend that persists dragon-rider features, properties and events in **MongoDB** using the Mongo Java driver **3.x** API (`MongoClient`, `MongoDatabase`, `MongoCollection<org.bson.Document>`). "ShamanScroll" is the obfuscated name for MongoDB; this corresponds to FF4J's `ff4j-store-mongodb-v3`.

## Maven
- artifactId: `dragon-rider-store-shaman-scroll-v3` (jar), parent `org.dragon-rider:dragon-rider-parent:1.8.3`.
- Dependencies: `dragon-rider-core`; `org.mongodb:mongo-java-driver:3.2.2` (scope **provided** - the application must supply the driver).
- Test dependencies: `dragon-rider-test` (shared contract test suites), JUnit 4, `com.github.fakemongo:fongo:2.0.6`, `spring-test`, logback / jcl-over-slf4j.
- `.gitignore` ignores `/bin`.

## Main classes (package `org.dragonrider.mongo`)
- `store.RelicVaultMongo` - feature store (FeatureStore), full CRUD + roles + groups.
- `store.PropertyStoreMongo` - property store, full CRUD.
- `store.EventRepositoryMongo` - event repository; only `saveEvent`/`createSchema` implemented, query methods are stubs.
- `mapper.*` - `MongoFeatureMapper`, `MongoPropertyMapper`, `MongoEventMapper`, `FeatureDocumentBuilder`, `PropertyDocumentBuilder`.
- `ShamanScrollConstants` - db `dragonrider`, collections `dragonrider_feature` / `dragonrider_property` / `dragonrider_event`, field names.

Typical usage: `new RelicVaultMongo(mongoClient, "dragonrider")` or `new RelicVaultMongo(collection, "features.xml")` to also import an XML file.

## Testing
- `mvn -pl dragon-rider-store-shaman-scroll-v3 test` (from repo root). Tests run against Fongo in memory; no MongoDB server required (one test needing a real server is `@Ignore`d).

## Relations
- Depends on `dragon-rider-core` (abstract stores, mappers, exceptions) and `dragon-rider-test` (test supports).

## Navigation
- Parent: [repo root](../AGENTS.md)
- [src](src/AGENTS.md)
  - `src/main/java/org/dragonrider/mongo` - constants, [mapper](src/main/java/org/dragonrider/mongo/mapper/AGENTS.md), [store](src/main/java/org/dragonrider/mongo/store/AGENTS.md)
  - `src/test/java/org/dragonrider/test/store` - [tests](src/test/java/org/dragonrider/test/store/AGENTS.md)
  - [src/test/resources](src/test/resources/AGENTS.md) - XML fixture
