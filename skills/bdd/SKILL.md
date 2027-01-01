---
name: bdd
description: Turn issue acceptance criteria into executable Gherkin .feature tests and documented manual tests.
argument-hint: <issue-id> <requirement-file> <spec-file> <quality-requirement-file>
---

# Behavior-Driven Development

Turn agreed behavior into executable tests through the project's public interfaces.
Write scenarios in Gherkin and store them in `.feature` files under `tests/bdd`.
When behavior cannot be exercised automatically, document it as a manual test under `tests/manual`.

## Prepare the test plan

1. Read the issue and identify its acceptance criteria specified in the issue and the supplied requirements file, specification file, and quality-requirement file.
2. Inspect package manifests, existing tests, test commands, Gherkin runner configuration, and CI. Read `docs/architecture/12-glossary.md` and the architecture under `docs/architecture/*` when present.
3. Reuse the existing Gherkin runner, step-definition conventions, public interfaces, and test command. If no compatible runner exists, use `@interview` to select a maintained runner for the detected stack. Add only the runner and configuration needed to execute `.feature` files.
4. Build a coverage map that identifies every acceptance criterion and maps it to:
   - one or more `.feature` scenarios;
   - one or more manual tests; or
   - both when executable tests cover only part of the criterion.

Write the map at `docs/current-dev/#<issue-id>-bdd-coverage-map.md`.

## Write automated Gherkin tests

- Group scenarios by feature in `.feature` files under `tests/bdd`.
- Include concrete `Given`, `When`, `Then`, and, when needed, `And` or `But` steps.
- Include the normal case and relevant boundary, failure, empty-data, security, or data-loss examples required by the acceptance criteria.
- Use domain vocabulary from the glossary.
- Describe observable behavior, not implementation details.
- Implement step definitions through public interfaces and the highest practical test seam.
- Use test doubles only for external boundaries such as APIs, databases, file systems, clocks, and randomness. Do not mock internal collaborators.
- Make each scenario runnable and assert its observable result. Do not add pending, skipped, or prose-only scenarios as coverage.

Example:

```gherkin
@AC-123-1
Feature: User checkout

  Scenario: Checkout succeeds with a valid cart
    Given a cart containing one book
    When the customer confirms checkout with valid payment
    Then the order status is "confirmed"
```

## Document manual tests

Record a manual test when automation is unsuitable or cannot reach the behavior through a supported seam. State the reason explicitly; do not mark the criterion as automatically covered.

Group manual tests by feature at `tests/manual/<feature-name>.md`.
Use a stable test ID and a separate section for each manual test:

```markdown
## TC-<issue-id>-1: <Title>

| Key | Value |
| --- | --- |
| ID | TC-<issue-id>-1 |
| Criterion | AC-<issue-id>-1 |

### Prerequisites

Required setup and environment.

### Steps

1. Perform the first action.
2. Perform the next action.

### Expected Result

Describe the observable result.

### Automation Reason

Explain why manual verification is required.
```

Include a separate section for each distinct manual outcome or edge case.

## Verify coverage

- Confirm every acceptance criterion has at least one `.feature` scenario, manual test, or explicit documented split of coverage.
- Confirm every `.feature` file is discovered and executed by the repository's standard test command and CI.
- Run the new tests, then run the narrowest relevant existing test command.
- Fix introduced runner, discovery, or setup failures.
- Report executed commands and results, and list any manual tests that still require execution.

The skill is complete only when the `.feature` files, step implementations, manual-test descriptions, and coverage map exist at the paths above and the automated suite has been run.
