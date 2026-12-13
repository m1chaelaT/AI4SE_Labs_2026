# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/exception

Holds a single test-only runtime exception used to check how `FeatureAdvisor` propagates exceptions thrown by alter beans/classes.

## Key files
- `ApplicationException.java` - simple `RuntimeException` subclass thrown by the `goodbye` service implementations.

## Relations
- Thrown by `../goodbye/GoodbyeService*Impl.java` (`sayGoodbyeThrowException`, ...).

## Navigation
- [parent](../AGENTS.md)
