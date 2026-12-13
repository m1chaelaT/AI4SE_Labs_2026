# dragon-rider-web/src/main/java/org/dragonrider/web/console

Helpers for Thymeleaf console rendering (older/duplicate location; the servlet actually uses `thymeleaf.CustomMessageResolver`).

## Key files
- `CustomMessageResolver` - Thymeleaf `IMessageResolver` loading `dragonrider-messages[_lang].properties` per locale with fallback to default bundle; `resolveMessage(...)`.
- `ImageProvider` - singleton (`getInstance()`) that loads images (png/jpg/jpeg) and puts them as base64 into a `WebContext` (`addImageToContext`).

## Relations
- Uses `utils/FileUtils`; depends on Thymeleaf.

## Navigation
- [parent](../AGENTS.md)
