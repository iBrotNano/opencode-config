---
name: split-github-issue
description: Splits a GitHub issue into smaller sub-issues for further processing.
---

Check if the requirements can be separated into multiple smaller, manageable issues. If so, recommend smaller issues. Add all identified smaller issues to a list. Separate all issues as long as necessary until each issue is clear and focused. Once all issues are clear and focused, formulate them clearly and ask to create them on GitHub. Rewrite the initial issues as an epic and document the list of sub-issues in the order they should be addressed in the epic. Label the original issue as an epic.

Use the following template for creating issues on GitHub:

```markdown
# Issue Title

## User Story

Only if applicable, describe the user story context or scenario. Write only a story if a real user story exists. Not one a developer does or needs something.

## Goal

What the change aims to achieve or the problem it intends to solve.

## Scope

What is included in the change.

## Out of Scope

What is explicitly excluded from the change.

## Acceptance Criteria

- [ ] Given <context>, when <action>, then <expected outcome>.

## Dependencies

Dependencies on other issues, systems, or components required for this change.

## Notes

Additional notes or context relevant to the change.

```
