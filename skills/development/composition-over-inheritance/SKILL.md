---
name: composition-over-inheritance
description: Refactor or design code to favour composition over inheritance. Use when the user wants to eliminate deep class hierarchies, reduce tight coupling, or improve flexibility by composing behaviours from small, focused units.
---

Refactor the code to favour composition over inheritance:

- Replace class hierarchies with small, focused components/functions that can be composed together.
- Prefer interfaces/protocols or duck typing over abstract base classes where possible.
- Inject dependencies rather than inheriting them; behaviour should come from what an object *has*, not what it *is*.
- Eliminate fragile base-class problems: no overriding methods to change inherited behaviour — compose a new variant instead.
- Keep each composable unit single-purpose and independently testable.

If the codebase is provided, explore it first, identify inheritance chains that can be flattened, and apply the refactor. Explain each change briefly.
