# Refactoring a 1,290-line UHC plugin into a clean architecture

## Status

The migration was completed and locally tested. This case study describes the recorded refactor checkpoint, where automated verification was complete but real-player validation was still pending.

## Problem

The core `UhcGame` class in `espectral_uhc` had grown to about 1,290 lines. It mixed state management, game lifecycle, border logic, scoring, and UI updates. Static registries, direct Bukkit calls, and singleton `EspectralUHC.getPlugin()` access made unit tests almost impossible, and regressions were hard to isolate. The codebase needed clear layer separation without breaking the public API or the existing save-file format.

## Approach

I split the plugin into four layers:

| Layer | Responsibility |
|---|---|
| Domain | Game state machine, `Game`, `UhcPlayer`, and `UhcTeam` |
| Application | Services, registries, the bootstrap composition root, and `CleanupService` |
| Infrastructure | Bukkit adapters, YAML repositories, and a Folia-ready scheduler stub |
| Presentation | Commands, listeners, and UI menus |

I kept the legacy `UhcGame` facade and the legacy enum intact so existing callers and save files continued to work. Ports and adapters for the scheduler, world, player, message, and persistence let domain code stay free of Bukkit. A `GameStateMachine` with concrete `LobbyState`, `StartingState`, `PlayingState`, and `EndedState` replaced free-form state assignment. `PlayingSubPhase` handled GRACE, MEETUP, and DEATHMATCH transitions explicitly. The `UhcGame` class dropped from 1,290 to about 355 lines and became a thin delegator.

```mermaid
graph TD
    P["Presentation: commands, listeners, UI"] --> A["Application: services, registries, ports"]
    A --> D["Domain: Game, FSM, UhcPlayer, UhcTeam"]
    I["Infrastructure: Bukkit adapters, YAML repos"] --> A
    I --> D
```

## How AI was used

I used the Oh My Pi harness to run an eight-phase multi-agent workflow with explicit dependencies and file-ownership rules. Subagents implemented scoped parts in waves, while review agents checked each phase for missed callers, broken boundaries, lifecycle problems, and incomplete tests. I defined the acceptance criteria, reviewed the findings, and decided when each phase could advance. Agents carried out much of the implementation, while I owned the architecture, task boundaries, review, debugging, and final acceptance.

## Verification

The refactor spanned 97 files across 42 subagent tasks and 8 advisor review gates. At the final checkpoint, 119 tests passed and the Mineflayer bot harness completed the full game cycle: lobby, start, scatter, chapter progression, border shrink, combat, win, and clean stop. A later local build (2.1.0-B) found 217 plugin tests, of which 199 passed, 18 were skipped, and 0 failed, plus 60 domain tests and 70 Palanctral-focused backend/replay tests. The scenario catalog at one recorded checkpoint showed 39 behaviorally verified scenarios and 1 experimental.

## Current limitations

The recorded checkpoint was still a local beta and had not been stress-tested with real players. Some subsystems retained the legacy enum and `UhcGame` facade for compatibility. The Folia adapter compiled as a placeholder, while the plugin continued to run on Bukkit. A Paper test-server command limitation required a fallback for automated death testing, and plugin reload remained unsupported because of lifecycle registration constraints.
