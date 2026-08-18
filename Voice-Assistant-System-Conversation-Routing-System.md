# Conversation Routing System

<cite>
**Referenced Files in This Document**
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [related_projects.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains the conversation routing system that turns transcribed speech into actionable commands on a Tab5 device integrated with Home Assistant. It covers two operational modes:
- Standard Home Assistant agent mode for deterministic commands (e.g., “turn on living room lights”)
- Discussion mode for LLM-powered conversations via vromvrom-engine integration

It details intent parsing, command validation, response generation, integration points with Home Assistant’s conversation pipeline, custom skill registration through HA entities, and context management for multi-turn interactions. Configuration aspects include engine selection, prompt behavior, and response formatting considerations. Error handling is covered for unrecognized intents, service unavailability, and recovery strategies.

## Project Structure
The conversation routing spans firmware, UI, and Home Assistant configuration:
- Firmware captures audio, manages wake-word detection, and drives the ESPHome voice assistant component
- UI exposes mode selection and visual feedback during the conversation pipeline
- Home Assistant orchestrates STT, conversation agents, and TTS; it can route to either the standard HA agent or a custom agent backed by vromvrom-engine

```mermaid
graph TB
FW["ESPHome Firmware<br/>Voice Assistant + Wake Word"] --> HA["Home Assistant<br/>Voice Pipeline"]
HA --> AgentA["Standard HA Conversation Agent"]
HA --> AgentB["Custom Agent -> vromvrom-engine"]
UI["LVGL UI / Assistant Popup"] --> FW
UI --> HA
FW --> Speaker["ES8388 DAC / Media Player"]
```

**Diagram sources**
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)

**Section sources**
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)

## Core Components
- Voice capture and playback: I2S microphone, ES8388 DAC, media player entity, and ESPHome voice assistant callbacks drive stateful UI feedback
- Mode selection: A global flag and a Home Assistant select entity switch between standard HA agent and Discussion LLM mode
- Conversation routing: The selected agent processes transcribed text, executes commands or conversational responses, and returns audio/text
- UI integration: Assistant popup shows recognized request, written response, images, and status; mic button starts/stops listening and interrupts replies

Key responsibilities:
- Intent parsing: Handled by the active conversation agent (standard HA or vromvrom-engine)
- Command validation: Deterministic matching in HA mode; flexible interpretation in Discussion mode
- Response generation: TTS audio streamed back to the device; optional rich text/image in UI

**Section sources**
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)
- [voice_assistant.md:85-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L111)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)

## Architecture Overview
End-to-end flow from wake word to spoken response:

```mermaid
sequenceDiagram
participant User as "User"
participant FW as "ESPHome Firmware"
participant VA as "Voice Assistant (ESPHome)"
participant HA as "Home Assistant"
participant Agent as "Conversation Agent"
participant Engine as "vromvrom-engine (optional)"
participant TTS as "TTS"
participant SPK as "Speaker (ES8388)"
User->>FW : Wake word detected
FW->>VA : Start capture
VA->>HA : Stream audio
HA->>Agent : Transcribed text
alt Standard HA mode
Agent-->>HA : Executed services / responses
else Discussion mode
Agent->>Engine : Route to LLM path
Engine-->>Agent : Chat response
end
HA->>TTS : Generate speech
TTS-->>SPK : Stream audio
SPK-->>User : Play response
```

**Diagram sources**
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)

## Detailed Component Analysis

### Mode Selection and Routing
- The device maintains a global conversation mode and exposes a Home Assistant select entity to choose between:
  - “preferred” (standard HA agent)
  - “Discussion LLM” (custom agent routed to vromvrom-engine)
- UI buttons update both the local global and the HA entity, ensuring consistent state across firmware and server

```mermaid
flowchart TD
Start(["Mode change"]) --> SetGlobal["Set conversation_mode global"]
SetGlobal --> CallSelect["Call select.select_option(entity, option)"]
CallSelect --> UpdateUI["Update mode icon and button highlights"]
UpdateUI --> End(["Routing decided"])
```

**Diagram sources**
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)

**Section sources**
- [voice_assistant.md:102-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L111)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)

### Intent Parsing and Command Validation
- Standard HA mode: Uses the built-in conversation agent to parse intents and execute Home Assistant services deterministically
- Discussion mode: Routes to vromvrom-engine which provides fast paths for short home commands and light LLM chat suitable for TTS; specialist routes may be used when needed

Behavioral notes:
- Short automation phrases are matched locally/deterministically in Discussion mode for speed
- Multi-turn conversations are supported when the HA agent keeps the session open

**Section sources**
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)
- [related_projects.md:7-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md#L7-L17)

### Response Generation and UI Feedback
- The ESPHome voice assistant triggers callbacks at key stages (listening, STT end, TTS start, end, error), updating the assistant popup and status label
- The assistant popup displays:
  - Recognized request (STT output)
  - Written response (text and optional image)
  - Status messages reflecting current pipeline stage
- TTS audio is streamed to the media player and played through the ES8388 DAC

```mermaid
sequenceDiagram
participant VA as "Voice Assistant"
participant UI as "Assistant Popup"
participant HA as "Home Assistant"
participant TTS as "TTS"
participant SPK as "Speaker"
VA->>UI : on_listening -> set status color
VA->>UI : on_stt_end -> show recognized request
HA->>TTS : generate speech
TTS-->>SPK : stream audio
VA->>UI : on_tts_start -> set speaking color
VA->>UI : on_end/on_error -> reset state
```

**Diagram sources**
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)

**Section sources**
- [voice_assistant.md:85-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L111)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)

### Context Management for Multi-Turn Conversations
- In Discussion mode, the HA agent can maintain an open session to support multi-turn dialogue
- The vromvrom-engine orchestrator supports hybrid memory and RAG for context-aware responses
- UI remains responsive during conversation; interruptions are handled via tap-to-stop and re-listen

**Section sources**
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)
- [related_projects.md:7-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md#L7-L17)

### Custom Skill Registration and Integration Points
- The select entity `select.m5stack_tab5_home_assistant_hmi_assistant` acts as the integration point to switch pipelines
- Scripts call Home Assistant services to change the selected option, synchronizing firmware globals and UI
- The assistant popup integrates with scripts to toggle listening and interrupt ongoing responses

**Section sources**
- [voice_assistant.md:102-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L111)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)

### Configuration Notes
- Audio format and sample rate are configured in the media player announcement pipeline to match TTS engines
- Wake-word models and noise suppression levels are set in the hardware configuration
- Mode selection is exposed via a UI toggle and mirrored to a Home Assistant select entity

**Section sources**
- [voice_assistant.md:71-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L71-L82)
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)

## Dependency Analysis
The conversation routing depends on coordinated components:
- Firmware relies on ESPHome voice assistant callbacks and media player
- UI depends on scripts to update state and visuals
- Home Assistant coordinates STT, agent selection, and TTS; optionally delegates to vromvrom-engine

```mermaid
graph LR
FW["ESPHome Firmware"] --> |callbacks| UI["Assistant Popup"]
FW --> |stream| HA["Home Assistant"]
UI --> |scripts| HA
HA --> |agent| AgentA["Standard HA Agent"]
HA --> |agent| AgentB["vromvrom-engine"]
HA --> |TTS| SPK["Speaker"]
```

**Diagram sources**
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)

**Section sources**
- [tab5-hardware.yaml:329-352](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L329-L352)
- [assistant_popup.yaml:304-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L304-L350)
- [tab5-scripts.yaml:972-996](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L996)
- [voice_assistant.md:9-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L9-L19)

## Performance Considerations
- Wake-word model runs continuously on-device with modest CPU usage; ensure headroom for LVGL rendering and I2S handling
- TTS streaming uses FLAC at a sample rate aligned with TTS engines to avoid quality loss
- Playback buffer duration should not be reduced to prevent audible gaps due to network hiccups
- Traffic pacing prevents large UI pushes from colliding with active audio streams

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Unrecognized intents: Ensure the correct mode is selected; verify the select entity reflects the intended pipeline
- Service unavailability: Health automations alert when push data stops or API connectivity drops; check primary instance flags and ESPHome API status
- STT/TTS broken: Duplicate entity IDs or provider misconfiguration can break the pipeline; review logs and ensure unique entity IDs and working providers
- Recovery strategies: Re-enable guard automations, confirm push conditions, and manually trigger updates if necessary

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [troubleshooting.md:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L35)

## Conclusion
The conversation routing system combines on-device voice capture with flexible backend routing to deliver both deterministic home control and rich conversational experiences. Mode selection via a simple UI toggle switches between a reliable standard HA agent and a powerful LLM-backed discussion path. Robust UI feedback, careful audio configuration, and health monitoring ensure a responsive and resilient experience. Extending capabilities involves configuring the appropriate agent, tuning audio parameters, and leveraging vromvrom-engine’s orchestration for advanced tasks.