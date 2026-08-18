# Project Overview

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [Tab5/README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
- [docs/architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [docs/decisions/0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [docs/decisions/0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [docs/voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [Tab5/tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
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
This project is a Home Assistant smart-home dashboard running natively on an M5Stack Tab5 V2 (ESP32-P4), built with ESPHome and LVGL 8.4. It implements a push-only, zero-polling interface: the device never requests state from Home Assistant; instead, automations on the HA side detect changes and push updates directly to the screen via ESPHome API services. The UI is compiled into C++ and rendered locally at 60 FPS using LVGL, without a web stack or browser. Data payloads are packed into delimited strings and parsed on-device for efficient, atomic updates. The device remains fully usable offline (clock, arcade games, diagnostics console) and only reconnects when Home Assistant becomes available again.

The project also includes a voice assistant pipeline that runs wake-word detection locally on the ESP32-P4, streams audio only after wake-word detection, and plays back responses through the built-in DAC and speaker. An optional companion engine can route short home commands deterministically and open conversation to a lightweight LLM path. Finally, the project ships eight experimental arcade game consoles that run entirely offline with NVS persistence and zero network dependency.

This documentation introduces both beginners and experienced developers to the design principles, data flows, and capabilities of the Tab5 HMI, using terminology consistent with the codebase such as push-only, LVGL components, ESPHome packages, and NVS persistence.

**Section sources**
- [README.md:82-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L158)
- [docs/architecture.md:11-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L17)
- [docs/decisions/0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)

## Project Structure
At the root, the entry point `tab5-ha-hmi.yaml` loads user substitutions, defines the boot sequence, and imports modular ESPHome packages. Each package has a clear responsibility: hardware, sensors, styles, globals, scripts, LVGL layout, IMU, and HA controls. The LVGL layout lives in `Tab5/tab5-lvgl.yaml`, which declares the single-page dashboard (`page_main`) and includes reusable UI components under `ui_components/`. Game modules are included as separate C++ files and exposed as dedicated LVGL pages marked `skip: true` so swipe navigation cannot reach them.

```mermaid
graph TB
Entry["Entry Point<br/>tab5-ha-hmi.yaml"]
PkgUI["Packages<br/>hardware, sensors, styles, globals,<br/>scripts, lvgl, imu, ha-controls"]
LVGL["LVGL Layout<br/>Tab5/tab5-lvgl.yaml"]
Components["Reusable Components<br/>ui_components/*.yaml"]
Games["Game Pages<br/>page_arcade + per-console pages"]
Cpp["C++ Logic<br/>tab5_custom.h/.cpp + game modules"]
Entry --> PkgUI
PkgUI --> LVGL
LVGL --> Components
LVGL --> Games
PkgUI --> Cpp
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [Tab5/tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)

**Section sources**
- [tab5-ha-hmi.yaml:12-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L65)
- [docs/architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [Tab5/README.md:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L11-L16)

## Core Components
- Push-only architecture: Home Assistant detects state changes and calls ESPHome API services (`tab5_maj_*`). The firmware parses payloads and updates LVGL widgets atomically.
- Modular YAML architecture: The configuration is split across multiple packages by concern, each independently readable and maintainable.
- Native LVGL rendering: The UI is built in C++ and rendered at 60 FPS in PSRAM, using vector fonts and global style definitions to minimize allocations.
- Data packing strategies: Multi-value datasets (e.g., 15-day forecast, hourly weather, alerts) are serialized as delimited strings on the HA side and parsed in C++ in one pass.
- Offline resilience: All lambdas guard against missing connections and uninitialized UI; last known state persists on screen, and the device stays usable without Home Assistant.
- Voice assistant: Local wake-word detection, streaming audio only after wake-word, real-time pipeline state feedback, and optional conversation routing via a companion engine.
- Arcade games: Eight fullscreen LVGL pages with preallocated widget pools, NVS persistence, and zero HA/network dependency.

Practical examples:
- Weather monitoring: A single bulk push delivers 15 days of daily forecasts and hourly slots; the device parses and renders icons, temperatures, and rainfall bars instantly.
- Voice commands: Wake word triggers local capture; Home Assistant performs STT, intent processing, and TTS; the Tab5 displays transcription and Markdown replies while playing audio.
- Plant moisture: Up to five BLE plant sensors are pushed and sorted dynamically; long press opens detail cards showing moisture, watering status, fertility, light, temperature, and battery.

**Section sources**
- [docs/architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [docs/decisions/0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [README.md:90-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L90-L113)
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [Tab5/README.md:121-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L130)

## Architecture Overview
The system follows a unidirectional data flow: Home Assistant pushes updates to the Tab5 via ESPHome API services. The device’s LVGL layer updates widgets based on parsed payloads. The voice assistant pipeline captures audio locally, streams it only after wake-word detection, and plays back TTS through the ES8388 DAC.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Services<br/>tab5_maj_*"
participant CPP as "C++ Parser<br/>tab5_custom.cpp"
participant LV as "LVGL UI<br/>Tab5/tab5-lvgl.yaml"
HA->>ESP : "Push payload (delimited string)"
ESP->>CPP : "Call parser function"
CPP-->>LV : "Update widgets atomically"
Note over LV : "Rendered at 60 FPS in PSRAM"
```

**Diagram sources**
- [docs/architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [Tab5/README.md:71-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L89)

```mermaid
flowchart TD
Start(["Wake Word Detected"]) --> Capture["Capture Audio via I2S"]
Capture --> Stream["Stream to Home Assistant"]
Stream --> STT["STT (Whisper)"]
STT --> Intent["Intent / Reply (Conversation Agent)"]
Intent --> TTS["TTS (Piper/Cloud)"]
TTS --> Play["Playback via ES8388 DAC"]
Play --> End(["Response Played"])
```

**Diagram sources**
- [docs/voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- [docs/voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)
- [docs/voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

**Section sources**
- [docs/architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Detailed Component Analysis

### Push-Only Data Flow
The device never polls Home Assistant. Automations detect changes and call ESPHome API services with payloads. The firmware parses these payloads and updates LVGL widgets in one pass, avoiding repeated redraws and minimizing CPU usage.

```mermaid
flowchart TD
Change["State Change in HA"] --> Automation["Automation Triggered"]
Automation --> Service["esphome.tab5_maj_* Service Call"]
Service --> Parse["C++ Parser (strtok_r)"]
Parse --> Update["LVGL Widgets Updated"]
Update --> Render["60 FPS Rendering in PSRAM"]
```

**Diagram sources**
- [docs/architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [docs/decisions/0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)

**Section sources**
- [docs/architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [docs/decisions/0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)

### Data Packing Strategy
Multi-value datasets are serialized as delimited strings on the HA side and parsed in C++ in a single pass. For example, a 15-day forecast is sent as one string with semicolon-separated fields, reducing network calls and socket pressure.

```mermaid
flowchart TD
Build["HA Builds Delimited String"] --> Send["Single API Service Call"]
Send --> Receive["Device Receives Payload"]
Receive --> Tokenize["C++ Tokenizer (strtok_r)"]
Tokenize --> Apply["Apply to LVGL Widgets"]
```

**Diagram sources**
- [docs/decisions/0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [docs/architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

**Section sources**
- [docs/decisions/0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [docs/architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

### LVGL Components and Layout
The dashboard is a single LVGL page (`page_main`) with functional areas: clock/date, weather forecast, central rotating card, climate/light controls, plants, TV remote, assistant popup, calendar popup, and console overlay. Navigation uses touch gestures and swipe on the lower band for weather pagination. Reusable components under `ui_components/` include popups, cards, and templates.

```mermaid
classDiagram
class PageMain {
+widgets : clock, weather, climate, plants
+gestures : swipe, tap, long_press
+popups : assistant, calendar, pots, console
}
class ForecastCards {
+hourly : 2 windows
+daily : 3 windows
+icons : condition, temp, rain
}
class CentralRotator {
+planning
+rain_graph
+alerts
+info_panel
}
PageMain --> ForecastCards : "displays"
PageMain --> CentralRotator : "cycles every 8s"
```

**Diagram sources**
- [Tab5/tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [docs/architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)

**Section sources**
- [Tab5/tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [docs/architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)

### Voice Assistant Pipeline
The Tab5 acts as a local voice satellite. Wake-word detection runs on-device, streaming audio only after detection. The pipeline includes STT, intent processing, and TTS, with visual feedback via microphone icon colors. Optional conversation routing supports deterministic home commands and open chat.

```mermaid
sequenceDiagram
participant Device as "Tab5 (ESP32-P4)"
participant HA as "Home Assistant"
participant Engine as "Optional vromvrom-engine"
Device->>Device : "Wake Word Detection (okay_nabu)"
Device->>HA : "Stream Audio (I2S)"
HA->>HA : "STT (Whisper)"
HA->>Engine : "Route Command (optional)"
Engine-->>HA : "Deterministic Action or Chat"
HA->>Device : "TTS Playback (ES8388)"
```

**Diagram sources**
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [docs/voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- [docs/voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

**Section sources**
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [docs/voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)

### Arcade Games (Experimental)
Eight fullscreen LVGL pages implement games with preallocated widget pools, NVS persistence, and zero HA/network dependency. Each game has a uniform API (`open()`, `close()`, `is_open()`, `on_imu(...)`) and runs independently of the dashboard. One exception rotates the screen to portrait for pinball gameplay.

```mermaid
flowchart TD
Open["Open Game Page"] --> Init["Create lv_timer & Preallocate Widgets"]
Init --> Loop["Game Loop (lv_timer)"]
Loop --> Input["Touch/IMU Input"]
Input --> State["Update Game State"]
State --> Render["Render LVGL Objects"]
Render --> Close["Close Game"]
Close --> Cleanup["Destroy lv_timer & Free Resources"]
```

**Diagram sources**
- [Tab5/README.md:121-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L130)
- [docs/architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)

**Section sources**
- [Tab5/README.md:121-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L130)
- [docs/architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)

## Dependency Analysis
The project’s dependencies are structured around modular ESPHome packages and C++ modules. The entry point includes all necessary headers and source files, while LVGL components are declared in YAML and implemented in C++. Games are isolated sub-modules with no shared state with the dashboard.

```mermaid
graph TB
Entry["tab5-ha-hmi.yaml"]
Pkg["Packages<br/>hardware, sensors, styles, globals,<br/>scripts, lvgl, imu, ha-controls"]
LVGL["Tab5/tab5-lvgl.yaml"]
Custom["tab5_custom.h/.cpp"]
Games["Game Modules<br/>marble, arkanoid, lode, chess, go, trivia, draughts, pinball"]
Entry --> Pkg
Pkg --> LVGL
Pkg --> Custom
Pkg --> Games
```

**Diagram sources**
- [tab5-ha-hmi.yaml:16-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L16-L65)
- [docs/architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

**Section sources**
- [tab5-ha-hmi.yaml:16-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L16-L65)
- [docs/architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Performance Considerations
- Push-only reduces CPU and network usage when nothing changes.
- Data packing minimizes network calls and socket pressure.
- LVGL rendering uses global styles and preallocated widget pools to avoid heap churn.
- Adaptive IMU polling switches between 10 Hz at rest and 30 Hz during tilt-controlled gameplay.
- Traffic pacing delays prevent collisions between large payload pushes and active I2S audio streams.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- API connections exhausted: Use data packing to reduce service calls and monitor socket usage.
- Stale state: Ensure HA-side automations fire correctly; the device does not pull state.
- Boot audio pop: Amplifier enable occurs after media player volume set and I2S clock stability.
- Wake word disabled: Toggle via UI switch; ensure micro_wake_word is started in boot sequence.

**Section sources**
- [docs/decisions/0003-data-packing-delimited-strings.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L13-L17)
- [docs/voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)
- [tab5-ha-hmi.yaml:66-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L117)

## Conclusion
The Tab5 project demonstrates a robust, efficient, and resilient approach to embedded IoT dashboards. By combining push-only architecture, modular YAML, native LVGL rendering, data packing, and offline resilience, it delivers a responsive and feature-rich Home Assistant interface on the M5Stack Tab5 V2. The inclusion of a voice assistant and experimental arcade games showcases the potential of AI-generated code and embedded development on powerful microcontrollers like the ESP32-P4. Whether you are exploring smart home automation or experimenting with embedded AI, this project provides a solid foundation and practical examples for building advanced, localized interfaces.

[No sources needed since this section summarizes without analyzing specific files]