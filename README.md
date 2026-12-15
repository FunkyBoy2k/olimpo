# Olimpo

**A personal operations base in the spirit of Jarvis or TARS: a central agent, Hermes, that works alongside you and runs the house.**

Olimpo brings work (software support tickets, code and deployments) and home (voice, camera, lights, consoles and music) into a single system. Every component is named after a Greek god. Hermes coordinates and decides who to delegate to, and anything critical goes through your approval.

> Status: under construction. Hermes already triages tickets and delegates code; home automation is being built in phases. See [the roadmap](docs/roadmap.md).

## The pantheon

| God | Component | Role | Layer |
| --- | --- | --- | --- |
| **Hermes** | Hermes Agent | Coordinates everything, triages tickets (L1, L2, L3, special) and delegates | Atlas |
| **Hephaestus** | Claude Code | The hands: writes code in the repositories | Cloud |
| **Atlas** | Raspberry Pi 4 + Home Assistant + Mosquitto | The body: carries the house, the MQTT bus and the MCP | Always on |
| **Mnemosyne** | Obsidian | The memory: rules, solved cases and routines | Atlas |
| **Prometheus** | PC with Gemma (Ollama), Frigate and Whisper | The fire: thinks locally and wakes up via Wake-on-LAN | On demand |
| **Argus** | Tapo C260 camera + Frigate | The eyes: detects people and recognizes faces | Home |
| **Echo** | Rooted Echo Dot 5 | Mouth and ears: Home Assistant voice satellite | Home |
| **Nike** | PS5, Switch 2 and PC | Gaming mode | Home |
| **Dionysus** | Spotify and Apple Music | The music | Home |

Claude is the conversational brain and Claude Duet handles proactive notifications.

## Architecture

```mermaid
flowchart LR
  CLOUD[Cloud<br/>Claude · Duet · Hephaestus · GitHub · Deployments · WhatsApp]
  ATLAS[Atlas · always on<br/>Hermes · Home Assistant · Mosquitto · Mnemosyne]
  PROM[Prometheus · on demand<br/>Gemma · Frigate · Whisper + Piper]
  HOME[Home · isolated IoT network<br/>Echo · Argus · display · Xiaomi · Nike · Dionysus]
  CLOUD <-- MCP and API --> ATLAS
  ATLAS <-- Wake-on-LAN and MQTT --> PROM
  ATLAS <-- MQTT, ESPHome, integrations --> HOME
```

Full details are in [docs/architecture.md](docs/architecture.md). The [interactive diagram](docs/diagram/index.html) can be zoomed, panned and explored node by node. To view it, download it and open it in a browser, or publish it with GitHub Pages.

## Principles

1. **Atlas always on, Prometheus on demand.** If the PC is off, the house keeps working.
2. **One bus:** everything talks over MQTT.
3. **One door for AI:** the Home Assistant MCP and the ERP MCP.
4. **One memory:** Mnemosyne.
5. **Two-tier permissions:** routine actions run on their own. Critical ones (commits, production, shutting down the PC, disabling the camera) are approved over WhatsApp.
6. **Isolated IoT network** for Echo, Argus and the home devices.
7. **Remote access through Tailscale**, with no open ports.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | Layers, connections, and ticket and voice flows |
| [Bill of materials](docs/bill-of-materials.md) | Existing hardware and what's recommended to complete it |
| [Connections](docs/connections.md) | Who talks to whom, how and why |
| [Roadmap](docs/roadmap.md) | Phases 0 to 5 with their tasks |
| [Echo: rooting the Echo Dot 5](docs/eco-echo-dot-5.md) | Soldering on J9, fastboot and flashing |
| [TARS-style personality](docs/soul-parameters.md) | Humor and honesty parameters for SOUL.md |

## Structure

```
olimpo/
├── README.md
├── LICENSE
└── docs/
    ├── architecture.md
    ├── bill-of-materials.md
    ├── connections.md
    ├── roadmap.md
    ├── eco-echo-dot-5.md
    ├── soul-parameters.md
    └── diagram/
        └── index.html
```

## Related projects

- [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist): turns the Echo Dot into a Home Assistant voice satellite.
- [awesome-jarvis](https://github.com/csells/awesome-jarvis): resources for building a real-life J.A.R.V.I.S.
- [Jarvis-AIO](https://community.home-assistant.io/t/jarvis-aio/1027117): an AI butler for Home Assistant.

## License

[MIT](LICENSE)
