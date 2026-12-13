# dragon-rider-web/src/test/java/org/dragonrider/web/taglib

Unit tests for the JSP feature tags.

## Key files
- `FeatureTagEnableTest` - JUnit 4 + Mockito + Spring `MockPageContext`/`MockHttpServletRequest`; puts a spied `DragonRider` under `DRAGONRIDER` attribute and checks `FeatureTagEnable` evaluates with the current `ToggleContext`, or a new one when `shareHttpSession` is set.

## Relations
- Tests `src/main/java/org/dragonrider/web/taglib`.

## Navigation
- [parent](../AGENTS.md)
