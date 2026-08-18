# Voice Assistant System

<cite>
**Referenced Files in This Document**
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [related_projects.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md)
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
10. [Appendices](#appendices)

## Introduction
This document explains the complete voice assistant pipeline on the Tab5 device, from local wake-word detection to speech playback. It covers:
- Local wake-word detection using okay_nabu with TensorFlow Lite Micro
- Speech-to-text via Wyoming Whisper in Home Assistant
- Intent routing through the standard Home Assistant conversation agent or an optional vromvrom-engine for Discussion mode
- Text-to-speech synthesis via Wyoming Piper (or cloud TTS in Discussion mode)
- Audio playback through the ES8388 DAC and built-in speaker
- Pipeline state visualization via microphone icon color coding
- Two operational modes: standard Home Assistant agent and Discussion LLM mode
- Configuration for audio hardware, network settings, and optional engine integration
- Privacy considerations, performance optimization for embedded deployment, and troubleshooting
- Interrupt mechanism for stopping responses and a secondary wake word “Stop” for roller shutter control

## Project Structure
The voice system spans firmware configuration, scripts, and documentation:
- Firmware configuration defines I2S audio capture, wake-word models, voice assistant callbacks, media player format, and boot sequencing
- Scripts implement interruption, mode switching, and UI synchronization
- Documentation describes the end-to-end pipeline, hardware interfaces, and operational modes

```mermaid
graph TB
subgraph "Device (ESP32-P4)"
MW["microWakeWord<br/>okay_nabu + Stop"]
VA["Voice Assistant<br/>ESPHome component"]
MP["Media Player<br/>I2S speaker"]
MIC["Microphone<br/>ES7210 over I2S"]
DAC["DAC<br/>ES8388"]
end
subgraph "Home Assistant"
STT["Wyoming Whisper<br/>STT"]
AGENT["Conversation Agent<br/>HA or vromvrom-engine"]
TTS["Wyoming Piper / Cloud TTS"]
end
MIC --> MW
MW --> VA
VA --> STT
STT --> AGENT
AGENT --> TTS
TTS --> MP
MP --> DAC
```

**Diagram sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

**Section sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Core Components
- Wake-word detection: microWakeWord runs locally with okay_nabu; a second internal model “Stop” is conditionally armed during roller shutter movement
- Audio capture: ES7210 ADC at 16 kHz, 16-bit mono over I2S; gain staged in analog to avoid digital clipping
- Voice Assistant: ESPHome component streams captured audio to HA, updates UI via callbacks, and manages media playback
- Media Player: I2S speaker with announcement pipeline configured for FLAC at 24 kHz mono to match TTS engines
- Playback: ES8388 DAC drives amplifier and speaker; boot sequence avoids pops by enabling amp after I2S clock stability
- Mode selection: UI toggle switches between Home Assistant agent and Discussion LLM mode via a select entity

**Section sources**
- [tab5-hardware.yaml:176-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L220)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

## Architecture Overview
The pipeline proceeds as follows:
1. Device continuously listens for okay_nabu wake word locally
2. On detection, ESPHome starts the voice assistant session and streams audio to Home Assistant
3. Home Assistant performs STT with Wyoming Whisper
4. Intent is processed by either the standard HA conversation agent or vromvrom-engine (Discussion mode)
5. TTS is synthesized locally with Wyoming Piper or via cloud TTS in Discussion mode
6. Audio stream is sent back to the device and played through ES8388 DAC

```mermaid
sequenceDiagram
participant User as "User"
participant Device as "Tab5 (ESP32-P4)"
participant MW as "microWakeWord"
participant VA as "Voice Assistant"
participant HA as "Home Assistant"
participant STT as "Wyoming Whisper"
participant Agent as "Conversation Agent"
participant TTS as "Piper / Cloud TTS"
participant Speaker as "ES8388 DAC"
User->>MW : Speak wake phrase
MW-->>VA : Wake detected
VA->>HA : Start session + stream audio
HA->>STT : Transcribe audio
STT-->>Agent : Text intent
Agent-->>TTS : Generate response
TTS-->>HA : Audio stream
HA-->>Speaker : Stream playback
Speaker-->>User : Response audio
```

**Diagram sources**
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Detailed Component Analysis

### Wake-Word Detection (okay_nabu and Stop)
- The device runs microWakeWord with two models:
  - Primary: okay_nabu for general wake-up
  - Secondary: Stop, internal model, armed only while roller shutter moves
- When Stop is detected during shutter movement, it triggers a local stop script and HA service without round-trip latency
- During alarm ringing, any wake word stops the alarm immediately
- Resource usage is modest (~5–8% CPU on ESP32-P4), leaving headroom for LVGL, I2S, and Wi-Fi

```mermaid
flowchart TD
Start(["Wake Word Detected"]) --> CheckAlarm{"Alarm Ringing?"}
CheckAlarm --> |Yes| StopAlarm["Stop Alarm Script"]
CheckAlarm --> |No| CheckStop{"Is 'Stop'?"}
CheckStop --> |Yes| CheckShutter{"Shutter Moving?"}
CheckShutter --> |Yes| StopShutter["Local Stop + HA Service"]
CheckShutter --> |No| CheckInterrupt{"Pipeline Responding?"}
CheckStop --> |No| CheckInterrupt
CheckInterrupt --> |Yes| Interrupt["Interrupt + Re-listen"]
CheckInterrupt --> |No| StartVA["Start Voice Assistant"]
```

**Diagram sources**
- [tab5-hardware.yaml:303-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L303-L393)
- [tab5-scripts.yaml:205-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L231)

**Section sources**
- [tab5-hardware.yaml:290-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L393)
- [tab5-scripts.yaml:205-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L231)
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)

### Audio Capture and Gain Staging
- Microphone: ES7210 ADC, 16 kHz, 16-bit mono, I2S interface
- Gain staging prioritizes analog gain (mic_gain: 30 dB) over digital gain_factor (kept at 1) to avoid clipping and preserve SNR
- Noise suppression level set to 0 to avoid distorting natural speech expected by Whisper
- Once wake word fires, audio streams over Wi-Fi to HA’s voice pipeline

```mermaid
flowchart TD
Mic["ES7210 ADC<br/>16kHz/16bit Mono"] --> Preamp["Analog Gain<br/>mic_gain: 30dB"]
Preamp --> Codec["ADC Conversion"]
Codec --> Stream["Stream to HA<br/>via Voice Assistant"]
Note["Digital gain_factor kept at 1<br/>to avoid clipping and noise amplification"]
```

**Diagram sources**
- [tab5-hardware.yaml:176-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L198)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

**Section sources**
- [tab5-hardware.yaml:176-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L198)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

### Voice Assistant Callbacks and State Visualization
- ESPHome voice_assistant component emits callbacks:
  - on_listening: green icon (“listening”)
  - on_stt_end: orange icon (“processing”)
  - on_tts_start: blue icon (“speaking”)
  - on_end: grey icon (“idle”)
  - on_error: red icon (“error”), then returns to grey
- These callbacks directly update LVGL UI elements to reflect pipeline state

```mermaid
stateDiagram-v2
[*] --> Idle : "Grey"
Idle --> Listening : "Green"
Listening --> Processing : "Orange"
Processing --> Speaking : "Blue"
Speaking --> Idle : "Grey"
Processing --> Error : "Red"
Error --> Idle : "Grey"
```

**Diagram sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

**Section sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

### TTS Playback via ES8388 DAC
- Media player announcement pipeline declares preferred format: FLAC, 24 kHz, mono
- Format choice matches TTS engines: local Piper (22.05 kHz upsampled) and cloud TTS (native 24 kHz)
- Boot sequence ensures amplifier enable occurs after backlight and volume setup to prevent pops
- Buffer duration set to 500 ms to mitigate network hiccups during streaming TTS

```mermaid
flowchart TD
TTS["TTS Engine<br/>Piper / Cloud"] --> Stream["HTTP Stream<br/>FLAC 24kHz Mono"]
Stream --> MP["Media Player<br/>ESPHome speaker"]
MP --> DAC["ES8388 DAC"]
DAC --> Amp["Amplifier Enable<br/>After I2S Clock Stable"]
Amp --> Speaker["Built-in Speaker"]
```

**Diagram sources**
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

**Section sources**
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

### Operational Modes: Standard vs Discussion
- Standard Home Assistant mode: uses HA’s conversation agent for deterministic commands and device control
- Discussion mode: routes to vromvrom-engine for LLM-powered conversations, fast chat path, and optional specialists
- Mode selection stored in conversation_mode global and reflected in a Home Assistant select entity
- UI toggle updates icons and highlights active mode

```mermaid
flowchart TD
ModeSelect["Mode Toggle<br/>conversation_mode"] --> |false| HA["Standard HA Agent"]
ModeSelect --> |true| Engine["vromvrom-engine<br/>Discussion LLM"]
HA --> TTS["Piper / Cloud TTS"]
Engine --> TTS
TTS --> Playback["ES8388 DAC Playback"]
```

**Diagram sources**
- [tab5-scripts.yaml:972-997](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L997)
- [related_projects.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md#L7-L19)
- [voice_assistant.md:102-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L112)

**Section sources**
- [tab5-scripts.yaml:972-997](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L972-L997)
- [related_projects.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md#L7-L19)
- [voice_assistant.md:102-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L112)

### Interrupt Mechanism and Barge-In
- Tap-to-interrupt: stops satellite, aborts current session, and immediately restarts listening
- During pipeline responding phase, microphone belongs to the pipeline; voice “stop” cannot work, but tap can
- Scripts coordinate stopping both local and HA-side sessions and media players

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Mic Icon"
participant Scripts as "Interrupt Scripts"
participant VA as "Voice Assistant"
participant HA as "Home Assistant"
User->>UI : Tap mic during TTS
UI->>Scripts : tab5_vocal_interrupt_and_listen
Scripts->>VA : voice_assistant.stop
Scripts->>HA : assist_satellite.stop
Scripts->>HA : media_player.media_stop
Scripts->>VA : voice_assistant.start (re-listen)
```

**Diagram sources**
- [tab5-scripts.yaml:266-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L266-L302)
- [voice_assistant.md:37-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L37-L40)

**Section sources**
- [tab5-scripts.yaml:266-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L266-L302)
- [voice_assistant.md:37-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L37-L40)

## Dependency Analysis
Key dependencies and relationships:
- microWakeWord depends on microphone and PSRAM for stack allocation
- Voice Assistant depends on microphone, media player, and microWakeWord
- Media Player depends on speaker and announcement pipeline format matching TTS engines
- Scripts depend on globals and HA services for mode switching and interruption
- Hardware components (ES7210, ES8388) are configured via ESPHome platforms

```mermaid
graph LR
MW["microWakeWord"] --> MIC["Microphone"]
MW --> PSRAM["PSRAM"]
VA["Voice Assistant"] --> MIC
VA --> MP["Media Player"]
VA --> MW
MP --> SPK["Speaker"]
SPK --> DAC["ES8388"]
Scripts["Scripts"] --> VA
Scripts --> HA["Home Assistant Services"]
```

**Diagram sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [tab5-scripts.yaml:266-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L266-L302)

**Section sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [tab5-scripts.yaml:266-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L266-L302)

## Performance Considerations
- Wake-word model consumes ~5–8% CPU on ESP32-P4 at 400 MHz, leaving ample headroom for LVGL, I2S, and Wi-Fi
- Analog gain staging improves SNR and avoids digital clipping that harms Whisper transcription
- Media player buffer duration set to 500 ms to absorb network jitter during streaming TTS
- Traffic pacing delays prevent large payload pushes from colliding with active audio DMA
- PSRAM used for SDIO buffers and LVGL framebuffer to maintain smooth UI and stable OTA

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No audio output or pop on boot: ensure amplifier enable occurs after I2S clock stability and media player volume is set
- Poor transcription quality: verify analog gain is set appropriately and digital gain_factor remains at 1; adjust noise suppression only if necessary
- Interruption not working: confirm interrupt scripts are triggered and HA services are reachable
- Mode switching ineffective: check select entity mapping and UI button bindings
- Network-related audio gaps: increase buffer duration or improve Wi-Fi stability; avoid simultaneous large data transfers during TTS playback

**Section sources**
- [hardware.md:58-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L58-L68)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)

## Conclusion
The Tab5 voice assistant integrates local wake-word detection, efficient audio capture, and flexible intent routing to deliver responsive, privacy-preserving interactions. With clear state visualization, robust interrupt handling, and configurable operational modes, it supports both deterministic home automation and open-ended conversations. Proper gain staging, buffering, and boot sequencing ensure reliable performance on embedded hardware.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Summary
- Audio hardware: ES7210 ADC (mic), ES8388 DAC (speaker), I2S pins configured
- Network: ESP32-C6 co-processor handles Wi-Fi/BLE via esp32_hosted
- Optional engine: vromvrom-engine for Discussion mode, selected via UI toggle
- Privacy: All wake-word detection and idle listening occur on-device; audio streamed only when needed

**Section sources**
- [tab5-hardware.yaml:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L23-L35)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [related_projects.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/related_projects.md#L7-L19)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)