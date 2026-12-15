# Architecture

Olimpo is split into four layers based on when each part needs to be running. Atlas, on the Raspberry Pi, never shuts down. Prometheus, the PC, only powers on when needed. That way the house keeps working even when the PC is off.

```mermaid
flowchart TB
  subgraph CLOUD[Cloud]
    CL[Claude<br/>conversation]
    DU[Claude Duet<br/>proactive notifications]
    HE5[Hephaestus<br/>Claude Code]
    GH[GitHub]
    OD[Odoo.sh]
    WA[WhatsApp<br/>approvals]
  end
  subgraph ATLAS[Atlas · Raspberry Pi 4 · always on]
    HER((Hermes))
    HA[Home Assistant]
    MQ[Mosquitto MQTT]
    MN[Mnemosyne<br/>Obsidian]
    PH[Pi-hole + Tailscale]
  end
  subgraph PROMETHEUS[Prometheus · PC on demand]
    GE[Gemma · Ollama]
    FR[Frigate]
    VZ[Whisper + Piper]
  end
  subgraph HOME[Home · isolated IoT network]
    ECO[Echo · Echo Dot 5]
    ARG[Argus · Tapo C260]
    PA[4.3" display]
    XI[Xiaomi and bulbs]
    NI[Nike · PS5, Switch 2]
    DI[Dionysus · music]
    AR[Arduino]
  end
  HER -- Ollama :11434 --> GE
  HER -- bridge --> HE5 --> GH --> OD
  HER <-- debate and OK --> WA
  HER <-- context --> MN
  HER -- status --> MQ
  HER -- MCP --> OD
  HA <--> MQ
  HA -- agent --> CL
  DU -- MCP --> HA
  HA -- Wake-on-LAN --> GE
  ARG -- RTSP --> FR -- detections --> MQ
  ECO -- voice :26053 --> HA
  HA <--> VZ
  MQ -- ESPHome --> PA
  HA --> XI
  HA --> NI
  HA --> DI
  AR -- serial --> PH
```

The [interactive diagram](diagram/index.html) shows the same thing with per-node detail.

## Ticket flow

1. A ticket comes in and Hermes receives it on Atlas.
2. If it needs to think, it wakes Prometheus via Wake-on-LAN and asks Gemma.
3. If Nike is active (you're gaming), it queues the ticket unless it's urgent; in that case it goes straight to Claude.
4. If code needs to be written, it hands it to Hephaestus.
5. Before any commit, Hermes debates it with you over WhatsApp. Production only with your approval.
6. The solved case is stored in Mnemosyne.

## Voice flow

1. You talk to Echo.
2. Atlas passes the audio to Whisper, which turns it into text.
3. Claude answers with the SOUL.md personality and acts through the Home Assistant MCP.
4. Piper turns the answer into speech and Echo plays it.
