# dragon-rider-web/src/main/resources/static/js

JavaScript for the Thymeleaf admin console, served under `<servlet>/static/js/...` by `StaticResourceController`.

## Key files
- `dragon-rider.js` - console logic: alert/message rendering, AJAX toggle of features (enable/disable), modal population for features/properties. Note: the rename to dragon-rider left invalid identifiers such as `function dragon-rider_disable(...)` (hyphen in a JS function name) - fix if JS errors appear.
- `dragon-rider-client.js` - small JS client for the REST API (`DragonRiderClient(apiUrl, apiKey)`, `DragonRiderClientFille(apiUrl, apiKey, oAuth2)`).
- `base.js` - navbar/subnavbar UI behaviour.
- Vendor: `bootstrap.js`, `bootstrap-datetimepicker.min.js`, `jquery.dataTables.min.js`.

## Relations
- Referenced from `views/view-header.html` and other views.

## Navigation
- [parent](../AGENTS.md)
- [jqplot](jqplot/AGENTS.md)
- [jquery](jquery/AGENTS.md)
