# dragon-rider-test/src/main/java/org/dragonrider/test/audit

Reusable abstract JUnit contract test for `EventRepository` implementations (audit / feature-usage events).

## Key files
- `EventRepositoryTestSupport.java` - abstract base class. Subclasses implement `initRepository()` returning the `EventRepository` under test. `setUp()` builds a `DragonRider` with an in-memory store and an `EventPublisher`. Helpers: `generateFeatureUsageEvent(uid[, timestamp])`, `generateRandomFeatureUsageEvent(...)`, `populateRepository(from, to, totalEvent)`. Inherited tests cover save (`testSaveEventUnit`, `testSaveEventNull`), audit trail, bar charts, hit counts (feature/source/user/host), search and usage history.

## Relations
- Extended by every event-repository test in store modules (e.g. `dragon-rider-store-*`) and by `InMemoryEventStoreTest` in this module's `src/test`.
- Depends on `dragon-rider-core` (`EventRepository`, `Event`, `EventPublisher`, `DragonRider`).

## Navigation
- [parent](../AGENTS.md)
