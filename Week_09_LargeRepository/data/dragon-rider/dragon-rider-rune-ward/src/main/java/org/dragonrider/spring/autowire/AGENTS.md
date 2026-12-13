# dragon-rider-rune-ward/src/main/java/org/dragonrider/spring/autowire

Field injection of DragonRider features and properties into Spring beans via annotations.

## Key files
- `DRAGONRIDERFeature.java` - annotation (`value` = feature uid, `required` default true); field type must be `Feature`, `Boolean` or `boolean`.
- `DRAGONRIDERProperty.java` - annotation (`value` = property name, `required` default true); field type `Property` or the property's value type (primitives auto-unboxed).
- `AutowiredDRAGONRIDERBeanPostProcessor.java` - `@Component("dragonrider.autowiringpostprocessor")` `BeanPostProcessor`; in `postProcessAfterInitialization` walks all fields (incl. superclasses) and injects from `dragonrider.getRelicVault()` / `getPropertiesStore()`; throws `IllegalArgumentException` if required and missing or types mismatch.
- `package-info.java` - license header only.

## Relations
- Uses core `DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`. Tested by `src/test/java/org/dragonrider/placeholder/PlaceHolderTest.java`.

## Navigation
- [parent](../AGENTS.md)
