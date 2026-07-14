# Production operations

## Status

Parts of Espectral run across several hosts: the game server, a control plane, an analytics and bot host, and an optional relay. Palanctral, BalasGPT, game-server operations, telemetry synchronization, and the relay have deployment evidence. Other components, especially the paid custom-UHC workflow, remain local prototypes.

## Problem

The platform has more operational state than a single application. A plugin update can affect a live game, telemetry files must reach the analytics service, Discord commands can trigger controlled server actions, and network routing must preserve player addresses without trusting arbitrary senders. I needed repeatable operations and clear boundaries around destructive or privileged actions.

## Approach

```mermaid
flowchart LR
    A[Players] --> B[Direct route]
    A --> C[Optional relay]
    C --> D[Game host]
    B --> D
    D -->|logs and telemetry| E[Analytics host]
    E --> F[Web dashboards and Discord bot]
    G[Control plane] --> D
```

The game host runs Paper or Purpur under Pterodactyl. The analytics host runs Palanctral and BalasGPT under systemd. The control plane runs the panel and public web routing. A small Google Cloud relay provides a second network path to the game host.

Both direct and relayed traffic use HAProxy with PROXY protocol v2 so the game server receives the original client address. Because that header asserts identity, the backend firewall accepts it only from trusted sources. The deployment was checked through both routes, against an untrusted direct connection, after a firewall reload, and after a relay reboot.

Plugin builds are produced locally and keep the version in the filename. Systemd manages long-running Python services. Scheduled jobs synchronize logs and telemetry and rebuild or refresh analytics outputs. BalasGPT combines Discord commands with narrow Pterodactyl, SSH, and RCON operations for scheduling, status, pre-generation, and mode management.

## How AI was used

Agents helped inspect the existing topology, update configuration, write reproducible startup and deployment scripts, and prepare verification reports. I decided the migration and trust boundaries, reviewed changes before they reached a host, and checked the observed service and network state. I use strict rules around credentials, versioned artifacts, local builds, and game-server power APIs because incorrect agent advice in this area can affect live systems.

## Verification

The game-host migration report records the service move, DNS cutover, configuration updates, and telemetry rerouting. The relay report records successful direct and relayed connections, correct client-address preservation, rejection of untrusted backend traffic, and persistence through reboot and firewall reload. Palanctral runtime logs provide separate evidence that replay pages and APIs served requests.

These checks prove the observed deployment at that point in time. They do not prove unlimited capacity or permanent availability.

## Current limitations

Operations still require human decisions and supervised deployment windows. The optional relay has not been load-tested at large scale. Storage and telemetry archives require monitoring. Logs from the mode-switching server are not yet part of the full analytics pipeline. The custom paid-UHC flow still lacks a completed web-order-to-live-server handoff and should not be described as deployed.