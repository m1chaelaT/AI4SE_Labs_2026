# dragon-rider-web/src/main/java/org/dragonrider/web/taglib

JSP custom tags that show/hide page content depending on feature state.

## Key files
- `AbstractFeatureTag` - `TagSupport` base; `doStartTag` looks up `DragonRider` from page/servlet context (attribute `DRAGONRIDER`), builds a `ToggleContext` (optionally sharing the HTTP session via `shareHttpSession`) and calls `evalWithExecutionContext`; attributes `featureid`, `var`, `scope`; renders an error paragraph on failure.
- `FeatureTagEnable` - body shown if feature is enabled (`DragonRider.check`).
- `FeatureTagDisable` - body shown if feature is disabled.

## Relations
- Declared in `src/main/resources/META-INF/tags/dragon-rider.tld`. Tested by `src/test/.../taglib/FeatureTagEnableTest`.

## Navigation
- [parent](../AGENTS.md)
