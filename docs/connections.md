# Connections

| From | To | Via | Purpose |
| --- | --- | --- | --- |
| Hermes | Prometheus (Gemma) | Ollama, port 11434; the firewall only allows the Raspberry Pi | Triage routine tickets |
| Hermes | Hephaestus (Claude Code) | Bridge | Delegate coding work |
| Hephaestus | GitHub | Commits, only with your approval | Version changes |
| GitHub | Odoo.sh | Build | Automatic staging; production only with your OK |
| Hermes | WhatsApp | Messages, only from your number | Debate and approve |
| Hermes | Mnemosyne (Obsidian) | Vault files and index | Context and similar cases |
| Hermes | Mosquitto | MQTT, topic `hermes/status` | Publish idle, thinking, urgent or solved |
| Hermes | Odoo | Odoo MCP | Query client data |
| Atlas (Home Assistant) | Mosquitto | MQTT | Single home bus |
| Atlas | Claude | Anthropic integration | Conversation agent with the SOUL.md personality |
| Claude Duet | Atlas | Home Assistant MCP | Proactive notifications and actions |
| Atlas | Prometheus | Wake-on-LAN | Power on the PC when needed |
| Atlas | Prometheus and Raspberry Pi | Glances | CPU, GPU, RAM, temperatures and mode |
| Argus (Tapo) | Frigate | RTSP | Live video |
| Frigate | Mosquitto | MQTT | Detections and faces |
| Frigate | Claude | LLM Vision | Describe what it sees |
| Echo | Atlas | Voice satellite, port 26053 | Listen and speak |
| Atlas | Whisper + Piper | Wyoming | Speech to text and text to speech |
| Atlas | 4.3" display | ESPHome | Resource monitor and Hermes's face |
| Atlas | Xiaomi | Xiaomi Home integration | Bulb, fan, scale, sensors |
| Atlas | Nike | PSN, PS5-MQTT, Nintendo | Status and gaming mode |
| Atlas | Dionysus | Spotify, Apple Music | Music |
| Arduino | Raspberry Pi | Serial `/dev/ttyUSB0`, Flask API on port 5000 | Readings to PostgreSQL and silverx_iot |
| You (away from home) | Raspberry Pi and PC | Tailscale | Use Olimpo from the office or your phone |
