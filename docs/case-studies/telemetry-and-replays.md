# Telemetry and browser replays

## Status

The UHC telemetry path is implemented and has been exercised with live-game data. The plugin writes snapshots and markers, Palanctral imports them, FastAPI serves them, and the browser viewer renders a time-based map. The current system is UHC-focused and does not yet capture every inventory detail described in the longer-term vision.

## Problem

A winner list explains the result of a match, but not how it happened. I wanted to reconstruct player movement, team encounters, border pressure, deaths, and dimension changes without adding noticeable work to the game loop. The data also had to survive server restarts and remain useful after the raw telemetry files were archived.

## Approach

```mermaid
flowchart LR
    A[Java plugin] -->|snapshots and markers| B[JSONL files]
    B -->|sync and import| C[SQLite telemetry tables]
    C --> D[FastAPI replay API]
    D --> E[Leaflet and Cubiomes viewer]
```

During a match, the plugin records player position, dimension, health, hunger, armor and held-item summaries, effects, team information, border changes, and replay markers such as deaths and portals. Disk output is flushed asynchronously. Separate metadata keeps the game seed, timing, worlds, winner, and sample counts.

The importer reads finalized telemetry, metadata, border history, and marker files into normalized SQLite tables. It tracks processed files so repeated runs are safe. Older raw files can be compressed while the database remains queryable.

The API exposes replay metadata, snapshots, border history, markers, and signed share links. The JavaScript viewer renders a Leaflet map backed by Cubiomes WebAssembly, interpolates movement between samples, switches dimensions, shows team colors and player status, and provides play, pause, speed, trails, selection, and a time slider. A small Director API lets another page control the viewer for presentations.

## How AI was used

Agents implemented parts of the Java recorder, persistence layer, importer, APIs, viewer, and focused tests. I defined the replay requirements, split work across the Java, Python, and browser boundaries, reviewed the data contracts, and decided what evidence was strong enough to accept. When a restart bug silently destroyed earlier telemetry, I used agents to investigate and implement the fix while I verified the root cause and deployment boundary.

## Verification

A recorded local build passed 15 focused Python replay tests and 55 JavaScript replay tests. Runtime logs show replay pages and their metadata, snapshot, border, and static-asset requests returning successfully. A public showcase was built from live API facts and drove the deployed viewer through its Director API. A later production reimport removed duplicate samples and verified that no duplicates remained for the affected replay.

## Current limitations

The plugin does not yet persist the complete 36-slot inventory, so the viewer cannot reconstruct every potion, resource, tool, enchantment, or usage event. Bingo cards and Meetup-specific replay types are not implemented. Some viewer details, such as grouping every player exactly as described in the full vision, remain incomplete. Long-term storage and performance across a much larger season archive still need measurement.

The restart data-loss incident is documented separately in [Telemetry data loss during a restart cycle](../incidents/telemetry-data-loss.md).