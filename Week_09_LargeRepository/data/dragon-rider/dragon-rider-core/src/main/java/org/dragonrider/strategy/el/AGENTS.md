# dragon-rider-core/src/main/java/org/dragonrider/strategy/el

Boolean expression strategy: a feature is ON when an expression over other features' states (e.g. `(A|B) & !C`) evaluates to true.

## Key files
- `ExpressionFlipStrategy.java` – `ToggleDoctrine` with init param `expression`; evaluates other features from the store.
- `ExpressionParser.java` – parses `&`, `|`, `!` and parentheses into an `ExpressionNode` tree (`parseExpression`).
- `ExpressionNode.java` – tree node with `evalue(Map<String,Boolean>)`.
- `ExpressionOperator.java` – enum of operators (OR `|`, AND `&`, NOT `!`, ...).

## Relations
- Extends `strategy.RevolvingDoctrine`; tests in `test/strategy/el`.

## Navigation
- [parent](../AGENTS.md)
