---
name: client-architecture
description: Apply View, Domain, and Data boundaries when implementing, refactoring, or reviewing web and native client code. Use when deciding where state, business rules, and data access belong or when untangling stores, hooks, and view models.
---

# Client Architecture

Read the **Principles** first, then follow the **Process** steps in order.

## Principles

### Layer Responsibilities

1. **View Layer** — Derive UI state, render it, and handle user input. Keep business rules and external data formats out of the View.
2. **Domain Layer** — Define business models, rules, calculations, and valid state transitions. Keep them independent of UI frameworks and external systems.
3. **Data Layer** — Communicate with external systems, retrieve and persist data, and translate between external representations such as DTOs and domain models.

### Architectural Principles

4. **Separation of Concerns** — Keep each layer’s responsibilities distinct. A store, hook, or view model may coordinate work across layers without implementing all of it.
5. **Dependency Rule** — Direct code dependencies toward the Domain (`View → Domain ← Data`). Keep concrete data access implementations out of the View.
6. **High Cohesion, Low Coupling** — Group code that changes for the same reason. Allow unrelated concerns to change independently.
7. **Single Source of Truth** — Give each piece of state and each business rule one authoritative owner. Derive values from that source whenever possible.
8. **Predictable Organization** — Make code easy to locate by responsibility. Use one consistent location for each concern and avoid parallel directory structures.
9. **Simplicity** — Choose the simplest structure that preserves these boundaries. Introduce abstractions only when they serve a concrete purpose.

## Process

1. **Understand** — Trace the relevant data flow and dependencies. Identify existing conventions and how the framework connects data loading to rendering.
2. **Identify** — List the data, state, and operations involved. Distinguish presentation decisions, business rules, and interactions with external systems.
3. **Assign** — Identify the layer and owner of each responsibility. Decide which dependencies each owner needs.
4. **Organize** — Default to a layer-first structure. Organize each layer independently. Reuse existing locations and follow the project’s naming conventions. If no naming convention exists, use `view/`, `domain/`, and `data/` as the default folder names. Respect framework conventions for routes and entry points.
5. **Implement** — Keep logic with its owner. Connect the layers at the application or framework entry points that coordinate the work.
6. **Verify** — Check the changed code for mixed responsibilities, duplicate ownership, unnecessary dependencies, and inconsistent placement. Where applicable, test domain rules without the UI, verify data conversions, and render the UI with sample state.
