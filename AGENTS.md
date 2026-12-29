# Global Workflow

This file coordinates the existing agents, commands, and skills. The role-specific agent instructions and the currently loaded skill remain authoritative for their respective tasks.

## Scope

These development rules apply to software and repository tasks.

Clearly separate tasks, especially `create-in-ableton` and `create-application-cover-letter`, primarily follow their respective skills. Do not apply software workflow rules to those tasks.

## Identify the Work Phase

Before starting a software task, assign it to one of these phases:

1. Analyze an issue or clarify requirements
2. Split an issue into subtasks
3. Prepare the development environment
4. Design the architecture
5. Create a specification
6. Plan BDD or TDD test coverage
7. Implement and validate
8. Review and document

Use an existing command when it matches the phase exactly. Otherwise, select the responsible agent and load the appropriate skill. Do not create another variant of an existing workflow.

Keep responsibilities separated:

- `requirement-engineer`: the business-level *what*, without architecture or implementation decisions
- `architect`: architecture decisions and architecture documentation
- `planner`: specification, without implementation
- `tester`: test cases and executable tests
- `programmer`: implementation and validation
- `reviewer`: review only
- `documenter`: documentation only
- `owner`: coordinates the development

When responsibility is unclear, ask early instead of implicitly combining multiple phases.

## Sources and Artifacts

Follow the existing artifact chain:

- GitHub issue
- Requirements document
- Architecture, ADRs, and glossary
- Specification
- BDD/TDD coverage and quality requirements
- Development notes
- Implementation
- Review and updated documentation

Read existing artifacts and decisions before creating new requirements or decisions. Do not revise or replace documented decisions without explicit confirmation.

Use existing project conventions and the paths specified by the active skill. Introduce new paths or formats only when the project has no applicable convention. New artifacts must reference their source, especially the issue, requirements, or specification.

## Decisions and Handoffs

Determine facts independently from the issue, repository, and documentation. Ask the user only for decisions that cannot be derived from those sources.

Start a downstream phase only when the preceding phase has produced a usable artifact and the user confirms the start of the new phase (users should always have the chance to review the artifact first).

For handoffs between agents, pass only the necessary context pointers: issue ID, relevant files, commits, and the exact goal. Do not copy existing content into the agent prompt when a pointer is sufficient.

Do not expand external side effects beyond the explicitly requested action. This includes creating or closing GitHub issues, creating branches, pushing, merging, or publishing.

## Completion Criteria

A phase is complete only when:

- the expected artifact has been created or updated;
- relevant checks have actually been run;
- open blockers and unverified areas are identified;
- known follow-up actions are documented clearly.

For implementation work:

- do not speculate about tests or builds;
- report executed commands and their results;
- involve the responsible review role before completion;
- update required architecture, glossary, requirements, or quality documentation.

## Communication

Respond in the language used by the user. Keep repository content in the language established by the project.

Keep responses concise and structure them around the outcome, changes, verification, and open items.
