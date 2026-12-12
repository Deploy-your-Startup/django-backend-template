# Explicit Startup Factory contracts

**Status**: Accepted

## Context

A Windmill worker needs reproducible project commands and review context.
The presence of a tool configuration file does not describe the checks to run.

## Decision

Publish named resources and ordered argument lists in
[startup-interface.yaml](../../startup-interface.yaml). Reference their IDs in
[factory.yaml](../../factory.yaml) to configure individual stations of the Hub
feature workflow. Keep `acceptance: plan` so the approved plan determines the
evidence required for each feature. The Hub owns the workflow and permissions.

## Consequences

The native worker needs uv, mise, PostgreSQL with `pg_virtualenv` and Chromium
system libraries. Each database check uses a disposable cluster. The worker
collects a fresh JUnit report from the backend integration tests.

Copier seeds both contracts and preserves existing versions on updates.
When changing service commands or adding checks, update the interface and
station selections together. Commit both files before starting a new run.

## Alternatives considered

Inferring commands from filenames would silently omit project-specific
checks. Copying the full Hub workflow would duplicate its routing rules.
