# Operational Modes and Features

<cite>
**Referenced Files in This Document**
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [volet_serre_tracking.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document explains the voice assistant’s operational modes and advanced features on the Tab5 device. It covers:
- Standard mode for deterministic Home Assistant commands
- Discussion mode for open-ended conversations with LLM integration
- The interrupt mechanism that allows stopping ongoing responses by saying “Stop” or tapping the microphone
- Secondary wake word functionality for hands-free roller shutter control
- Configuration options for mode switching, feature toggles, and customization
- Performance implications and user experience considerations for each approach

## Project Structure
The voice system spans firmware configuration, scripts, and Home Assistant packages:
- Firmware audio pipeline and wake-word handling are defined in ESPHome YAML files
- Scripts coordinate interruptions, mode selection, and device actions
- Home Assistant packages manage stateful devices like the roller shutter and expose services to the device

```mermaid
graph TB
Device["ESP32-P4 Device"]
HW["tab5-hardware.yaml<br/>Wake words, Voice Assistant, Media Player"]
Scripts["tab5-scripts.yaml<br/>Interruption, Mode Switching, Feedback"]
HA["Home Assistant Packages<br/>volet_serre_tracking.yaml"]
API["tab5-api-logic.yaml<br/>State Sync, Wake Word Enable/Disable"]
Device --> HW
HW --> Scripts
Scripts --> HA
HA --> API
API --> HW
```

**Diagram sources**
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-scripts.yaml:205-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L302)
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)

**Section sources**
- [voice_assistant.md:7-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L20)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-scripts.yaml:205-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L302)
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)

## Core Components
- Wake-word detection runs locally on-device using microWakeWord models. The primary model listens continuously; a secondary “Stop” model is conditionally armed during roller shutter movement.
- Voice Assistant integrates with Home Assistant’s pipeline (STT, conversation agent, TTS). Two modes are supported:
  - Standard Home Assistant mode for deterministic commands
  - Discussion/LLM mode for open-ended conversations routed through a custom engine
- Interruption supports both voice (“Stop”) and tap-to-interrupt while TTS plays.
- Roller shutter control uses a local “Stop” wake word when moving, enabling hands-free stop without network latency.

Key behaviors:
- Wake-word detection can be toggled via a UI switch entity
- Mode selection updates both device globals and Home Assistant select entities
- Visual feedback reflects pipeline states via icon color changes

**Section sources**
- [voice_assistant.md:23-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L41)
- [voice_assistant.md:102-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L112)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-scripts.yaml:232-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L232-L302)
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)

## Architecture Overview
The voice pipeline flows from local wake-word detection through Home Assistant processing back to device playback, with conditional logic for mode and interruption.

```mermaid
sequenceDiagram
participant User as "User"
participant Device as "ESP32-P4"
participant HW as "Voice Assistant (HW)"
participant HA as "Home Assistant"
participant Engine as "Conversation Agent / LLM"
participant Speaker as "Speaker"
User->>Device : Say wake word
Device->>HW : Start capture
HW->>HA : Stream audio (STT)
HA->>Engine : Route based on mode
alt Standard Mode
Engine-->>HA : Deterministic command
else Discussion Mode
Engine-->>HA : Open-ended response
end
HA-->>Device : TTS stream
Device->>Speaker : Play response
User->>Device : Tap mic or say "Stop"
Device->>HW : Interrupt session
HW->>HA : Stop satellite/session
Device->>Device : Restart listening
```

**Diagram sources**
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-scripts.yaml:266-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L266-L302)
- [voice_assistant.md:102-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L112)

## Detailed Component Analysis

### Standard Mode vs Discussion Mode
- Standard Mode uses the default Home Assistant conversation agent for deterministic tasks like controlling devices and querying sensors.
- Discussion Mode routes to a custom pipeline that connects to an LLM engine for conversational interactions.
- Mode is stored in a global boolean and reflected in a Home Assistant select entity. UI buttons update the mode and visual indicators.

Configuration highlights:
- Global variable controls mode routing
- Select entity exposes mode to Home Assistant
- UI updates icons and button highlighting to reflect current mode

**Section sources**
- [voice_assistant.md:102-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L112)
- [tab5-scripts.yaml:972-997](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L997)

### Interrupt Mechanism
Two complementary mechanisms allow users to stop ongoing responses:
- Voice “Stop”: When the secondary wake word model is armed (e.g., during roller shutter movement), detecting “Stop” triggers immediate local action without network round-trip.
- Tap-to-interrupt: While TTS is playing, tapping the microphone icon stops the satellite, aborts the current session, and restarts listening immediately.

Implementation details:
- During pipeline responding phases, the microphone belongs to the pipeline and wake word is inactive; thus, tap-to-interrupt provides reliable barge-in.
- Scripts coordinate stopping local and remote components and re-arm listening.

```mermaid
flowchart TD
Start(["Response Playing"]) --> Detect{"Interrupt Detected?"}
Detect --> |Tap Mic| StopSatellite["Stop Satellite & Session"]
Detect --> |Say 'Stop'| LocalAction["Local Action (if armed)"]
StopSatellite --> RestartListen["Restart Listening"]
LocalAction --> End(["Interaction Resumed"])
RestartListen --> End
```

**Diagram sources**
- [tab5-hardware.yaml:327-384](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L327-L384)
- [tab5-scripts.yaml:266-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L266-L302)
- [voice_assistant.md:33-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L33-L41)

**Section sources**
- [voice_assistant.md:33-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L33-L41)
- [tab5-scripts.yaml:232-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L232-L302)
- [tab5-hardware.yaml:327-384](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L327-L384)

### Secondary Wake Word for Roller Shutter Control
A dedicated “Stop” wake word model is declared alongside the primary wake word but only armed while the roller shutter is moving. This enables hands-free stop with no network latency.

Behavior:
- ARMING: When the shutter moves, a global flag arms the “Stop” model
- DETECTION: If “Stop” is detected while armed, the device executes a local stop script and notifies Home Assistant
- DISARMING: Once movement ends, the model is disarmed

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Armed : "Shutter starts moving"
Armed --> Stopped : "Say 'Stop'"
Armed --> Idle : "Movement ends"
Stopped --> Idle : "Feedback & reset"
```

**Diagram sources**
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-scripts.yaml:205-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L231)

**Section sources**
- [voice_assistant.md:33-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L33-L36)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-scripts.yaml:205-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L231)

### Configuration Options and Customization
- Wake-word detection toggle: A UI switch entity enables or disables continuous wake-word listening
- Mode selection: UI buttons and Home Assistant select entity switch between Standard and Discussion modes
- Audio settings: Microphone gain and noise suppression levels are tuned for optimal transcription quality
- Playback format: Preferred format and sample rate are configured to match TTS engines and minimize bandwidth

Customization points:
- Adjust analog gain before conversion to improve signal-to-noise ratio
- Tune noise suppression level if recognition degrades in noisy environments
- Update preferred playback format when TTS engines change

**Section sources**
- [voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)
- [tab5-hardware.yaml:176-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L221)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)

## Dependency Analysis
The voice system depends on coordinated interactions between firmware, scripts, and Home Assistant:

```mermaid
graph LR
WW["microWakeWord Models"] --> VA["Voice Assistant"]
VA --> HA["Home Assistant Pipeline"]
HA --> Engine["Conversation Agent / LLM"]
Engine --> HA
HA --> MP["Media Player"]
MP --> SPK["Speaker"]
Scripts["Scripts"] --> VA
Scripts --> HA
API["API Logic"] --> WW
API --> Scripts
```

**Diagram sources**
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-scripts.yaml:232-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L232-L302)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)

**Section sources**
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-scripts.yaml:232-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L232-L302)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)

## Performance Considerations
- Wake-word detection consumes approximately 5–8% CPU on the ESP32-P4 at 400 MHz, leaving sufficient headroom for LVGL rendering, I2S handling, and Wi-Fi
- On less powerful hardware (e.g., ESP32-S3), resource constraints would be tighter
- Audio capture uses 16 kHz/16-bit mono, optimized for Whisper-based STT
- Playback format is set to FLAC at 24 kHz to balance quality and bandwidth, matching TTS engines
- Network buffering and DMA padding mitigate audio gaps during streaming

Optimization recommendations:
- Keep analog gain high and digital gain minimal to preserve signal quality
- Use appropriate noise suppression levels based on environment
- Monitor wake-word detection toggle to reduce CPU usage when not needed

**Section sources**
- [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- [voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)

## Troubleshooting Guide
Common issues and resolutions:
- Wake-word not triggering: Ensure wake-word detection is enabled via UI switch and microphone is properly configured
- Poor transcription quality: Verify analog gain settings and consider adjusting noise suppression
- Audio playback gaps: Check network stability and buffer settings; ensure preferred format matches TTS engine
- Roller shutter “Stop” not working: Confirm the secondary wake word model is armed during movement and that the global flag is correctly managed

Diagnostic steps:
- Review pipeline state callbacks for visual feedback consistency
- Test interruption mechanisms with both voice and tap methods
- Validate mode switching between Standard and Discussion modes

**Section sources**
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [tab5-scripts.yaml:232-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L232-L302)

## Conclusion
The Tab5 voice assistant provides flexible operational modes tailored to different use cases:
- Standard mode delivers reliable, deterministic control of Home Assistant devices
- Discussion mode enables natural conversations through LLM integration
- Advanced features like secondary wake words and interrupt mechanisms enhance usability and responsiveness
- Careful configuration of audio settings and performance tuning ensures optimal operation across various environments

By understanding these modes and features, users can customize their voice interaction experience to suit their specific needs while maintaining reliable performance.