# Agentic development workflow

## Status

This workflow is implemented and in active use for the Espectral project. It describes how I use the Oh My Pi harness, not a methodology I invented or a claim about how others should use the tool.

## Problem

Espectral spans Java plugins, backend services, analytics ingestion, and Discord integrations. A single change can touch configuration, game logic, data models, and public APIs. Working through that sequentially, or asking one monolithic agent to handle everything, creates long feedback loops, missed callers, and incomplete context. I needed a way to split work into bounded, verifiable pieces while keeping architectural decisions and final acceptance under my control.

## Approach

I use Oh My Pi as the orchestration harness. I decompose each change into a task graph, assign each node a role, express dependencies explicitly, and set review gates at the boundaries where mistakes are expensive. Agents are contributors, not owners. My responsibilities remain requirements, architecture, decomposition, model selection, acceptance criteria, review, debugging, validation, and deployment decisions.

## How AI was used

Role-based routing. Each task gets an agent role that matches the work. Scouts perform read-only exploration and mapping. Reviewers inspect for safety, correctness, and style. General task agents handle multi-step edits. Lower-latency agents run mechanical updates. I choose the role based on the risk and the kind of context the task needs.

Scoped parallel tasks. Once the task graph is clear, independent tasks run in parallel. The harness fans them out up to a concurrency limit and joins results before the next phase. I keep scopes tight so agents do not edit overlapping files or make incompatible assumptions.

Dependency ordering. I declare prerequisites explicitly. A task that needs a shared schema or interface waits for the task that defines it. This lets the harness respect data flow and contractual boundaries without requiring me to micromanage each step.

Review gates. I place a gate at the end of each phase. There I inspect the delivered changes, run the relevant build or runtime checks, and decide whether to proceed or rework the phase. In the representative refactor, each of the eight architecture phases had its own review and smoke-test boundary.

Handoffs. Agents pass state through small files and structured outputs rather than relying on a long chat transcript. A downstream task receives the upstream contract and result, which makes the handoff easier to inspect and reduces repeated explanation.

Failure reports. When an agent cannot finish, it should return what it tried, the observed error, and what information is missing. I then decide whether to assign a follow-up, fix the issue directly, or change the plan.

The refactor example. During one representative refactor, I split the work into 42 subagent tasks across 8 review gates, touched 97 files, and ended with 119 passing tests and a full automated game-cycle smoke test.

```mermaid
graph LR
    A[Define the change] --> B[Decompose into tasks]
    B --> C[Assign roles and dependencies]
    C --> D[Parallel execution]
    D --> E[Review gate]
    E --> F{Accept?}
    F -->|yes| G[Merge and validate]
    F -->|no| B
```

| Phase | Agent activity | Gate focus |
| --- | --- | --- |
| Discover | Scouts map files, callers, and contracts | Scope is correct |
| Define | I specify interfaces and acceptance criteria | Contracts are clear |
| Execute | 42 typed tasks run in dependency order | Files are consistent |
| Review | Reviewers and targeted checks | 8 gates catch mistakes |
| Verify | Tests and game-cycle smoke test | 119 tests pass |
| Merge | I inspect the diff and merge | Human acceptance |

That refactor was a turning point: it showed me that the harness could maintain consistency across a large surface area as long as I kept the boundaries explicit and stayed in the loop.

## Verification

At the refactor checkpoint, 119 tests passed and the automated game-cycle smoke test completed. A later build showed 217 discovered plugin tests with 199 passed, 18 skipped, and 0 failed. Those numbers are snapshots, not guarantees that the same coverage holds today. The full verification story is in [verification-and-safety.md](verification-and-safety.md).

## Current limitations

Gate timing depends on my availability, so the workflow is not continuous. Model context can miss cross-cutting concerns even when the task graph is correct. Not every failure is recoverable without human intervention, and the quality of the final output still depends on how well I scoped the work at the start.
