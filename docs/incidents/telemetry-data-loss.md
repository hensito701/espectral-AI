# Telemetry data loss during a restart cycle

## Status

Resolved. The overwrite path was replaced with append-safe finalization, later versions added duplicate protection, and the affected replay was reimported with duplicate rows removed. A coverage sanity check is still missing.

## What happened

A real UHC ran for roughly 50 minutes while the server restarted several times during plugin updates. Each restart detected the unfinished telemetry file and finalized it. The finalized filename was based only on the game identifier, so every restart wrote to the same destination.

The code used a replace operation. Instead of preserving each recovered segment, a later restart deleted the segment recovered by the previous one. The surviving file covered only the final few minutes of the game, and Palanctral imported it without warning.

## Evidence and impact

The server log recorded several orphan-finalization events for the same game. The surviving file contained 93 samples covering 113 seconds, far less than the roughly 52-minute game. Its first and last timestamps matched only the final restarted session.

The replay page worked, which initially made the failure less obvious. The pipeline had valid JSON, valid metadata, and a valid game identifier, but incomplete history. There was no check comparing expected game duration with recorded sample coverage.

## Root cause

```mermaid
flowchart TD
    A[Live telemetry segment] --> B[Server restart]
    B --> C[Finalize to game-id filename]
    C --> D{Final file already exists?}
    D -->|Yes| E[Replace previous segment]
    D -->|No| F[Keep segment]
```

The recovery path assumed one finalization per game. That assumption was false when a game survived more than one restart. The filename did not identify the restart segment, the move replaced existing data, and the logs did not show before-and-after sample counts.

## Fix

Finalization now appends a restart segment when the final file already exists. Metadata keeps the earliest start, the latest end, and combined sample counts. Later hardening added duplicate checks in the sampler, importer, and replay query because appending can preserve overlapping samples as well as missing ones. File merging is streamed instead of loading complete shards into memory.

## How AI was used

I used Oh My Pi to keep the incident report, plugin code, importer, and replay query in one investigation. Agents implemented the append and metadata merge, then worked on duplicate protection across the Java and Python boundaries. I reviewed the root cause, checked the resulting contracts, ran the local verification, and controlled the deployment decision.

## Verification

| Check | Observed result |
| --- | --- |
| Java build and focused tests | Passed |
| Automated multi-bot game cycles | Completed without the earlier lifecycle leak |
| Affected replay reimport | Duplicate rows removed and no duplicates remained under the chosen key |
| Later version deployment | Plugin started successfully with the hardened telemetry path |

## Current limitations

The importer still lacks the proposed warning that compares sample count with expected coverage. Duplicate protection cannot reconstruct data that was never written. Long-term archive size, replay-query performance, and recovery across more complex multi-server workflows still need measurement.

## Lesson

A syntactically valid telemetry file is not necessarily a complete one. Recovery code needs stronger guarantees than the normal shutdown path because it runs when state is already uncertain. I now treat append safety, visible sample counts, idempotent import, and explicit coverage checks as separate requirements.