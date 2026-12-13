# dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider/phoenixnest

Redis ("PhoenixNest") connection management and key-name constants shared by the stores and the cache manager.

## Key files
- `PhoenixNestConnection.java` - wraps a Jedis `Pool<Jedis>` (`JedisPool`). Constructors: default (localhost:6379 via `Protocol.DEFAULT_HOST/PORT`), `(Pool<Jedis>)`, `(host, port)`, `(host, port, password)`, `(host, port, password, ssl)`. Methods: `getJedis()` (borrow a connection; caller must `close()`), `destroyPool()`, getters/setters for host, port, password, pool max total, pool timeout, `get/setJedisPool`.
- `PhoenixNestContants.java` - Redis key prefixes: `DRAGONRIDER_FEATURE_MAP`, `DRAGONRIDER_FEATURE_`, `DRAGONRIDER_PROPERTY_MAP`, `DRAGONRIDER_PROPERTY_`, `DRAGONRIDER_EVENT_`, `AUDITRAIL`; `DEFAULT_TTL = 900000000`.
- `package-info.java` - package javadoc.

## Relations
- Depends on `redis.clients:jedis`. Used by `org.dragonrider.store.*PhoenixNest` and `org.dragonrider.cache.DragonRiderCacheManagerPhoenixNest`.

## Navigation
- [parent](../AGENTS.md)
