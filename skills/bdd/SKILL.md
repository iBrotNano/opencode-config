---
name: bdd
description: Create and run behavior-driven tests from issue acceptance criteria, requirements, specifications, and quality requirements.
---

# Behavior-Driven Development

Turn the agreed behavior into executable tests through the project's public interfaces. Use readable Given-When-Then scenarios, expressed in the language and test conventions already used by the project. A scenario is not complete until it runs automatically and asserts observable behavior.

## Discover the sources and test setup

1. Read the issue and identify its acceptance criteria. Find and read any requirements document and specification linked to or written for that issue. Also read `docs/architecture/10-quality-requirements.md` when it exists.
2. Inspect the repository's technology stack, package or build manifests, existing tests, test commands, and CI configuration. Read `docs/architecture/12-glossary.md` if present and use its domain terms.
3. Reuse the existing test framework and conventions when possible. If there is no test suite, choose a maintained framework or tool that fits the detected language, stack, and project conventions; add only the dependencies and configuration needed to run it. Do not select a framework by habit or introduce a second runner without a clear need. Tests live in the folder `tests/bdd`.
4. Prefer an existing public entry point and the highest practical test seam. Use the real application path where feasible, with test doubles only at external boundaries. If the required behavior cannot be reached through an existing interface, explain the smallest necessary seam before adding one.

## Build traceable scenarios

Create a coverage map from each acceptance criterion, requirement, specification, and quality requirement to one or more executable tests. Keep each source's wording or identifier recognizable in the scenario name or a nearby test comment, following local conventions. Do not silently omit, merge away, or invent criteria; flag conflicts, ambiguity, or missing source documents.

For each criterion:

- Write a concise Given-When-Then scenario describing a meaningful user or caller outcome.
- Use concrete examples and assert the resulting observable behavior, including relevant failure or boundary cases required by the source.
- Add the scenario to the existing suite, or create the smallest runnable suite when none exists. Use Gherkin files only when the project has or needs a compatible runner; otherwise express Given-When-Then in the project's ordinary test framework.
- Make sure the test is discovered and runs automatically through the repository's standard test command and, where applicable, CI. Do not count prose-only scenarios or skipped/pending tests as coverage.

For `docs/architecture/10-quality-requirements.md`, map every listed quality requirement to an automated test where it can be falsified automatically. If a requirement needs a manual assessment or cannot reasonably be tested, record the reason and the remaining verification needed; do not claim it is covered by an unrelated test.

## Run and report

Run the new or updated tests, then run the narrowest relevant existing test command. Confirm the test suite is discoverable and invoked by the project's normal automated workflow. Fix test setup or discovery problems introduced by the change; do not hide failures by skipping tests or weakening assertions.

Report the framework choice and why it fits the stack, the command used to run tests, and a concise coverage map showing each source criterion and its test. Document those choices in `docs/architecture/10-quality-requirements.md`. Identify any criteria not covered, unavailable documents, unresolved ambiguities, failures, and quality requirements needing manual verification.
