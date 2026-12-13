# dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard/document

CouchDB document POJOs (Lombok `@Data`) that wrap a dragon-rider object serialized as a JSON string.

## Key files
- `DragonHoardFeature.java` – fields `type` (`@TypeDiscriminator`, default `dragonrider_feature`) and `feature` (feature JSON).
- `DragonHoardProperty.java` – fields `type` and `property` (property JSON).
- `DragonHoardEvent.java` – fields `type` and `event` (event JSON).
- All extend Ektorp's document base (`org.ektorp.support.DragonHoardDocument`, i.e. renamed `CouchDbDocument`, providing `_id`/`_rev`).

## Relations
- Created/read by the stores in `../store`; queried through the views in the parent package.

## Navigation
- [parent](../AGENTS.md)
