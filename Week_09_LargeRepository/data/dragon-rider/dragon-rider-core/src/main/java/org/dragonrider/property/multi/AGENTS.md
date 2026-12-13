# dragon-rider-core/src/main/java/org/dragonrider/property/multi

Abstract base classes for multi-valued properties (properties whose value is a collection or map).

## Key files
- `AbstractPropertyMultiValued.java` – `Property<C extends Collection<T>>` that also implements `Collection<T>`; parses comma-separated string values.
- `AbstractPropertyList.java` – list-valued property (`List<T>`).
- `AbstractPropertySet.java` – set-valued property (`Set<T>`).
- `AbstractPropertyMap.java` – map-valued property (`Map<String, T>`).

## Relations
- Extends `property.Property`; concrete subclasses live in other modules / tests (`test/property/MultiValuedPropertyTest`).

## Navigation
- [parent](../AGENTS.md)
