# Verification and safety

## Status

I use a layered verification process for agent-assisted changes. The exact depth depends on the feature, and some work still stops at local validation because it needs real players or a controlled production window.

## Why I need separate gates

An agent can produce code that looks convincing and still be wrong. Compilation catches syntax and type errors, but it does not prove game behavior. A unit test proves only the contract it exercises. A local server can reveal lifecycle and integration problems, while real-player testing can expose timing and usability issues that bots do not reproduce.

I therefore keep implementation, local testing, runtime testing, deployment, and sustained operation as separate claims.

```mermaid
flowchart TD
    A[Inspect the existing system] --> B[Build and focused tests]
    B --> C[Integration tests]
    C --> D[Automated runtime smoke test]
    D --> E[Human validation]
    E --> F[Deployment decision]
```

| Level | What it tells me |
| --- | --- |
| Source inspection | The proposed change matches the existing architecture and known callers. |
| Focused tests | The changed behavior and important edge cases meet their contracts. |
| Integration tests | Components still agree on data formats, lifecycle, and error handling. |
| Runtime smoke test | The software starts and completes a representative workflow. |
| Human validation | Timing, presentation, and real interaction are acceptable. |
| Deployment check | The intended version is live and its service or server starts correctly. |

Agents help with inspection, implementation, tests, and review. I define the acceptance criteria, examine failures, and decide whether the evidence is strong enough to continue. A reviewer can challenge a change, but an agent's statement that something works is never the evidence by itself.

## Recorded verification snapshots

One refactor checkpoint finished with 119 passing tests and a complete automated game cycle. A later build discovered 217 plugin tests, with 199 passed, 18 skipped, and 0 failed. Separate runs recorded 60 domain tests and 70 focused backend and replay tests. Another checkpoint behaviorally verified 39 scenarios and kept one experimental.

These are dated snapshots, not permanent coverage claims. The skipped tests remain skipped coverage, and many later-added scenarios still require behavioral validation.

## Safety boundaries

Public documentation excludes credentials, private addresses, player names, chat content, identity mappings, and private source. Secrets remain in environment files. Builds happen locally, and deployed plugin files include their version so the live artifact can be identified without starting it.

Production operations use narrow interfaces. Game-server power actions are separated from administrative server-management APIs. Destructive actions are not delegated casually. Important data files are treated as read-only inputs. Changes that touch authentication, identity, telemetry retention, or server lifecycle require stronger review because a plausible mistake can lose data or affect users.

## Current limitations

Automated coverage is not exhaustive. Bot tests cannot reproduce every network condition or player interaction. Retrieval quality for the RAG system has not been evaluated over a sustained production workload. Some workflows remain local prototypes. Final safety still depends on my review and on keeping the evidence boundary explicit.