# Evidence index

This page records what the main figures in this repository mean. The numbers are snapshots from specific checkpoints, not live counters.

```mermaid
flowchart LR
    A[Implemented] --> B[Verified locally]
    B --> C[Exercised at runtime]
    C --> D[Deployed]
    D --> E[Observed over time]
```

| Claim | Evidence | Boundary |
| --- | --- | --- |
| Approximately 1,800 compressed game-server logs | The source log corpus and deterministic database builder | The files were parsed into analytics tables. This does not mean every possible event type is extracted. |
| Approximately 1.9 GB SQLite analytics database | Generated Palanctral database and table-level acceptance checks | A real analytics warehouse, with known technical debt and changing snapshots. |
| Approximately 504,000 Discord and 246,000 Minecraft messages | Structured Discord corpus and Minecraft chat table | Source data exists for retrieval and analysis. Identity coverage is incomplete. |
| Refactor across 97 files, 42 subagent tasks, and 8 review gates | Execution plan and migration report | A recorded multi-agent delivery checkpoint. |
| 119 passing tests and a full automated game cycle | Test output and Mineflayer smoke report | Local verification at the end of that refactor. |
| 217 discovered plugin tests, with 199 passed, 18 skipped, and 0 failed | Later Gradle build report | Local build snapshot. Skipped tests remain unverified coverage. |
| 60 domain tests and 70 focused backend and replay tests | Focused Java, Python, and JavaScript test runs | Local verification of selected contracts. |
| 39 scenarios verified and 1 experimental | RCON, bot, and manual behavior reports | Recorded scenario checkpoint. The current registry is larger and not fully verified. |
| Telemetry and replay pipeline | Java recorder, JSONL artifacts, Python importer, APIs, browser viewer, and runtime logs | Implemented and exercised with live-game data. Full inventory capture and non-UHC replay types remain incomplete. |
| Polling integration | Plugin client and service, Palanctral API, tests, and local harness | Implemented and locally tested. The complete real-player production flow is not yet claimed. |
| RAG indexing and retrieval | Corpus, chunking, SQLite schema, retrieval functions, bot-context adapter, and tests | Local implementation exists. Production population, quality evaluation, and long-term operation are not established. |
| Paid custom UHC workflow | Pricing, ledger, order state machine, web configurator, and 41 targeted tests | Local prototype. Public routes and the final server handoff were not live at the audited checkpoint. |
| Telemetry overwrite fix | Incident report, append-safe finalization, deduplication changes, reimport results, and later deployment report | The specific restart overwrite was corrected and later versions were deployed. Coverage sanity checks remain incomplete. |
| Agent reliability controls | Dated complaint reports and explicit review gates | A practiced human-in-the-loop process, not an automated guarantee or formal hallucination benchmark. |

The boundary matters more than the largest number. Code can exist without being tested. Tests can pass without proving deployment. A deployed service can still have unmeasured long-term behavior. I use this index to keep those claims separate.