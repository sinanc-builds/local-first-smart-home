# Local-first smart home with an AI assistant

> Home automation that keeps working without AI, and an AI assistant that analyses, diagnoses and proposes – but changes nothing without approval.

## Why
AI can make a smart home far easier to run, but it should never become the single point of failure, and it must never open the house to third parties.

## Principles
1. **Automations run locally** – switches, blinds and lights work without the AI and without the internet.
2. **The AI assists, it does not control** – it reads states, finds faults, explains and proposes changes.
3. **Changes need approval** – configuration and automations change only after review.
4. **Safety-critical devices are excluded** – they are never exposed to the AI.
5. **No access for third parties** – no open ports, local network only, keys rotated.

## Architecture
```mermaid
flowchart LR
  D[Relays: lights, blinds] --> HA[Home Assistant, local]
  HA --> A[Automations, local]
  HA <--> M[MCP server: read + propose]
  M <--> AI[AI assistant]
  AI --> P[Change proposal]
  P --> H{Human approval}
  H -- approved --> HA
```

## Roadmap
1. Dashboards and local automations
2. AI diagnostics and change proposals with approval
3. 3D visualisation of the house

## Status
Core setup running; AI assistant in design.

## Licence
MIT for configuration samples.
