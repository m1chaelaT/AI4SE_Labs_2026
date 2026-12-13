# dragon-rider-rune-ward/src/main/resources/META-INF

Spring namespace registration files picked up from the classpath.

## Key files
- `spring.handlers` - maps `http://www.dragon-rider.org/schema/springns` to `org.dragon-rider.spring.namespace.DragonRiderNameSpaceHandler`.
- `spring.schemas` - maps `.../springns/springns-tags-1.4.xsd` to the XSD in `../`.

## Relations
- Caution: the handler class here is spelled `org.dragon-rider...` (not a valid Java package) whereas the real class is `org.dragonrider.spring.namespace.DragonRiderNameSpaceHandler` - a fork-rename artifact.

## Navigation
- [parent](../AGENTS.md)
