# Architecture Overview

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0006-centralize-lvgl-logic-in-cpp.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the Tab5 architecture with a focus on its push-only paradigm and modular design. The device never polls Home Assistant; instead, HA automations detect state changes and call ESPHome API services to push data to the device. The firmware parses payloads and updates LVGL in one pass, minimizing CPU usage and network overhead. The system is split into multiple YAML packages by concern, plus native C++ logic for performance-sensitive operations. It runs on an ESP32-P4 with LVGL 8.4 rendering in PSRAM and uses native C++ compilation for speed. Offline resilience is built in: the device remains functional during Home Assistant outages (clock, games, diagnostics, last-known UI).

## Project Structure
The root entry point loads substitutions, defines the boot sequence, and includes all packages. Packages are organized by responsibility: tokens, hardware, sensors/diagnostics, sensors/domotique, API logic, styles, globals, scripts, LVGL layout, IMU, HA controls, and alarm clock.

```mermaid
graph TB
A["tab5-ha-hmi.yaml"] --> B["tab5-ui-tokens.yaml"]
A --> C["tab5-hardware.yaml"]
A --> D["tab5-sensors-diagnostics.yaml"]
A --> E["tab5-sensors-domotique.yaml"]
A --> F["tab5-api-logic.yaml"]
A --> G["tab5-styles.yaml"]
A --> H["tab5-globals.yaml"]
A --> I["tab5-scripts.yaml"]
A --> J["tab5-lvgl.yaml"]
A --> K["tab5-imu.yaml"]
A --> L["tab5-ha-controls.yaml"]
A --> M["tab5-alarm.yaml"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:1-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L1-L194)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Core Components
- Push-only API layer: ESPHome services receive payloads from HA and call C++ handlers to update LVGL safely.
- Globals: Shared typed variables initialized at boot to avoid undefined behavior and gate UI updates until boot completes.
- Hardware: ESP32-P4 board, MIPI-DSI display, touch controller, I2S audio, wake word, OTA, and safe mode.
- LVGL layout: Single-page dashboard with swipe navigation, popups, and game pages marked skip to prevent accidental navigation.
- Scripts: Reusable multi-step actions with debouncing and orchestration for UI transitions, voice assistant, calendar, and games.
- IMU: BMI270 sensor with adaptive polling rate for tap-to-wake and tilt-controlled games.
- Alarm clock: Pure C++ engine for scheduling and announcements, independent of HA availability.

**Section sources**
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-lvgl.yaml:10-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L37)
- [tab5-scripts.yaml:9-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L9-L31)
- [tab5-imu.yaml:17-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L31)
- [alarm_clock.h:4-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L4-L26)

## Architecture Overview
The system follows a strict push-only flow: HA detects changes and calls ESPHome services; the device parses and applies updates to LVGL without initiating any network requests. This eliminates polling cycles, reduces Wi-Fi radio wake-ups, and keeps CPU usage near zero when nothing changes.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Services"
participant CPP as "C++ Logic"
participant LV as "LVGL Rendering"
HA->>ESP : "Call service tab5_maj_* with payload"
ESP->>CPP : "Invoke parser/update function"
CPP->>LV : "Update labels/widgets safely"
Note over HA,ESP : "No device-initiated requests<br/>Zero polling"
```

**Diagram sources**
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)

**Section sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

## Detailed Component Analysis

### Boot Sequence and Initialization Order
The boot sequence ensures stable startup:
- Blocking delay to allow GPIO expander stabilization before display reset.
- Resume LVGL and turn on backlight.
- Set media player volume and enable amplifier to avoid audio pops.
- Wait for HA API connection and emit a connected event.
- Mark boot complete and initialize global contexts and weather slots.
- Start alarm refresh and central rotator auto cycle.
- Pre-fetch calendar data for instant popup opening.

```mermaid
flowchart TD
Start(["Boot"]) --> Delay["Blocking delay for expander stability"]
Delay --> LVGLResume["lvgl.resume + backlight on"]
LVGLResume --> AudioSetup["Set volume + enable amp"]
AudioSetup --> WaitForAPI["Wait for HA API (timeout 30s)"]
WaitForAPI --> EmitEvent{"HA connected?"}
EmitEvent --> |Yes| Connected["Emit esphome.tab5_connected"]
EmitEvent --> |No| LogOffline["Log offline message"]
Connected --> BootComplete["Set boot_complete = true"]
LogOffline --> BootComplete
BootComplete --> InitContexts["Initialize central context + weather slots"]
InitContexts --> AlarmRefresh["Run alarm refresh"]
AlarmRefresh --> RotatorStart["Start central rotator auto"]
RotatorStart --> CalPrefetch["Pre-fetch calendar months"]
CalPrefetch --> End(["Ready"])
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L163)

**Section sources**
- [tab5-ha-hmi.yaml:66-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L163)

### Push-Only Data Flow and Payload Parsing
Home Assistant pushes bulk payloads using delimited strings to minimize service calls. The firmware parses these in a single pass and updates LVGL atomically.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant SVC as "ESPHome Service"
participant PARSER as "C++ Parser"
participant UI as "LVGL Widgets"
HA->>SVC : "tab5_maj_previsions_jours_bulk(payload)"
SVC->>PARSER : "parse_and_update_jours_bulk()"
PARSER->>UI : "refresh_daily_forecast() + title update"
Note over HA,SVC : "Payload : semicolon-delimited fields<br/>O(n) parse, single redraw"
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

### Modular YAML Architecture by Concern
Each package has a clear role:
- Tokens: shared dimensions and offsets.
- Hardware: low-level drivers and audio.
- Sensors/Diagnostics: system metrics and network status.
- Sensors/Domotique: home automation entities pushed by HA.
- API Logic: service handlers and lambdas calling C++.
- Styles: global LVGL style definitions to reduce allocations.
- Globals: typed shared variables initialized at boot.
- Scripts: reusable sequences with debouncing and orchestration.
- LVGL: single-page layout with swipe and popups.
- IMU: BMI270 with adaptive polling.
- HA Controls: entities exposed to HA for screen control.
- Alarm Clock: pure C++ scheduling engine.

```mermaid
graph LR
Tokens["tab5-ui-tokens.yaml"] --> LVGL["tab5-lvgl.yaml"]
Hardware["tab5-hardware.yaml"] --> LVGL
Diagnostics["tab5-sensors-diagnostics.yaml"] --> LVGL
Domotique["tab5-sensors-domotique.yaml"] --> LVGL
API["tab5-api-logic.yaml"] --> LVGL
Styles["tab5-styles.yaml"] --> LVGL
Globals["tab5-globals.yaml"] --> LVGL
Scripts["tab5-scripts.yaml"] --> LVGL
IMU["tab5-imu.yaml"] --> LVGL
HAControls["tab5-ha-controls.yaml"] --> LVGL
Alarm["tab5-alarm.yaml"] --> LVGL
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [architecture.md:45-175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L45-L175)

### LVGL Rendering and C++ Logic Integration
Non-trivial LVGL logic is centralized in C++ to improve searchability and testability. YAML triggers call named functions that manipulate widgets safely after checking boot completion and API connectivity.

```mermaid
classDiagram
class LVGLComponent {
+pages
+widgets
+on_gesture()
}
class CustomLogic {
+handle_swipe_gesture()
+update_*_ui()
+refresh_*_forecast()
}
class APIHandlers {
+tab5_maj_* services
+lambdas
}
LVGLComponent --> CustomLogic : "calls"
APIHandlers --> CustomLogic : "invokes"
```

**Diagram sources**
- [tab5-lvgl.yaml:10-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L37)
- [tab5_custom.h:83-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L95)
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)

**Section sources**
- [tab5-lvgl.yaml:10-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L37)
- [tab5_custom.h:83-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L95)
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)

### Offline Resilience Design
The device maintains functionality during Home Assistant outages:
- Clock, games, and diagnostics work independently.
- Last-known UI state persists until new data arrives.
- Alarm clock uses local SNTP time and cached schedules.
- Safe mode prevents boot loops; reboot timeout avoids zombie states.

```mermaid
flowchart TD
HAOutage{"HA Offline?"}
HAOutage --> |Yes| LocalFeatures["Clock/Games/Diagnostics Active"]
HAOutage --> |No| PushUpdates["Receive HA Push Updates"]
LocalFeatures --> LastState["Maintain Last Known UI"]
PushUpdates --> UpdateUI["Apply New State"]
LastState --> Stable["Stable Operation"]
UpdateUI --> Stable
```

**Diagram sources**
- [tab5-api-logic.yaml:18-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L18-L37)
- [alarm_clock.h:4-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L4-L26)

**Section sources**
- [tab5-api-logic.yaml:18-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L18-L37)
- [alarm_clock.h:4-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L4-L26)

### Technology Stack Choices
- ESP32-P4: High-performance MCU with PSRAM support for LVGL rendering.
- LVGL 8.4: Efficient UI framework running in PSRAM to free internal memory.
- Native C++: Compiled for performance optimization in parsing, animations, and game logic.
- ESP-IDF Framework: Enables experimental features and optimized SDK configurations.
- PSRAM Mode: Hex mode at 200MHz for large UI buffers and assets.

**Section sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)

## Dependency Analysis
Components interact through well-defined boundaries:
- YAML packages depend on globals and styles.
- API logic depends on C++ parsers and LVGL widgets.
- Scripts orchestrate UI transitions and external services.
- IMU feeds game engines and tap-to-wake functionality.

```mermaid
graph TB
Globals["tab5-globals.yaml"] --> API["tab5-api-logic.yaml"]
Styles["tab5-styles.yaml"] --> LVGL["tab5-lvgl.yaml"]
Scripts["tab5-scripts.yaml"] --> LVGL
IMU["tab5-imu.yaml"] --> Games["Game Engines"]
API --> LVGL
Hardware["tab5-hardware.yaml"] --> LVGL
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Performance Considerations
- Push-only paradigm eliminates polling overhead.
- Bulk payloads reduce network calls and parse efficiently.
- Global styles minimize LVGL allocations in PSRAM.
- Adaptive IMU polling balances responsiveness and power.
- Native C++ handles performance-critical tasks like parsing and animations.
- PSRAM enables large UI buffers without impacting internal memory.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Black screen after software reboot: blocking delay ensures GPIO expander stability.
- HA connection timeout: device continues operating locally with last known state.
- Zombie state prevention: reboot timeout avoids indefinite reboots during HA outages.
- Audio pops: proper amplifier enable sequence after volume setting.
- Wake word conflicts: dynamic model enabling/disabling based on context.

**Section sources**
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-api-logic.yaml:18-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L18-L37)
- [tab5-ha-hmi.yaml:66-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L117)

## Conclusion
The Tab5 project implements a robust push-only architecture that minimizes resource usage while providing rich interactive capabilities. Its modular YAML design separates concerns clearly, while native C++ ensures performance for critical operations. The system maintains functionality during Home Assistant outages and leverages ESP32-P4 capabilities with LVGL rendering in PSRAM for optimal user experience.

[No sources needed since this section summarizes without analyzing specific files]