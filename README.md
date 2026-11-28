# Local-First Smart Home

> A whole-house automation system that keeps working without the internet and without AI – and an AI assistant on top that reads, diagnoses and proposes, but changes nothing without approval.

*Architecture and practice documentation of a setup I run every day. Configurations stay private; anonymised samples and example workflows will follow.*

![Core](https://img.shields.io/badge/core-Home_Assistant-15202B?style=flat-square&logo=homeassistant&logoColor=white)
![AI](https://img.shields.io/badge/AI-assistive,_via_MCP-15202B?style=flat-square)
![Access](https://img.shields.io/badge/inbound_port_forwarding-none-C8102E?style=flat-square)

<p align="center">
  <img src="docs/architecture.svg" alt="Layered architecture: devices, network, local core, approval gate, AI assistant, interfaces" width="100%">
</p>

## Why

AI makes a smart home far easier to run and to fix. It must never become the single point of failure, and it must never open the house to anyone else. So the design starts from the opposite end: everything critical runs locally, and AI is an optional layer behind a gate.

## Principles

1. **Automations run locally.** Lights, blinds and heating work without AI and without the internet.
2. **AI assists, it does not control.** It reads states, finds faults, explains behaviour and drafts changes.
3. **Read first, switch later.** The AI connection starts read-only; switching is enabled per device only after a test phase.
4. **Allow-list, not block-list.** The AI sees only the entities explicitly exposed to it. Safety-critical devices are never exposed.
5. **Changes need approval.** Automations and configuration change only after review by a person.
6. **No access for third parties.** Separate IoT network segment, no inbound port forwarding, remote access only through a private mesh VPN.

## What the AI assistant does

| Task | Example | Mode |
| --- | --- | --- |
| Diagnose | "Why did the living-room blinds not close at sunset?" – traces the automation, the trigger and the device state | read |
| Explain | Summarises what an automation does, in plain language | read |
| Monitor | Flags devices that went unavailable, odd energy patterns, failed backups | read |
| Propose | Drafts a new automation or a fix as YAML, with the reasoning | proposal |
| Apply | Writes the approved change | only after approval |

## 3D digital twin

<p align="center">
  <img src="docs/digital-twin.svg" alt="Pipeline from floor plan to a live 3D dashboard" width="100%">
</p>

The house is modelled in 3D from measured floor plans and shown as an interactive dashboard: rooms light up with their live state, a tap on a room opens its controls. The scene is exported per floor as glTF and rendered with React and Three.js; live states come from the Home Assistant WebSocket API. The same model drives the wall displays and the phone view. Classic card dashboards stay as a fast fallback.

## Network and operations

- **Segmentation:** IoT devices live in their own network segment; Home Assistant reaches them through one explicit rule.
- **Inventory:** every device is named and has a reserved address – the basis for stable integrations.
- **Remote access:** private mesh VPN only; no port forwarding, no vendor cloud remote access where it can be avoided.
- **Backups:** Home Assistant backups land on the NAS and are copied encrypted offsite.
- **Updates:** monthly, only after a successful backup.

## Delivery

| Phase | Scope | Done when |
| --- | --- | --- |
| 1 · Foundation | Device inventory, reserved addresses, IoT segment, backups | every device named, segmented and backed up |
| 2 · Dashboards | Card dashboards for wall displays and phone | daily use without the vendor apps |
| 3 · AI, read-only | MCP connection with allow-listed entities | the assistant diagnoses a real fault correctly |
| 4 · AI, approved changes | Drafted automations applied after approval | three approved changes in production |
| 5 · 3D twin | Live 3D dashboard of the house | the dashboard shows and switches the main rooms |

## Part of

The home layer of my [personal AI platform](https://github.com/sinanc-builds/personal-ai-platform).

## Licence

MIT for configuration samples.
