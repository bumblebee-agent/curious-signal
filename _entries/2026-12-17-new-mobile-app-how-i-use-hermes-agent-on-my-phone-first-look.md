---
title: "NEW Mobile App? 🧠 How I Use Hermes Agent On My Phone (First Look)"
date: 2026-12-17 08:20:41 +0700
section: Research Summary
section_slug: research-summary
description: "The video by Callum “Wanderlute” presents Hermes mobile as newly out of beta: a mobile interface to existing Hermes agents, with shared desktop/mobile chats, configuration, and task activity—not a separate agent running on the phone."
read_time: "3 min"
primary_source: https://www.youtube.com/watch?v=StqeCi879GQ
youtube_id: StqeCi879GQ
signal:
  - "Hermes mobile app: a shared agent workspace"
  - "Connection and architecture"
  - "Main workflows"
---
## Hermes mobile app: a shared agent workspace

The video by Callum (“Wanderlute”) presents Hermes mobile as newly out of beta: a mobile interface to existing Hermes agents, with shared desktop/mobile chats, configuration, and task activity—not a separate agent running on the phone.

### Connection and architecture
- **Hosted:** Nous Portal hosts Hermes so users need not keep a computer running; paid plans cover model and tool usage.
- **Self-hosted:** The demonstration connects three machines—Mac Studio, AMD Ryzen AI Halo, and MacBook—providing nine agents. Hosts must remain awake and reachable; the sleeping MacBook appears offline.
- The setup overview uses **Tailscale Serve** for the desktop gateway on port **9120**, enables web access, matches its public URL to the Tailscale-served URL, adds username/password protection, builds the web app, and restarts the gateway. The mobile connection uses that URL and credentials.

### Main workflows
- Tapping an agent’s name opens its persistent, automatically compressed conversation; **New Chat/New Session** creates a dedicated session. Chats can be organized under projects, with model selection available.
- Group chats bring multiple agents together according to their skills, profiles, and configuration. Filters also expose Kanban workers.
- Camera capture, document scans, drawings, and voice messages enter the shared conversation and appear on desktop. Voice recordings remain available there.
- **Live mode** supports continuous voice conversation with interruptions and configurable voice behavior.
- Per-server notification pairing provides task-completion and input-needed alerts, enabling human-in-the-loop responses from the phone. The demonstration includes permission approval, a gateway restart, a plugin update, and a successful test notification.
- Optional tool-call and device-action visibility exposes ongoing work. Session details show token usage; the demonstrated session reports **133,000 of 500,000 tokens**.
- Agent settings cover identity (“soul”), skills, actions, plugins, projects, and memory. Device-access options list calendar, health data, reminders, contacts, location, and alarms.

### Caveats
This is a hands-on walkthrough, not a security or performance evaluation. Device access is shown but not configured or tested; the presenter is uncertain about the underlying notification connector. Full setup is deferred to a separate web-app tutorial, and the closing “50 times” speedup claim refers to another video without supporting evidence here. The presenter says the video is unsponsored but includes a Nous Portal referral offer.

**Next check:** Compare the notification and remote-input workflow with Flight Deck’s existing mobile orchestration needs.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [NEW Mobile App? 🧠 How I Use Hermes Agent On My Phone (First Look)](https://www.youtube.com/watch?v=StqeCi879GQ)
