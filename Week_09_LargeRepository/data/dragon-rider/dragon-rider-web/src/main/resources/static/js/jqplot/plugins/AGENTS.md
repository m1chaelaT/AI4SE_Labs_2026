# dragon-rider-web/src/main/resources/static/js/jqplot/plugins

Vendored, minified jqPlot renderer/plugin scripts (third-party, do not edit) used by the console's monitoring charts.

## Key files
- ~30 `jqplot.*.min.js` files: renderers (`barRenderer`, `pieRenderer`, `donutRenderer`, `dateAxisRenderer`, `categoryAxisRenderer`, `meterGaugeRenderer`, ...) and helpers (`highlighter`, `cursor`, `pointLabels`, `trendline`, `json2`, ...).

## Relations
- Loaded by the Thymeleaf views (e.g. `views/view-featureUsage.html`, `view-timeSeries.html`) and served through `StaticResourceController`.

## Navigation
- [parent](../AGENTS.md)
