# dragon-rider-webapi-gryphon-codex/src/test/resources

Test configuration files.

## Key files
- `dragon-rider.xml` - XML feature fixture (features `sayHello`, `sayGoodBye`, groups `Groupe1` and `strategies` with security roles and flipping strategies such as ExpressionFlipStrategy / ReleaseDate strategy).
- `spring-context.xml` - Spring beans wiring a `DragonRider` with a `RelicVaultHttp` store (remote client example).
- `test-WebApi-context.xml` - Spring beans for a `DragonRider` with `InMemoryRelicVault` and a `RelicVaultResource` bean.
- Note: bean class names in the Spring XML use the `org.dragon-rider.*` prefix (not the Java package `org.dragonrider`), so they look stale relative to the code.

## Navigation
- Parent: [test](../AGENTS.md)
