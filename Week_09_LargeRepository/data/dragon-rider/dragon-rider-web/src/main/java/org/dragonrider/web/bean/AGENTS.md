# dragon-rider-web/src/main/java/org/dragonrider/web/bean

Simple beans and constants shared by the web console controllers and views.

## Key files
- `WebConstants` - all console constants: HTTP statuses, view names (`home`, `404`, `static`, `api`, `featureUsage`, `timeSeries`, `audit`), content types, operation ids (`create`, `update`, `delete`, `enable`, `disable`, `toggleGroup`, `addPermission`, `import`, `export`, `createProperty`, ...), servlet init-params `runeprovider` (`SERVLETPARAM_RUNEPROVIDER`) and `customCSS`, servlet-context attribute `DRAGONRIDER` (`DRAGONRIDER_SESSIONATTRIBUTE_NAME`), `UTF8_ENCODING`.
- `HomeBean` - dashboard model built from a `DragonRider` instance: version, uptime, security/monitoring/caching info, store class names (`getRelicVault()` = feature store, `getPropertyStore()`), counts (`getNbFeature`, `getNbGroup`, `getNbProperties`, `getNbEvents`).
- `Interval` - start/end timestamps for audit/monitoring queries.

## Relations
- Uses core: `DragonRider`, `RelicVault`, `PropertyStore`, `EventRepository`, `DragonRiderCacheProxy`, `AuthorizationsManager`. Used by `controller`, `embedded`, `thymeleaf` packages and the test taglib.

## Navigation
- [parent](../AGENTS.md)
