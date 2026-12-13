# dragon-rider-web/src/main/java/org/dragonrider/web/utils

Static helpers for file/classpath loading and servlet session access.

## Key files
- `FileUtils` - `loadFileAsString`, `loadFileAsStringWithBuffer`, `loadFileAsByteArray`, `loadFileAsOutputStream`, `loadAndResizeImage*` (base64 / bytes), `getFileExtension`.
- `WebUtils` - `getCookie`, `getSessionId`, `getSessionAttribute`, `setSessionAttribute`.

## Relations
- Used by `controller.StaticResourceController` and `console.ImageProvider`.

## Navigation
- [parent](../AGENTS.md)
