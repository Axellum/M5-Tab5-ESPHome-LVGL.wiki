# Wake Word Detection

<cite>
**Referenced Files in This Document**
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the local wake word detection system on the Tab5 device using ESPHome’s microWakeWord integration with TensorFlow Lite Micro. The “Ok Nabu” model runs continuously on the ESP32-P4, processing I2S microphone frames locally without sending audio to the network until a wake word is detected. A secondary “Stop” model is conditionally armed for low-latency local control (e.g., stopping a roller shutter). The design prioritizes privacy, minimal latency, and low CPU overhead while integrating seamlessly with the Home Assistant voice pipeline.

## Project Structure
The wake word subsystem lives primarily in the hardware configuration package and integrates with scripts and UI components:
- Hardware configuration defines the microphone, speaker, PSRAM, wake word models, and voice assistant callbacks.
- Scripts coordinate interruption, re-listening, and conditional model arming.
- UI components provide push-to-talk and stop actions that tie into the same scripts.
- Documentation describes resource usage, pipeline states, and audio capture parameters.

```mermaid
graph TB
HW["tab5-hardware.yaml<br/>micro_wake_word + voice_assistant"]
SCR["tab5-scripts.yaml<br/>interrupt / arm / disarm"]
UI["assistant_popup.yaml<br/>mic button + stop"]
DOC["voice_assistant.md<br/>pipeline & states"]
CONSOLE["console_sys.yaml<br/>memory bars"]
MEM["tab5_custom.cpp<br/>SRAM/PSRAM metrics"]
UI --> SCR
SCR --> HW
HW --> DOC
HW --> CONSOLE
CONSOLE --> MEM
```

**Diagram sources**
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-scripts.yaml:215-251](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L215-L251)
- [assistant_popup.yaml:317-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L317-L350)
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [console_sys.yaml:63-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L63-L91)
- [tab5_custom.cpp:1964-1990](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L1990)

**Section sources**
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)

## Core Components
- microWakeWord component:
  - Runs the “okay_nabu” model continuously and a “stop” model conditionally.
  - Uses Voice Activity Detection (VAD) to reduce false triggers.
  - Task stack placed in PSRAM to save internal SRAM.
- Voice Assistant integration:
  - Starts streaming only after wake word detection.
  - Callbacks update UI state and manage “Stop” flag for barge-in.
- Audio path:
  - ES7210 ADC at 16 kHz, 16-bit mono via I2S.
  - Analog gain staging before conversion; digital gain kept at 1.
- Memory:
  - PSRAM enabled for SDIO buffers and task stacks.
  - Runtime memory diagnostics exposed in UI.

**Section sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)
- [tab5-hardware.yaml:290-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L302)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)
- [hardware.md:83-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L83-L91)

## Architecture Overview
The system keeps all idle listening local. When “Ok Nabu” is detected, the device streams captured audio to the Home Assistant voice pipeline for STT, intent processing, and TTS. Responses are played back through the ES8388 DAC. A second “Stop” model can be armed temporarily for immediate local actions without network round-trips.

```mermaid
sequenceDiagram
participant Mic as "I2S Mic (ES7210)"
participant MW as "microWakeWord"
participant VA as "voice_assistant"
participant HA as "Home Assistant Pipeline"
participant SPK as "Speaker (ES8388)"
Mic->>MW : Continuous 16kHz frames
MW-->>VA : Wake word detected ("Okay Nabu")
VA->>HA : Start session with audio stream
HA-->>VA : STT + Intent + TTS response
VA->>SPK : Play TTS audio
Note over MW,VA : During TTS, Stop can interrupt via script
```

**Diagram sources**
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [voice_assistant.md:23-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L59)

## Detailed Component Analysis

### Wake Word Model Loading and Activation
- Models:
  - Primary: “okay_nabu” always declared.
  - Secondary: “stop” declared as internal and armed/disarmed by context (e.g., shutter movement or alarm ringing).
- Activation rules:
  - On idle and when the wake word switch is ON, microWakeWord starts.
  - During announcements or when the voice assistant is running, it stops to avoid conflicts.
  - After errors or end-of-session, it restarts if enabled.

```mermaid
flowchart TD
Start(["Idle"]) --> CheckSwitch{"Wake word switch ON?"}
CheckSwitch --> |No| IdleOnly["Push-to-talk only"]
CheckSwitch --> |Yes| StartMW["Start microWakeWord"]
StartMW --> Detect{"Wake word detected?"}
Detect --> |No| StartMW
Detect --> |Yes| Route{"Which model?"}
Route --> |Okay Nabu| StartVA["Start voice_assistant.start()"]
Route --> |Stop| HandleStop["Local action or interrupt"]
HandleStop --> End(["Return to monitoring"])
StartVA --> End
```

**Diagram sources**
- [tab5-hardware.yaml:265-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L265-L288)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

**Section sources**
- [tab5-hardware.yaml:265-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L265-L288)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

### Memory Allocation in PSRAM
- PSRAM is enabled and used for SDIO buffers and microWakeWord task stack to preserve internal SRAM.
- Runtime memory bars show SRAM and PSRAM usage percentages and values.

```mermaid
graph LR
P4["ESP32-P4"]
PSRAM["PSRAM (OCT-SPI)"]
MW["microWakeWord task stack"]
SDIO["esp32_hosted buffers"]
UI["Memory bars (UI)"]
P4 --> PSRAM
MW --> PSRAM
SDIO --> PSRAM
UI --> P4
```

**Diagram sources**
- [tab5-hardware.yaml:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L23-L35)
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)
- [console_sys.yaml:63-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L63-L91)
- [tab5_custom.cpp:1964-1990](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L1990)

**Section sources**
- [tab5-hardware.yaml:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L23-L35)
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)
- [console_sys.yaml:63-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L63-L91)
- [tab5_custom.cpp:1964-1990](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L1990)

### Continuous Audio Monitoring and Minimal CPU Overhead
- The wake word model consumes approximately 5–8% CPU on the ESP32-P4 at typical frequencies, leaving headroom for LVGL, I2S, and Wi-Fi.
- VAD reduces false triggers and unnecessary pipeline activations.

**Section sources**
- [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- [tab5-hardware.yaml:297-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L297-L302)

### Confidence Threshold Configuration and False Positive Prevention
- No explicit numeric confidence threshold is set in the firmware configuration; detection relies on the model’s built-in thresholds plus VAD to reduce false positives.
- Gain staging is performed in the analog stage (ES7210 mic_gain), avoiding digital amplification artifacts that could degrade recognition.

**Section sources**
- [tab5-hardware.yaml:176-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L188)
- [tab5-hardware.yaml:297-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L297-L302)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

### Integration with the Main Voice Pipeline
- On wake word detection, the device calls voice_assistant.start(), which begins streaming audio to Home Assistant for STT and TTS.
- UI callbacks update icon colors to reflect pipeline states (listening, processing, speaking, error).
- Barge-in support: “Stop” can interrupt an ongoing response and immediately re-open listening.

```mermaid
sequenceDiagram
participant MW as "microWakeWord"
participant VA as "voice_assistant"
participant UI as "LVGL UI"
participant HA as "Home Assistant"
MW-->>VA : wake_word_detected("Okay Nabu")
VA->>UI : Set icon green (listening)
VA->>HA : Start session with audio
HA-->>VA : STT result
VA->>UI : Set icon orange (processing)
HA-->>VA : TTS start
VA->>UI : Set icon blue (speaking)
Note over MW,VA : "Stop" can interrupt via scripts
```

**Diagram sources**
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-scripts.yaml:215-251](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L215-L251)
- [assistant_popup.yaml:317-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L317-L350)

**Section sources**
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-scripts.yaml:215-251](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L215-L251)
- [assistant_popup.yaml:317-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L317-L350)

## Dependency Analysis
- microWakeWord depends on the I2S microphone and PSRAM-backed task stack.
- voice_assistant depends on microWakeWord and media_player for playback.
- Scripts coordinate model arming/disarming and interruption flows.
- UI buttons trigger scripts that affect both local and remote pipeline behavior.

```mermaid
graph TB
MW["microWakeWord"]
MIC["I2S Mic"]
PS["PSRAM"]
VA["voice_assistant"]
MP["media_player"]
SCR["scripts"]
UI["UI buttons"]
MIC --> MW
PS --> MW
MW --> VA
VA --> MP
UI --> SCR
SCR --> MW
SCR --> VA
```

**Diagram sources**
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-scripts.yaml:215-251](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L215-L251)
- [assistant_popup.yaml:317-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L317-L350)

**Section sources**
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-scripts.yaml:215-251](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L215-L251)
- [assistant_popup.yaml:317-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L317-L350)

## Performance Considerations
- CPU budget:
  - microWakeWord uses roughly 5–8% CPU continuously; ensure LVGL rendering, I2S handling, and Wi-Fi fit within remaining capacity.
- Audio quality:
  - Prefer analog gain (ES7210) over digital gain_factor to avoid clipping and noise amplification.
- Network and playback:
  - Use FLAC preferred format and adequate buffer_duration to minimize gaps during TTS streaming.
- Power:
  - Backlight dimming reduces power draw; ensure adequate USB-C power supply to avoid brownouts under peak load.

**Section sources**
- [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- [voice_assistant.md:43-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L82)
- [hardware.md:83-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L83-L91)

## Troubleshooting Guide

### Wake Word Sensitivity Issues
- Symptoms:
  - Frequent misses or excessive false triggers.
- Checks:
  - Confirm analog gain is set appropriately on ES7210; keep digital gain_factor at 1.
  - Ensure VAD is enabled to reduce false positives.
  - Verify microphone wiring and sample rate/bit depth match expectations.
- Actions:
  - Adjust ES7210 mic_gain rather than digital gain.
  - Review environment noise and placement.

**Section sources**
- [tab5-hardware.yaml:176-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L188)
- [tab5-hardware.yaml:297-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L297-L302)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

### Model Loading Failures or “Stop” Not Responding
- Symptoms:
  - “Stop” does not trigger local actions; only “Okay Nabu” works.
- Causes:
  - ESPHome auto-enables only the first declared model; “stop” must be explicitly armed/disarmed based on context.
- Actions:
  - Ensure “stop” model is armed when needed (e.g., shutter moving) and disarmed otherwise.
  - Confirm wake word string casing (“Stop”) matches conditions.

**Section sources**
- [voice_assistant.md:33-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L33-L39)
- [tab5-hardware.yaml:298-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L298-L302)
- [tab5-hardware.yaml:332-362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L332-L362)

### Memory Constraints and PSRAM Usage
- Symptoms:
  - Instability or crashes under heavy UI/audio loads.
- Checks:
  - Monitor SRAM and PSRAM usage via the diagnostics console.
  - Confirm PSRAM mode and speed settings are correct.
- Actions:
  - Keep microWakeWord task stack in PSRAM to free internal SRAM.
  - Avoid large simultaneous operations (e.g., big UI updates during TTS).

**Section sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)
- [console_sys.yaml:63-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L63-L91)
- [tab5_custom.cpp:1964-1990](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L1990)

### Boot and Connectivity Issues Affecting Wake Word
- Symptoms:
  - Black screen or no API connectivity after OTA; wake word appears inactive.
- Causes:
  - Display reset timing through GPIO expander requires a delay.
  - ESP32-C6 co-processor link may not come up after software reboot post-OTA.
- Actions:
  - Ensure boot delay before display reset sequence.
  - Perform full power cycle after OTA if Wi-Fi co-processor fails to initialize.

**Section sources**
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [troubleshooting.md:93-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L109)
- [architecture.md:19-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L27)

## Conclusion
The Tab5 implements a private, low-latency wake word system that runs entirely on-device using microWakeWord and TensorFlow Lite Micro. By leveraging analog gain staging, VAD, and PSRAM-backed tasks, it achieves reliable detection with minimal CPU overhead. The “Stop” model provides fast local control when armed, while the main pipeline handles richer interactions via Home Assistant. Proper configuration and attention to memory and boot sequencing ensure robust operation across diverse environments.

## Appendices

### Key Configuration References
- Wake word models and handlers:
  - [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- Voice assistant callbacks and UI state:
  - [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- Interrupt and listen scripts:
  - [tab5-scripts.yaml:215-251](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L215-L251)
- UI controls for mic and stop:
  - [assistant_popup.yaml:317-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L317-L350)
- Memory diagnostics UI:
  - [console_sys.yaml:63-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L63-L91)
- Memory metrics implementation:
  - [tab5_custom.cpp:1964-1990](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L1990)