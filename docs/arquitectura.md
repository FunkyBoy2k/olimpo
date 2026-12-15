# Arquitectura

Olimpo está dividido en cuatro capas según cuándo tiene que estar encendida cada cosa. Atlas, en la Raspberry, nunca se apaga. Prometeo, la PC, se prende solo cuando hace falta. Así la casa sigue funcionando aunque la PC esté apagada.

```mermaid
flowchart TB
  subgraph NUBE[Nube]
    CL[Claude<br/>conversación]
    DU[Claude Duet<br/>avisos proactivos]
    HE5[Hefesto<br/>Claude Code]
    GH[GitHub]
    OD[Odoo.sh]
    WA[WhatsApp<br/>aprobaciones]
  end
  subgraph ATLAS[Atlas · Raspberry Pi 4 · siempre encendida]
    HER((Hermes))
    HA[Home Assistant]
    MQ[Mosquitto MQTT]
    MN[Mnemósine<br/>Obsidian]
    PH[Pi-hole + Tailscale]
  end
  subgraph PROMETEO[Prometeo · PC bajo demanda]
    GE[Gemma · Ollama]
    FR[Frigate]
    VZ[Whisper + Piper]
  end
  subgraph CASA[Casa · red IoT separada]
    ECO[Eco · Echo Dot 5]
    ARG[Argos · Tapo C260]
    PA[Pantalla 4,3]
    XI[Xiaomi y focos]
    NI[Nike · PS5, Switch 2]
    DI[Dionisio · música]
    AR[Arduino]
  end
  HER -- Ollama :11434 --> GE
  HER -- puente --> HE5 --> GH --> OD
  HER <-- debate y OK --> WA
  HER <-- contexto --> MN
  HER -- estado --> MQ
  HER -- MCP --> OD
  HA <--> MQ
  HA -- agente --> CL
  DU -- MCP --> HA
  HA -- Wake-on-LAN --> GE
  ARG -- RTSP --> FR -- detecciones --> MQ
  ECO -- voz :26053 --> HA
  HA <--> VZ
  MQ -- ESPHome --> PA
  HA --> XI
  HA --> NI
  HA --> DI
  AR -- serial --> PH
```

El [diagrama interactivo](diagrama/index.html) muestra lo mismo con detalle por nodo.

## Flujo de un ticket

1. Entra un ticket y Hermes lo recibe en Atlas.
2. Si necesita pensar, prende Prometeo por Wake-on-LAN y consulta a Gemma.
3. Si Nike está activo (estás jugando), deja el ticket en cola, salvo que sea urgente; en ese caso va directo a Claude.
4. Si hay que programar, se lo pasa a Hefesto.
5. Antes de cualquier commit, Hermes lo debate contigo por WhatsApp. Producción solo con tu aprobación.
6. El caso resuelto se guarda en Mnemósine.

## Flujo de voz

1. Le hablas a Eco.
2. Atlas pasa el audio a Whisper, que lo convierte en texto.
3. Claude responde con la personalidad del SOUL.md y actúa por el MCP de Home Assistant.
4. Piper convierte la respuesta en voz y Eco la reproduce.
