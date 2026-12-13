# dragon-rider-core/src/main/java/org/dragonrider/audit

Audit and feature-usage tracking: the `Event` model, asynchronous publishing, querying and statistics.

## Key files
- `Event.java` – audit record (uuid, timestamp, type, name, action, source, host, user, duration, value, custom keys); comparable by timestamp.
- `EventBuilder.java` – fluent builder (`type()`, `name()`, `action()`, `source()`, `user()`, `build()`), fills host/user automatically.
- `EventConstants.java` – constants for event types (feature, property, ...), actions (CHECK_ON, CHECK_OFF, CREATE, UPDATE, DELETE, ...) and sources.
- `EventPublisher.java` – publishes events to an `EventRepository` via a thread pool (`publish(Event)`), sync or async.
- `EventWorker.java` – `Callable` saving one event into the repository.
- `EventRejectedExecutionHandler.java`, `PublisherThreadFactory.java` – executor plumbing.
- `EventQueryDefinition.java` – query filter (from/to time window, names, actions, hosts, sources).
- `EventSeries.java` – `TreeSet<Event>` with helpers (time slots).
- `MutableHitCount.java` – mutable counter for hit statistics.

## Relations
- Used by `DragonRider` (feature checks publish usage events when audit enabled).
- Store modules implement `repository.EventRepository`; web modules read charts.

## Navigation
- [parent](../AGENTS.md)
- [chart](chart/AGENTS.md)
- [proxy](proxy/AGENTS.md)
- [repository](repository/AGENTS.md)
