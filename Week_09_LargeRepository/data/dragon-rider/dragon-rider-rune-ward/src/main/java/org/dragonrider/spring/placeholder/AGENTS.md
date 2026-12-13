# dragon-rider-rune-ward/src/main/java/org/dragonrider/spring/placeholder

Resolves DragonRider placeholders inside Spring bean definitions (XML values) at bean-factory post-processing time.

## Key files
- `DragonRiderPropertiesPlaceHolderConfigurer.java` - `BeanFactoryPostProcessor` (+ `Ordered`, `BeanNameAware`, `BeanFactoryAware`); `postProcessBeanFactory` visits every bean definition with the visitor below. Properties: `dragonrider`, `order`, `id`.
- `PropertiesPlaceHolderBeanDefinitionVisitor.java` - `BeanDefinitionVisitor`; replaces `@dragonriderProperty{name}` with `Property.asString()` and `@dragonriderFeature{uid}` with the feature enabled flag; detects circular references; throws `PropertyNotFoundException` / `FeatureNotFoundException`.
- `package-info.java` - license header only.

## Relations
- Created by `../namespace/DRAGONRIDERPlaceHolderBeanDefinitionParser` (`<dragonrider:property-placeholder/>`). Reads `DragonRider.getProperties()` / `getFeatures()` from core.

## Navigation
- [parent](../AGENTS.md)
