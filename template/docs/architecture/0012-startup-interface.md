# Startup Factory workflow and interface

**Status**: Accepted

## Context

The Startup Factory needs the project's workflow, test policy and executable
checks before it can verify a feature. Those details change with the project.

## Decision

The project versions its feature workflow in [`factory.yaml`](../../factory.yaml)
and offers its test policy and check commands in
[`startup-interface.yaml`](../../startup-interface.yaml). The Factory reads
both files at the selected Git revision. The interface uses the same service
commands as local development, including the browser suite and its disposable
database.

## Consequences

When check commands change, update the interface in the same commit. Use
`factory.yaml` to change the project's feature workflow, including the engine
and model of its build station and the run's budget. Template updates
preserve both files so the project can keep its own workflow and commands.

## Alternatives considered

The Factory could keep a separate list of commands for each project.
Keeping the interface in the project lets its owners review command changes
alongside the code they verify.
