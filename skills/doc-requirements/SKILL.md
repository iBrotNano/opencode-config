---
name: doc-requirements
description: Generates requirement documents for GitHub issues.
---

Create a requirements document under docs/issues/#<issue-id>/requirements-<issue-id>.md. The format must be markdown. The documents structure should be a hybrid of PRD + User Stories + ISO 29148.

```markdown
# Requirements - Issue #<Issue-ID>: <Title>

| Field  | Value                  |
| ------ | ---------------------- |
| Issue  | <Link to GitHub issue> |
| Status | Final draft for review |
| Date   | 2026-11-30             |
| Owner  | <GitHub username>      |

## 1. Business Goal

<Describe the business goal or objective that this issue aims to achieve.>

## 2. Stakeholders

| Stakeholder                     | Interest                                                                                |
| ------------------------------- | --------------------------------------------------------------------------------------- |
| Project owner (Marcel Melzig)   | Defines scope, accepts the prototype, decides whether production continues.             |
| Player / playtester             | Judges whether the loop is fun, readable and worth repeating.                           |
| Game design and balancing       | Owns tuning values, scaling curves and content parameters.                              |
| Child issue owners (#36 to #44) | Implement combat, enemies, generation, bosses, progression, loot, meta, UI and balance. |
| Future presentation epic (#45)  | Replaces placeholder visuals and audio with final pixel art, animation and sound.       |

## 3. Scope / Out of Scope

### In Scope

- Feature 1
- Feature 2
- Feature 3

### Out of Scope

- Out of Scope Feature 1
- Out of Scope Feature 2
- Out of Scope Feature 3

## 4. Functional Requirements

### 4.1 Feature 1

| ID                                    | Requirement   |
| ------------------------------------- | ------------- |
| FR-<issue-id>-<number-of-requirement> | <description> |

## 5. Non Functional Requirements

| ID                                                    | Requirement   |
| ----------------------------------------------------- | ------------- |
| NFR-<issue-id>-<number-of-non-functional-requirement> | <description> |

## 6. User Stories

### US-<issue-id>-<number-of-user-story> - <title>

<description of the user story, including the context, action, and expected outcome.>

## 7. Acceptance Criteria

### 7.1 Feature 1

- [ ] AC-<issue-id>-<number-of-acceptance-criteria>: Given ..., when ..., then ...

## 8. Constraints

| ID                                  | Constraint    |
| ----------------------------------- | ------------- |
| C-<issue-id>-<number-of-constraint> | <description> |

## 9. Risks

| Risk                      | Impact                      | Mitigation                      |
| ------------------------- | --------------------------- | ------------------------------- |
| <description of the risk> | <description of the impact> | <description of the mitigation> |

## 10. Traceability Matrix

| Decision / Source | Requirements | Acceptance Criteria |
| ----------------- | ------------ | ------------------- ||
| <description of the decision or source> | <list of related requirements> | <list of related acceptance criteria> |

## 11. Prototype Definition of Done

<description of the prototype definition of done>

## 12. Decision Log

| Decision   | Choice   |
| ---------- | -------- |
| <decision> | <choice> |
```

After creating the requirements document create or update `docs/glossary.md` with any new terms or definitions introduced in the requirements.