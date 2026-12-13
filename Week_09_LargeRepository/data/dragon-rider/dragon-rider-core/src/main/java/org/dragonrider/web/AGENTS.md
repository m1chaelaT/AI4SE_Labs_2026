# dragon-rider-core/src/main/java/org/dragonrider/web

Shared configuration types and constants for the web console and REST API (kept in core to avoid web dependencies).

## Key files
- `ApiConfig.java` – REST API settings: wrapped `DragonRider` instance, host/port/webContext, authenticate/autorize flags, users and API keys (`createUser`, `createApiKey`), permissions; implements `RuneProvider`.
- `ApiConfigBuilder.java` – fluent builder for `ApiConfig`.
- `RuneProvider.java` – interface providing the `DragonRider` instance to the embedded admin console (FF4J `FF4jProvider`).
- `DragonRiderWebConstants.java` – REST resource/operation names (`features`, `properties`, `groups`, `enable`, `check`, `grantrole`, ...).

## Relations
- Used by `dragon-rider-web`, `dragon-rider-webapi` and related modules; test in `test/web/ApiConfigTest`.

## Navigation
- [parent](../AGENTS.md)
