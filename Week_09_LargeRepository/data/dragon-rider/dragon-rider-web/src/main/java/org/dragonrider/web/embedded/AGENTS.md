# dragon-rider-web/src/main/java/org/dragonrider/web/embedded

Legacy single-servlet "embedded" admin console that renders HTML by string templating (no Thymeleaf).

## Key files
- `HeraldServlet` - `HttpServlet`; `init` loads the `RuneProvider` (init-param) to obtain `DragonRider`; `doGet` dispatches by `op` / `view` request params (enable, disable, toggle group, add/delete fixed value, monitoring page, resources); `doPost` handles create/update feature & property and multipart XML import (commons-fileupload).
- `ConsoleOperations` - static business operations used by both consoles: `createFeature`, `updateFeatureDescription`, `createProperty`, `updateProperty`, `importFile` (XML via `XmlParser`), `exportFile` (XML via `XmlConfig`).
- `ConsoleRenderer` - builds HTML: `renderPage`, `renderPageMonitoring`, feature/property/audit rows, message boxes, `renderResources` (inline CSS/JS).
- `ConsoleConstants` - param names (`op`, `view`, `ope`, ...), op ids, template file names, placeholder keys (`FEATURE_ROWS`, `PROPERTIES_ROWS`, `AUDIT_ROWS`, ...).

## Relations
- Uses core (`DragonRider`, `Feature`, `ToggleDoctrine`, `RelicVault`, `PropertyStore`, `Property*` types, `EventRepository`, `org.dragonrider.web.RuneProvider` from dragon-rider-core). `ConsoleOperations` is also used by `controller.FeaturesController`/`PropertiesController`. Resources: `dragon-rider-template.html`, `dragon-rider-monitoring.html`, `dragon-rider-embedded.css/js`.

## Navigation
- [parent](../AGENTS.md)
