# Hoja de ruta

## Fase 0: sin comprar nada

- [ ] Wake-on-LAN de Prometeo en Atlas
- [ ] Mosquitto como complemento de Home Assistant
- [ ] Hermes publica su estado por MQTT
- [ ] Glances en Prometeo y en la Raspberry
- [ ] Script que reporte el modo de Prometeo: IA o gaming
- [ ] Integración de Anthropic en Home Assistant, con la personalidad del SOUL.md
- [ ] Parámetros estilo TARS en el SOUL.md: humor y honestidad del 0 al 100, ajustables por voz o WhatsApp
- [ ] MCP de Home Assistant para Claude Code y Claude Duet
- [ ] Nike: integraciones de PSN, PS5-MQTT y Nintendo, con la escena de modo gaming
- [ ] Dionisio: Spotify y Apple Music
- [ ] Apagar las notificaciones de la app Tapo
- [ ] Tailscale en la laptop y en la PC
- [ ] Laptop Ubuntu: dependencias, clonar echo-dot-assist y compilar TWRP

## Fase 1: Eco

Ver [eco-echo-dot-5.md](eco-echo-dot-5.md). Whisper y Piper en Prometeo o en la nube de Home Assistant.

## Fase 2: Argos

1. Frigate en Prometeo con el RTSP de la Tapo.
2. Reconocimiento facial con fotos tuyas.
3. Frigate hacia Atlas por MQTT y LLM Vision.
4. Avisar solo si hay un desconocido y no estás en casa.

## Fase 3: la cara de Hermes

Pantalla Waveshare de 4,3" con ESPHome. Tiene dos vistas: el monitor de recursos y los ojos animados según el estado de Hermes.

## Fase 4: sensores

Presencia mmWave, puerta, enchufes con medición, temperatura y humedad, infrarrojo y los sensores Arduino pendientes.

## Fase 5: Olimpo unificado

- Preguntarle a Hermes por voz por los tickets y aprobarlos.
- Hermes prende Prometeo cuando entra un ticket y lo apaga al terminar; si Nike está activo, deja el ticket en cola.
- Claude Duet con avisos proactivos y un resumen de la mañana.
- Mnemósine como memoria de todo.
