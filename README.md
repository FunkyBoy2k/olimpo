# Olimpo

**Una base de operaciones personal al estilo Jarvis o TARS: un agente central, Hermes, que trabaja contigo y controla la casa.**

Olimpo junta en un solo sistema el trabajo (atención de tickets de soporte de software, código y despliegues) y el hogar (voz, cámara, luces, consolas y música). Cada parte lleva el nombre de un dios griego. Hermes coordina y decide a quién delegar, y todo lo crítico pasa por tu aprobación.

> Estado: en construcción. Hermes ya clasifica tickets y delega código; la domótica se arma por fases. Ver [la hoja de ruta](docs/fases.md).

## El panteón

| Dios | Componente | Rol | Capa |
| --- | --- | --- | --- |
| **Hermes** | Hermes Agent | Coordina todo, clasifica tickets (N1, N2, N3, especial) y delega | Atlas |
| **Hefesto** | Claude Code | Las manos: programa en los repositorios | Nube |
| **Atlas** | Raspberry Pi 4 + Home Assistant + Mosquitto | El cuerpo: carga con la casa, el bus MQTT y el MCP | Siempre encendida |
| **Mnemósine** | Obsidian | La memoria: reglas, casos resueltos y rutinas | Atlas |
| **Prometeo** | PC con Gemma (Ollama), Frigate y Whisper | El fuego: piensa en local y se prende por Wake-on-LAN | Bajo demanda |
| **Argos** | Cámara Tapo C260 + Frigate | Los ojos: detecta personas y reconoce caras | Casa |
| **Eco** | Echo Dot 5 rooteado | Boca y oídos: satélite de voz de Home Assistant | Casa |
| **Nike** | PS5, Switch 2 y PC | Modo gaming | Casa |
| **Dionisio** | Spotify y Apple Music | La música | Casa |

Claude es el cerebro de conversación y Claude Duet se encarga de los avisos proactivos.

## Arquitectura

```mermaid
flowchart LR
  NUBE[Nube<br/>Claude · Duet · Hefesto · GitHub · Despliegues · WhatsApp]
  ATLAS[Atlas · siempre encendida<br/>Hermes · Home Assistant · Mosquitto · Mnemósine]
  PROM[Prometeo · bajo demanda<br/>Gemma · Frigate · Whisper + Piper]
  CASA[Casa · red IoT separada<br/>Eco · Argos · pantalla · Xiaomi · Nike · Dionisio]
  NUBE <-- MCP y API --> ATLAS
  ATLAS <-- Wake-on-LAN y MQTT --> PROM
  ATLAS <-- MQTT, ESPHome, integraciones --> CASA
```

El detalle completo está en [docs/arquitectura.md](docs/arquitectura.md). El [diagrama interactivo](docs/diagrama/index.html) se puede ampliar, mover y explorar nodo por nodo. Para verlo, descárgalo y ábrelo en el navegador, o publícalo con GitHub Pages.

## Principios

1. **Atlas siempre encendido, Prometeo bajo demanda.** Si la PC está apagada, la casa sigue funcionando.
2. **Un solo bus:** todo se comunica por MQTT.
3. **Una sola puerta para la IA:** el MCP de Home Assistant y el MCP del ERP.
4. **Una sola memoria:** Mnemósine.
5. **Permisos en dos niveles:** lo rutinario se hace solo. Lo crítico (commits, producción, apagar la PC, desactivar la cámara) se aprueba por WhatsApp.
6. **Red IoT separada** para Eco, Argos y los aparatos de la casa.
7. **Acceso remoto por Tailscale**, sin abrir puertos.

## Documentación

| Documento | Contenido |
| --- | --- |
| [Arquitectura](docs/arquitectura.md) | Capas, conexiones y flujos de ticket y de voz |
| [Lista de materiales](docs/materiales.md) | El hardware que ya existe y lo recomendado para completarlo |
| [Conexiones](docs/conexiones.md) | Quién habla con quién, por dónde y para qué |
| [Hoja de ruta](docs/fases.md) | Fases de la 0 a la 5, con sus tareas |
| [Eco: rootear el Echo Dot 5](docs/eco-echo-dot-5.md) | Soldadura en J9, fastboot y flasheo |
| [Personalidad estilo TARS](docs/soul-parametros.md) | Parámetros de humor y honestidad para el SOUL.md |

## Estructura

```
olimpo/
├── README.md
├── LICENSE
└── docs/
    ├── arquitectura.md
    ├── materiales.md
    ├── conexiones.md
    ├── fases.md
    ├── eco-echo-dot-5.md
    ├── soul-parametros.md
    └── diagrama/
        └── index.html
```

## Proyectos relacionados

- [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist): convierte el Echo Dot en un satélite de voz de Home Assistant.
- [awesome-jarvis](https://github.com/csells/awesome-jarvis): recursos para construir un J.A.R.V.I.S. real.
- [Jarvis-AIO](https://community.home-assistant.io/t/jarvis-aio/1027117): un mayordomo de IA para Home Assistant.

## Licencia

[MIT](LICENSE)
