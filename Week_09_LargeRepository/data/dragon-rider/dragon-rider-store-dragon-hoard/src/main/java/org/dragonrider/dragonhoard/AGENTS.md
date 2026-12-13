# dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard

Root package of the CouchDB ("dragon-hoard") backend: connection builder, constants and Ektorp repository views.

## Key files
- `DragonHoardConnection.java` – fluent builder for the CouchDB client (`url`, `host`, `port`, `dbName`, `userName`, `password`, `enableSsl`, `maxConnections`, `connectionTimeout`, `createDatabaseIfNotExists`, `featureType/propertyType/eventType`). `initClient()` builds an Ektorp `StdHttpClient` + connector; `getDragonHoardConnector()`, `disconnect()`.
- `DragonHoardConstants.java` – defaults: db `dragonrider`, port 5984 (SSL 443), document types `dragonrider_feature`, `dragonrider_property`, `dragonrider_event`.
- `DragonHoardFeatureView.java`, `DragonHoardPropertyView.java`, `DragonHoardEventView.java` – Ektorp `RepositorySupport` subclasses with an `all` CouchDB map view filtering on `doc.type`.

## Relations
- Uses Ektorp (`org.ektorp`, classes renamed `DragonHoardConnector`, `StdDragonHoardInstance`, etc. by the fork's obfuscation) and Lombok.
- Used by `store/`; documents in `document/`.

## Navigation
- [parent](../AGENTS.md)
- [document](document/AGENTS.md)
- [store](store/AGENTS.md)
