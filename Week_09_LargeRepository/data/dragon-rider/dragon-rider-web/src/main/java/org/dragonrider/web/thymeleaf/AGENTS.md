# dragon-rider-web/src/main/java/org/dragonrider/web/thymeleaf

Thymeleaf integration: the message resolver used by the console and a feature-toggle dialect for templates.

## Key files
- `CustomMessageResolver` - `IMessageResolver` registered in `DragonRiderServlet.initializeTemplateEngine()`; loads `dragonrider-messages[_lang].properties` by locale, falls back to default.
- `DRAGONRIDERDialect` - `AbstractDialect` (constructor takes the prefix name).
- `DragonRiderEnableAttrProcessor` / `DragonRiderDisableAttrProcessor` - conditional-visibility attribute processors (show element if feature enabled/disabled). Caveat: they instantiate `new DragonRider()` instead of using the configured instance.

## Relations
- Depends on Thymeleaf 3 and core `DragonRider`.

## Navigation
- [parent](../AGENTS.md)
