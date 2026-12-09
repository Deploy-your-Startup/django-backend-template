# Startup Factory workflow and interface

**Status**: Accepted

## Context

The Startup Factory needs the project's workflow, test policy and executable
checks before it can verify a feature. Those details change with the project.
The owner also wants proof that each scenario of a brief has a passing test.

## Decision

Two files at the repository root describe the project to the Factory, which
reads both at the selected Git revision:

- [`factory.yaml`](../../factory.yaml) is the feature line. It prepares and
  reviews the brief, waits for the owner's approval, builds, runs the checks,
  reviews the patch and sends problems back for another round. Each model
  station names its engine, model and skills; the workflow sets the budget.
- [`startup-interface.yaml`](../../startup-interface.yaml) says what the line
  can call: documents, `setup.*` commands for a new sandbox and `checks.*`
  commands that prove a change.

**Commands go through mise.** `mise install` comes first. Checks then run the
same `mise run` tasks as developers, so they use the directory and the Node
version this repository pins instead of what the sandbox ships. The tasks
delegate to each service's `make.sh` (ADR 0005). Dependency installs use
`mise exec`. `tests/test_agent_links_integration.py` is the exception: it needs
only a Python standard library and belongs to no service.

**Tests report as JUnit.** Playwright writes `e2e_tests/test-results/junit.xml`
on every run. Pytest writes `backend/test-results/junit.xml` when the interface
passes `--junitxml`. The Factory accepts a scenario when a passing test in a
report carries its `[scenario:<id>]` tag. Reports are ignored by Git.

## Consequences

- When a task or test runner changes, update the interface in the same commit.
- A new check needs a `mise` task and an entry in the interface. The line then
  runs it without a change to `factory.yaml`.
- Template updates preserve both files, so the project keeps its own workflow
  and commands. Adopt later improvements to the line by hand.
- The `deploy-your-startup` skill of the build station comes from the owner's
  machine: install it with `startup skills install`.

## Alternatives considered

- **A list of commands for each project in the Factory:** owners could not
  review command changes alongside the code they verify.
- **Calling `make.sh` directly:** works, but runs with whatever Node version the
  sandbox has.
