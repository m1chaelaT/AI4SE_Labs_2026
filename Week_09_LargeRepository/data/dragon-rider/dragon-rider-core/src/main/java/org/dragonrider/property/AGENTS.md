# dragon-rider-core/src/main/java/org/dragonrider/property

Typed configuration properties ("property store" side of the library): the abstract `Property<T>` and its concrete typed implementations.

## Key files
- `Property.java` – abstract `Property<T>`: `name`, `value`, `description`, `type`, `fixedValues`, `readOnly`; `fromString(String)` (to implement), `asString/asInt/asDouble/asBoolean`, `setValueFromString`, `add2FixedValue`, `toJson()`.
- `EstateScroll.java` – String property (FF4J `PropertyString`, the default type).
- `PropertyInt`, `PropertyLong`, `PropertyShort`, `PropertyByte`, `PropertyDouble`, `PropertyFloat`, `PropertyBigInteger`, `PropertyBigDecimal`, `PropertyBoolean` – numeric/boolean types.
- `PropertyDate`, `PropertyCalendar`, `PropertyInstant`, `PropertyLocalDateTime` – date/time types (fixed string formats).
- `PropertyClass` – Java `Class<?>` value; `PropertyLogLevel` – enum `LogLevel` (TRACE..FATAL) with `trace()`/`debug()`... helpers.
- `BasePropertyBean.java` – shared bean fields for JSON beans.

## Relations
- Stored through `store/PropertyStore`; features embed custom properties (`core.Feature#getCustomProperties`).

## Navigation
- [parent](../AGENTS.md)
- [multi](multi/AGENTS.md)
- [store](store/AGENTS.md)
- [util](util/AGENTS.md)
