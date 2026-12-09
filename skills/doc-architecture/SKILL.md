---
name: doc-architecture
description: Generates architecture documentation for a requirement document.
---

Document the architecture decisions, system components, and their interactions clearly.

Use a hybrid of arc42 + C4 + Architecture Decision Records (ADR) to document the architecture.

Use the following elements to document the architecture:

- Context diagram C4 Level 1 for 03-context
- Container diagram C4 Level 2 for 05-building-blocks
- Component diagram C4 Level 3 for 05-building-blocks
- Sequence diagram for 06-runtime-view
- Activity diagram for 06-runtime-view
- Event-Flow diagram for 06-runtime-view
- C4 Deployment Diagram for 07-deployment-view
- ER-Diagramm, where applicable
- Domain-Modell, where applicable
- Event-Modell, where applicable
- Data flow diagram, where applicable

Create final architecture documents under docs/architecture/. The folder structure should reflect the arc42 template.

```
/
├── docs/
│   └── architecture/
│       ├── 01-introduction.md
│       ├── 02-constraints.md
│       ├── 03-context.md
│       ├── 04-solution-strategy.md
│       ├── 05-building-blocks.md
│       ├── 06-runtime-view.md
│       ├── 07-deployment-view.md
│       ├── 08-cross-cutting-concepts.md
│       ├── 09-architecture-decisions/
│       │   ├── 0001-event-sourced-orders.md
│       │   └── 0002-postgres-for-write-model.md
│       ├── 10-quality-requirements/
│       │   └── general.md
│       ├── 10-quality-requirements/
│       │   └── general.md
│       ├── 11-risk-and-technical-debt.md
│       └── 12-glossary.md
└── src/
```

Create the folders and files lazily, only when needed.

Update existing documents under docs/architecture/ as the architecture evolves. Ensure that all diagrams and models remain consistent with the current state of the system.

Don't use issue specific formulations. New architecture decisions and updates should be documented in a general and reusable manner.

**Bad:** 
- "We decided to use Postgres for the write model because issue #123 required it."
- "We added an event-sourced order system due to issue #456."

**Good:** 
- "The write model uses Postgres to ensure reliable and consistent data storage."
- "The order system is designed using event sourcing to capture all state changes as events."