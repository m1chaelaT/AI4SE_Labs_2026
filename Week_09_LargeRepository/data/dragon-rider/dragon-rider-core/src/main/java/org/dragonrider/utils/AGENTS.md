# dragon-rider-core/src/main/java/org/dragonrider/utils

Static utility classes used throughout core and the other modules.

## Key files
- `Util.java` – assertions (`assertNotNull`, `assertHasLength`, `assertParamHasLength`, ...), collection helpers (`set`, `list`, `join`, `asCollection`), color gradients for charts, `instanciatePrivate`.
- `JsonUtils.java` – dependency-free JSON serialization (`valueAsJson`, `collectionAsJson`, `mapAsJson`, `permissionsAsJson`, `toggledoctrineAsJson`, `customPropertiesAsJson`, `cacheJson`).
- `MappingUtil.java` – param string <-> map (`toMap`, `fromMap`), type name mapping (`mapPropertyType`, `mapSimpleType`), `instanceToggleDoctrine(uid, className, params)`.
- `JdbcUtils.java` – low-level JDBC (`isTableExist`, `executeUpdate`, `buildStatement`, close/rollback helpers).
- `IOUtil.java` – `resolveHostName()`.
- `TimeUtils.java` – midnight timestamps; `OptionalEx.java` – `Optional` helper.
- `GeneratorUtils.java` – generate a Java interface of feature-name constants from a `DragonRider` instance (`generateInterfaceConstantsSource`, `generateInterfaceConstantFile`).

## Relations
- Used by stores, strategies, audit, web modules. Tests in `test/utils`.

## Navigation
- [parent](../AGENTS.md)
