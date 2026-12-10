---
name: bdd
description: Create and run behavior-driven tests from issue acceptance criteria, requirements, specifications, and quality requirements.
argument-hint: <issue-id> <requirement-file> <spec-file> <quality-requirement-file>
---

# Behavior-Driven Development

Turn the agreed behavior into executable tests through the project's public interfaces. Use readable Given-When-Then scenarios, expressed in the language and test conventions already used by the project. A scenario is not complete until it runs automatically and asserts observable behavior.

## Discover the sources and test setup

1. Read the issue and identify its acceptance criteria. Find and read any requirements document and specification linked to or written for that issue. Also read `docs/architecture/10-quality-requirements/general.md` when it exists.
2. Inspect the repository's technology stack, package or build manifests, existing tests, test commands, and CI configuration. When exploring the codebase, read `docs/architecture/12-glossary.md` (if it exists) so test names and interface vocabulary match the project's domain language. Also, respect the architecture of the system documented in `docs/architecture/*`.
3. Reuse the existing test framework and conventions when possible. If there is no test suite, @interview the user to select a maintained framework or tool that fits the detected language, stack, and project conventions. Add only the dependencies and configuration needed to run it. Document the selection and setup in `docs/architecture/10-quality-requirements/general.md`. Do not select a framework by habit or introduce a second runner without a clear need. Executable tests live in the folder `tests/bdd`. Manual tests in `tests/manual`.
4. Prefer an existing public entry point and the highest practical test seam. Use the real application path where feasible, with test doubles only at external boundaries. If the required behavior cannot be reached through an existing interface, explain the smallest necessary seam before adding one.

## Build traceable scenarios

Search for acceptance criteria in the issue itself and the issues requirements at `docs/requirements/<issue-id>`. Create a coverage map from each acceptance criterion to one or more executable tests. Keep each source's wording or identifier recognizable in the scenario name or a nearby test comment, following local conventions. If a requirement needs a manual assessment or cannot reasonably be tested, record the reason and the remaining verification needed; do not claim it is covered by an unrelated test. Write the coverage map at `docs/architecture/10-quality-requirements/<issue-id>.md`.

For each criterion in `docs/architecture/10-quality-requirements/<issue-id>.md`:

- Write a concise Given-When-Then scenario describing a meaningful user or caller outcome.
- Use concrete examples and assert the resulting observable behavior, including relevant failure or boundary cases required by the source.
- Add the scenario to the existing suite, or create the smallest runnable suite when none exists. Use Gherkin files only when the project has or needs a compatible runner; otherwise express Given-When-Then in the project's ordinary test framework.
- Make sure the test is discovered and runs automatically through the repository's standard test command and, where applicable, CI. Do not count prose-only scenarios or skipped/pending tests as coverage.

## Run and report

Run the new or updated tests, then run the narrowest relevant existing test command. Confirm the test suite is discoverable and invoked by the project's normal automated workflow. Fix test setup or discovery problems introduced by the change; do not hide failures by skipping tests or weakening assertions.
