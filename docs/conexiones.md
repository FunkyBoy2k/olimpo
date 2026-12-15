# Conexiones

| Origen | Destino | Vía | Para qué |
| --- | --- | --- | --- |
| Hermes | Prometeo (Gemma) | Ollama, puerto 11434; el cortafuegos solo deja pasar a la Raspberry | Clasificar tickets rutinarios |
| Hermes | Hefesto (Claude Code) | Puente | Delegar el trabajo de código |
| Hefesto | GitHub | Commits, solo con tu aprobación | Versionar cambios |
| GitHub | Odoo.sh | Build | Staging automático; producción solo con tu OK |
| Hermes | WhatsApp | Mensajes, solo con tu número | Debatir y aprobar |
| Hermes | Mnemósine (Obsidian) | Archivos del vault e índice | Contexto y casos parecidos |
| Hermes | Mosquitto | MQTT, tema `hermes/estado` | Publicar libre, pensando, urgente o resuelto |
| Hermes | Odoo | MCP de Odoo | Consultar datos de clientes |
| Atlas (Home Assistant) | Mosquitto | MQTT | Bus único de la casa |
| Atlas | Claude | Integración de Anthropic | Agente de conversación con la personalidad de SOUL.md |
| Claude Duet | Atlas | MCP de Home Assistant | Avisos proactivos y acciones |
| Atlas | Prometeo | Wake-on-LAN | Prender la PC cuando hace falta |
| Atlas | Prometeo y Raspberry | Glances | CPU, GPU, RAM, temperaturas y modo |
| Argos (Tapo) | Frigate | RTSP | Video en vivo |
| Frigate | Mosquitto | MQTT | Detecciones y caras |
| Frigate | Claude | LLM Vision | Describir lo que ve |
| Eco | Atlas | Satélite de voz, puerto 26053 | Escuchar y hablar |
| Atlas | Whisper + Piper | Wyoming | Voz a texto y texto a voz |
| Atlas | Pantalla 4,3" | ESPHome | Monitor y cara de Hermes |
| Atlas | Xiaomi | Integración Xiaomi Home | Bombilla, ventilador, báscula, sensores |
| Atlas | Nike | PSN, PS5-MQTT, Nintendo | Estado y modo gaming |
| Atlas | Dionisio | Spotify, Apple Music | Música |
| Arduino | Raspberry | Serial `/dev/ttyUSB0`, API Flask puerto 5000 | Lecturas a PostgreSQL y a silverx_iot |
| Tú (fuera de casa) | Raspberry y PC | Tailscale | Usar Olimpo desde la oficina o el celular |
