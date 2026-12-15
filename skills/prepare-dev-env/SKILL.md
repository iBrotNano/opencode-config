---
name: prepare-dev-env
description: Takes an issue and prepares the environment for development.
argument-hint: <issue-id> <parent-id>
---

# Goal

Prepare the development environment for the issue.

# Scope

Create a feature branch remotely for new features or a bugfix branch for fixing issues on GitHub. Feature branches should be named `feature/#<issue-id>` and bugfix branches should be named `bugfix/<issue-id>`. Branches are branched from the branch of parent issues if existing.

#1 --> #2 (parent issue to current issue)
main --> feature/#1 --> feature/#2

Checkout the branch locally after creating it. Link the remote branch to the issue on GitHub.

Analyse the GitHub issue and prepare a note document in the `docs/current-dev/#<issue-id>-notes.md` for tracking the development tasks related to the issue. The document has the format [NOTE-TEMPLATE.md](./NOTE-TEMPLATE.md).

Add the link to the GitHub issue in the note document for reference at the placeholder <link-to-issue>.

# Out of Scope

Never do anything except the explicitly defined steps.

# Acceptance Criteria

- A feature or bugfix branch is created remotely on GitHub and checked out locally.
- The remote branch is linked to the issue on GitHub.
- A note document is prepared in `docs/current-dev/#<issue-id>-notes.md` with the format [NOTE-TEMPLATE.md](./NOTE-TEMPLATE.md).
- The link to the GitHub issue is added in the note document at the placeholder <link-to-issue>.