# dragon-rider-store-shaman-scroll-v3/src/test/java/org/dragonrider/test/store

Unit tests for the MongoDB stores, run against the in-memory Fongo fake Mongo (`FongoRule`), no real server needed.

## Key files
- `RelicVaultMongoCollectionCore1Test.java` - extends `RelicVaultTestSupport` (shared feature-store contract tests from `dragon-rider-test`); `initStore()` builds `RelicVaultMongo` on a Fongo collection and imports `dragonrider.xml`. `emptyListAttributes()` targets a real Mongo on localhost:22012 and is `@Ignore`d.
- `PropertyStoreMongoCollectionCore1Test.java` - extends `PropertyStoreTestSupport`; builds `PropertyStoreMongo` on Fongo with `test-dragonrider-features.xml`; `testInit()` checks `PropertyDocumentBuilder`.
- `DBObjectBuilderTest.java` - checks `FeatureDocumentBuilder` filters and an `Event` round-trip through `MongoEventMapper`.

Note: tests reference `dragonrider.xml` / `test-dragonrider-features.xml`, while this module's test resource is named `dragon-rider.xml` (the other files may come from the `dragon-rider-test` jar).

## Navigation
- Parent: [test](../AGENTS.md)
