# Roadmap

## Phase 0: no purchases needed

- [ ] Prometheus Wake-on-LAN from Atlas
- [ ] Mosquitto as a Home Assistant add-on
- [ ] Hermes publishes its status over MQTT
- [ ] Glances on Prometheus and on the Raspberry Pi
- [ ] Script that reports Prometheus's mode: AI or gaming
- [ ] Anthropic integration in Home Assistant, with the SOUL.md personality
- [ ] TARS-style parameters in SOUL.md: humor and honesty from 0 to 100, adjustable by voice or WhatsApp
- [ ] Home Assistant MCP for Claude Code and Claude Duet
- [ ] Nike: PSN, PS5-MQTT and Nintendo integrations, with the gaming mode scene
- [ ] Dionysus: Spotify and Apple Music
- [ ] Turn off Tapo app notifications
- [ ] Tailscale on the laptop and the PC
- [ ] Ubuntu laptop: dependencies, clone echo-dot-assist and build TWRP

## Phase 1: Echo

See [eco-echo-dot-5.md](eco-echo-dot-5.md). Whisper and Piper on Prometheus or on Home Assistant Cloud.

## Phase 2: Argus

1. Frigate on Prometheus with the Tapo RTSP stream.
2. Face recognition with photos of you.
3. Frigate to Atlas over MQTT and LLM Vision.
4. Alert only if there's a stranger and you're not home.

## Phase 3: Hermes's face

Waveshare 4.3" display with ESPHome. It has two views: the resource monitor and animated eyes that follow Hermes's status.

## Phase 4: sensors

mmWave presence, door, energy-monitoring plugs, temperature and humidity, infrared and the pending Arduino sensors.

## Phase 5: unified Olimpo

- Ask Hermes about tickets by voice and approve them.
- Hermes wakes Prometheus when a ticket comes in and shuts it down when done; if Nike is active, it queues the ticket.
- Claude Duet with proactive notifications and a morning briefing.
- Mnemosyne as the memory for everything.
