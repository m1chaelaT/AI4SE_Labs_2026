# dragon-rider-rune-ward/src/main/java/org/dragonrider/spring/namespace

Custom Spring XML namespace (`springns`) to declare a DragonRider bean and the property placeholder configurer in XML.

## Key files
- `DragonRiderNameSpaceHandler.java` - `NamespaceHandlerSupport`; registers parsers for tags `dragonrider` and `property-placeholder`.
- `DragonRiderBeanDefinitionParser.java` - builds a `DragonRider` bean; attribute `fileName` -> `InMemoryRelicVault` + `InMemoryPropertyStore` loaded from that file; `authManager` -> reference to an `authorizationsManager` bean; `autocreate` is logged.
- `DRAGONRIDERPlaceHolderBeanDefinitionParser.java` - registers `DragonRiderPropertiesPlaceHolderConfigurer` as bean `dragonrider.placeholder` (ref to bean `dragonrider`, order 2).
- `DragonRiderNameSpaceConstants.java` - tag/attribute names (`id`, `autocreate`, `fileName`, `authManager`, `storeProperty`, `storeFeature`, `auditRepository`) and bean ids.
- `package-info.java` - license header only.

## Relations
- Registered through `src/main/resources/META-INF/spring.handlers` / `spring.schemas` and XSD `springns-tags-1.4.xsd`.
- Uses core `InMemoryRelicVault`, `InMemoryPropertyStore`; `../placeholder`.

## Navigation
- [parent](../AGENTS.md)
