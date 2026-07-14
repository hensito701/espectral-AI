# Data and identity pipeline

## Status

The Minecraft log pipeline, Discord corpus, analytics database, and identity-review tools are implemented. Palanctral has been deployed for analytics and replay use. Identity resolution remains intentionally incomplete because uncertain links need human review rather than automatic guessing.

## Problem

The same community member can appear under several Minecraft names, a Discord account, and an older name in the wins archive. Logs also come from different dates and formats. I needed a repeatable way to turn those sources into useful analytics without treating a weak name match as a confirmed identity or modifying the manually curated source files.

## Approach

```mermaid
flowchart LR
    A[Compressed server logs] --> B[Parser and database builder]
    C[Discord message corpus] --> B
    B --> D[SQLite analytics database]
    D --> E[Identity enrichment]
    E --> F[Deterministic clustering]
    F --> G[Human review output]
```

The source corpus contains approximately 1,800 compressed server logs. Python parsers extract sessions, chat, deaths, game starts, teams, UUID evidence, and daily activity. A deterministic builder turns those records into a SQLite analytics database of approximately 1.9 GB. The database can be rebuilt from source rather than relying on undocumented manual edits.

Identity enrichment uses UUID evidence, historical names, normalized matching, and external profile data. A union-find step groups nicknames connected by strong evidence into canonical player records. Wins and Discord links are correlated through separate reviewable stages. Lower-confidence Discord matches are exported for human review instead of being promoted automatically.

The message corpus contains approximately 504,000 Discord messages and 246,000 Minecraft messages. Extraction supports checkpoints and deduplication so long runs can resume safely. The corpus feeds conduct analysis, profiles, search, and the experimental RAG layer.

Timezone handling is explicit because source logs, stored day partitions, and public weekly reports use different boundaries. Tests cover date transitions, daylight-saving behavior, deterministic output, and protections against leaking private nicknames into public aggregate data.

## How AI was used

I used agents for parser work, schema changes, identity scripts, extraction workers, tests, and status reports. The large Discord extraction was delegated as a resumable data task while I reviewed counts and outputs. I defined which sources were authoritative, which files were read-only, and where a human decision was required. I also kept data-pipeline work separate from public presentation so private source records were not exposed by default.

## Verification

The database builder has focused tests for log parsing, clustering, queries, identity resolution, security headers, replay markers, and public dashboard output. Acceptance checks record table sizes and relationships rather than only confirming that a script exited successfully. The Discord and Minecraft counts are snapshots from completed ingests, and the identity review reports matched and unmatched authors separately.

## Current limitations

Discord-to-Minecraft identity coverage is partial. Some external name-history enrichment is unreliable, and canonical player identifiers can still shift after a full rebuild. The mode-switching server's logs are not yet included. The daily ingestion path has changed over time, so I do not present every source as a fully automatic real-time pipeline. The system is a rebuild-oriented analytics warehouse, not a streaming platform.