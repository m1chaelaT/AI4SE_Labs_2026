# dragon-rider-core/src/main/java/org/dragonrider/audit/proxy

Decorators that wrap the feature and property stores and publish an audit `Event` for every write operation.

## Key files
- `RelicVaultAuditProxy.java` – implements `RelicVault` (feature store); delegates to `getTarget()` and publishes create/update/delete/enable/disable/group/role events through `EventPublisher`.
- `PropertyStoreAuditProxy.java` – same pattern for `PropertyStore` (create/update/delete property events).

## Relations
- Installed by `DragonRider.audit()` / `setEnableAudit(true)`; `DragonRider.getConcreteRelicVault()` unwraps them.
- Uses `audit.EventPublisher`, `audit.EventBuilder`, `audit.EventConstants`.

## Navigation
- [parent](../AGENTS.md)
