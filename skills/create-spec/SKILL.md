---
name: create-spec
description: "Turn an issue, it's requirements and architecture into a spec."
disable-model-invocation: true
argument-hint: <issue-id> <requirement-file>
---

This skill takes an issue, its requirements and architecture and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

## Process

1. Use @read-github-issue with the defined issue.

2. Inspect the requirements of the issue.

3. Inspect the architecture at `docs/architecture`. Use the project's domain glossary vocabulary throughout at `docs/architecture/12-glossary.md` in the spec, and respect any ADRs at `docs/architecture/09-architecture-decisions` in the area you're touching.

4. Explore the repo to understand the current state of the codebase, if you haven't already.

5. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user that these seams match their expectations with the skill @interview.

6. Write the spec using the template [SPEC-FORMAT.md](./SPEC-FORMAT.md) under `docs/current-dev/#<issue-id>-spec.md`.