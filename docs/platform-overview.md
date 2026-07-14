# Platform overview

Espectral is a personal Minecraft UHC platform with Java game plugins, Python services, a JavaScript replay interface, Discord automation, and supporting infrastructure. I use it both as a real community project and as a place to learn how AI agents behave on software that has state, users, operational constraints, and consequences when something goes wrong.

## How the system fits together

```mermaid
flowchart LR
    A[Java game plugins] -->|telemetry and events| B[Python ingestion]
    C[Server and Discord logs] --> B
    B --> D[SQLite analytics database]
    D --> E[FastAPI services]
    E --> F[JavaScript dashboards and replay viewer]
    G[Discord bot] <--> E
    G -->|controlled hosting actions| A
```

| Part | What it does |
| --- | --- |
| Java plugins | Run UHC and related game modes, manage their lifecycles, and record telemetry and events. |
| Python pipeline | Parses logs, imports telemetry, resolves identities, and builds the analytics database. |
| FastAPI services | Serve dashboards, player profiles, replay data, polls, and authenticated staff tools. |
| JavaScript interface | Displays analytics and renders game replays on an interactive map and timeline. |
| Discord bot | Handles scheduling, status, operational commands, community tools, and experimental RAG context. |

The Java side uses explicit game states and application services so that match logic is not concentrated in one large class. The Python side converts logs and telemetry into structured SQLite tables. The browser then reads those tables through APIs rather than accessing raw files. This separation made it possible to test each boundary independently and to replace parts without redesigning the whole platform.

## Data flow

During a UHC, the plugin records player position, dimension, health, hunger, armor and held-item summaries, effects, team information, border changes, and important replay markers. File output is flushed asynchronously so routine disk work does not block the game loop. Finalized files are copied to the analytics system and imported into SQLite.

The analytics pipeline also parses compressed server logs and a Discord message corpus. Identity resolution combines UUID evidence, historical names, normalized matching, and a human-review step. Public pages use aggregate or approved data rather than exposing the private source records.

The replay API returns metadata, time-based snapshots, border history, and event markers. The JavaScript viewer uses Leaflet and a Cubiomes WebAssembly map to show movement across dimensions, team colors, player status, trails, and a controllable timeline. Signed share links allow selected replays to be opened without exposing the staff dashboard.

## Where AI is involved

I use Oh My Pi as the development harness. AI agents investigate code, propose plans, implement scoped changes, draft tests, and review completed phases. I remain responsible for the requirements, architecture, task boundaries, model selection, acceptance criteria, debugging, validation, and deployment decisions. The agents contribute implementation, but they do not decide what counts as complete.

AI is also present inside the platform. DeepSeek is used for structured conduct analysis over selected chat transcripts. A deterministic local sportsmanship detector provides a separate rules-based signal. The RAG work adds chunking, indexing, retrieval, and local chatbot-context integration over the Discord and Minecraft message corpus. That RAG path is still experimental and is not presented as a fully evaluated production system.

## Current boundary

The analytics pipeline, replay path, conduct processing, and parts of the supporting infrastructure have been deployed and exercised. The large Java refactor is locally test-backed, but its recorded checkpoint still required real-player validation. Polling is implemented and locally tested, while its complete production player flow is not yet proven. The custom paid-UHC workflow is a local prototype with an incomplete server handoff.

This distinction matters to me. Source code proves implementation. Tests prove specific contracts. Runtime checks prove integration under a particular environment. Deployment proves that a version reached a server. None of those alone proves long-term reliability.