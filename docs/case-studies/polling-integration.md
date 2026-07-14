# In-game polling integration

## Status

The Palanctral polling API and the Java plugin integration are implemented and locally tested. I have not yet proven the complete staff-to-real-player flow during a production UHC, so I present it as an integrated beta rather than a finished live feature.

## Problem

I wanted staff to create a poll in Palanctral and deliver it once to eligible players in the Minecraft lobby. A player should be able to vote from chat, receive feedback, and avoid seeing the same poll repeatedly. The game server also cannot pause its main thread while it waits for the web service.

## Approach

```mermaid
flowchart LR
    A[Staff creates campaign] --> B[Palanctral API]
    B -->|asynchronous request| C[Java poll service]
    C --> D[Eligible lobby player]
    D -->|vote command| C
    C -->|record response| B
```

Palanctral stores campaigns, options, prompts, responses, and pending reprompts in SQLite. Authenticated endpoints let the plugin fetch active campaigns, ask whether a player should be prompted, record delivery, submit a response, and drain reprompt work.

The Java plugin uses an asynchronous HTTP client so network waits stay away from the Minecraft main thread. A poll service caches campaigns, schedules prompts, handles joins, applies cooldowns, and sends callbacks back to the game thread only when needed. The vote command and its aliases are registered through the plugin lifecycle. Spanish messages keep the interaction consistent with the rest of the server.

The important contract is not simply that both sides have a poll model. Palanctral remains the source of truth for whether a player was prompted or voted, while the plugin owns presentation and thread-safe interaction with the game.

## How AI was used

I split the work across the API schema, Java client, poll service, command registration, lifecycle wiring, and tests. Agents implemented those bounded pieces. I set the cross-system contract, required asynchronous network access, reviewed the player-facing behavior, and kept the final production claim behind a real-player test.

## Verification

Focused tests cover campaign and reprompt behavior. The local plugin harness confirms that the vote command is registered and that the plugin can exercise the response path. The wider recorded build discovered 217 plugin tests, with 199 passed, 18 skipped, and 0 failed. Those numbers describe the full plugin suite, not polling tests alone.

## Current limitations

The complete production sequence, from staff campaign creation through live player prompts and final results, has not been verified with real players. Failure handling across a long Palanctral outage and campaign changes during an active lobby needs more runtime testing. The current interface is intentionally chat-based and focused on a small, auditable flow.