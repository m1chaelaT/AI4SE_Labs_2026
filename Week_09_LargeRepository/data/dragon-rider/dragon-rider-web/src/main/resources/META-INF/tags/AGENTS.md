# dragon-rider-web/src/main/resources/META-INF/tags

JSP tag library descriptor for the feature-toggle JSP tags.

## Key files
- `dragon-rider.tld` - short-name `dragon-rider`, uri `http://www.dragon-rider.org/taglibs/dragon-rider`. Tags `enable` and `disable`, attributes `featureid` (required), `shareHttpSession`, `var`, `scope`.
  - Caveat: `<tag-class>` values read `org.dragon-rider.web.taglib.FeatureTagEnable/Disable` (hyphen from the rename); the real classes are `org.dragonrider.web.taglib.*`. Fix here if JSP tags fail to load.

## Relations
- Implemented by `src/main/java/org/dragonrider/web/taglib`.

## Navigation
- [parent](../AGENTS.md)
