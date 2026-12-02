---
name: split-github-issue
description: Splits a GitHub issue into smaller sub-issues for further processing.
---

# Split GitHub Issue

Check if the requirements can be separated into multiple smaller, manageable issues. If so, recommend smaller issues. Add all identified smaller issues to a list. Then loop through the list and further break down any complex issues as long as necessary until each issue is clear and focused to one single task. 

Once all issues are clear and focused, formulate them clearly and ask to create them on GitHub. If the user confirms, proceed with creating the issues. Rewrite the initial issues as an epic and document the list of sub-issues in the order they should be addressed in the epic. Label the original issue as an epic.

Use the template [GITHUB-ISSUE-FORMAT.md](./GITHUB-ISSUE-FORMAT.md) for creating issues on GitHub.