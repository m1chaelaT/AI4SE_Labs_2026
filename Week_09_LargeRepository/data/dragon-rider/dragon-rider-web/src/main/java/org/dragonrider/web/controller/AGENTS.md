# dragon-rider-web/src/main/java/org/dragonrider/web/controller

MVC-style controllers of the Thymeleaf admin console. Each controller handles one view (`successView`) and is registered by `DragonRiderServlet` in a map keyed by view name; `DragonRiderDispatcherServlet` routes `/<view>` paths to them.

## Key files
- `AbstractController` - base class: `get/post(req,res)` build a Thymeleaf `WebContext` and call abstract `get/post(req,res,ctx)` then render `successView`; helpers `isValidParam`, `parseQuery`/`buildQuery` (-> `EventQueryDefinition` from date-range params). Holds `DragonRider` and `TemplateEngine`.
- `HomeController` (`home`) - dashboard via `HomeBean`; POST handles multipart XML import (`ConsoleOperations.importFile`), `createSchema` and `clearCache` (via `DragonRiderCacheProxy`).
- `FeaturesController` (`features`) - list features; ops enable/disable, create/update/delete/copy/rename, permissions add/remove/clear, toggle group, remove custom property. Uses `embedded.ConsoleOperations`.
- `PropertiesController` (`properties`) - create/update/delete/rename/copy properties, add/delete fixed values.
- `SettingsController` (`settings`) - settings page; GET op `toggleAudit` enables/disables audit (`DragonRider.audit(bool)`).
- `AuditController` (`audit`), `FeatureUsageController` (`featureUsage`), `TimeSeriesController` (`timeSeries`) - audit/monitoring pages based on `EventQueryDefinition`.
- `InfosController` (`infos`), `NotFoundController` (`404`).
- `OperationsController` - JSON/AJAX endpoints under `/api/{op}/...`: `export`, `features/{id}`, `properties/{name}`, `featureUsage/{graph}` (pie/bar hit ratio, host, source, user charts), `timeSeries`, `audit/{eventUUID}`.
- `StaticResourceController` - serves classpath `static/{type}/{file}` (css/js/fonts/images) with correct content type, via `utils.FileUtils`.
- `AdminConsoleController` - small interface (`process`, `getTemplateFile`), not used by the servlet.

## Relations
- Depends on dragon-rider-core (`DragonRider`, `Feature`, `ToggleDoctrine`, `Property`, `PropertyFactory`, `Event`, `audit.chart.*`, `MappingUtil`, `Util`) and `bean.WebConstants`. Templates in `src/main/resources/views`.

## Navigation
- [parent](../AGENTS.md)
