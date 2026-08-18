# Advanced Topics and Optimization

<cite>
**Referenced Files in This Document**
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0002-single-page-swipe-navigation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/README.md)
- [CONTRIBUTING.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/CONTRIBUTING.md)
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
This document provides advanced guidance for operating, optimizing, and extending the Tab5 ESPHome-based HMI. It focuses on:
- Performance optimization strategies (memory management in PSRAM, CPU utilization reduction via push-only data flow, LVGL rendering optimizations for smooth animations).
- Debugging techniques (console overlay usage, log analysis, marker technique for tracing execution flow, common troubleshooting scenarios).
- Architectural decision rationale (ADR-backed explanations for non-obvious choices such as push-only data flow, single-page navigation, data packing strategies, offline resilience patterns).
- Advanced configuration options, extension points, migration guidance, expert usage patterns, profiling techniques, and contribution guidelines.

## Project Structure
The project is organized around a single entry point that composes modular packages:
- Entry point orchestrates boot sequence, entity substitutions, and package imports.
- Packages separate concerns: hardware, sensors, API logic, styles, globals, scripts, LVGL UI, IMU, and more.
- C++ layer centralizes LVGL updates, parsing, color mapping, gestures, and animation helpers.
- ADRs document key design decisions and their consequences.

```mermaid
graph TB
A["Entry Point<br/>tab5-ha-hmi.yaml"] --> B["Hardware<br/>tab5-hardware.yaml"]
A --> C["Sensors & Diagnostics"]
A --> D["API Logic<br/>tab5-api-logic.yaml"]
A --> E["Styles<br/>tab5-styles.yaml"]
A --> F["Globals<br/>tab5-globals.yaml"]
A --> G["Scripts<br/>tab5-scripts.yaml"]
A --> H["LVGL UI<br/>tab5-lvgl.yaml"]
A --> I["IMU<br/>tab5-imu.yaml"]
D --> J["C++ Layer<br/>tab5_custom.*"]
H --> J
```

**Diagram sources**
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)

**Section sources**
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)

## Core Components
- Push-only API services: Home Assistant calls ESPHome services to push payloads; firmware parses and updates LVGL atomically.
- Single-page LVGL dashboard with overlays and swipe pagination.
- Centralized C++ helpers for LVGL updates, parsing, animations, and state synchronization.
- Global variables for shared state across packages.
- Hardware configuration including display, touch, audio, Wi-Fi co-processor, and PSRAM usage.

Key responsibilities and interactions are defined in the architecture overview below.

**Section sources**
- [architecture.md:82-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L127)
- [tab5-custom.h:14-151](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L14-L151)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)

## Architecture Overview
The system follows a push-only model where Home Assistant detects changes and pushes data to the device via ESPHome API services. The device never initiates network requests. Data flows one-way into the device, which parses payloads and updates LVGL widgets in a single pass.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant CPP as "C++ Layer"
participant LV as "LVGL UI"
HA->>ESP : "service call tab5_maj_* (payload)"
ESP->>CPP : "lambda invokes parser/update"
CPP->>LV : "update labels/widgets once"
LV-->>HA : "screen reflects latest state"
```

**Diagram sources**
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)

## Detailed Component Analysis

### Push-only Data Flow and Parsing Pipeline
- Services receive payloads and delegate to C++ functions for parsing and UI updates.
- Bulk payloads use delimited strings to minimize network calls and reduce TCP socket pressure.
- LVGL updates are guarded against null pointers and incomplete initialization.

```mermaid
flowchart TD
Start(["Service Received"]) --> Parse["Parse Delimited Payload"]
Parse --> UpdateSlots["Update Forecast/Sensor Slots"]
UpdateSlots --> RefreshTitle["Refresh Page Title / Central Card"]
RefreshTitle --> Guard{"Boot Complete & API Connected?"}
Guard --> |Yes| ApplyUI["Apply LVGL Updates"]
Guard --> |No| SkipUI["Skip UI Update"]
ApplyUI --> End(["Done"])
SkipUI --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L26)
- [architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L26)
- [architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

### Single-Page Navigation and Swipe Handling
- Dashboard is a single LVGL page with overlays and layers; swipe gestures paginate forecast windows within a lower band.
- A dedicated button toggles between switches and forecast layers using crossfade animations.
- Game pages are isolated and skipped from swipe navigation.

```mermaid
classDiagram
class LVGLPage {
+id : page_main
+on_gesture()
+widgets[]
}
class GestureHandler {
+handle_swipe_gesture(dir, y, ...)
}
class Layers {
+layer_forecast_daily
+layer_forecast_hourly
+layer_switches
}
LVGLPage --> GestureHandler : "delegates swipe"
LVGLPage --> Layers : "crossfade toggle"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)

### C++ Layer Responsibilities and Data Structures
- Centralized LVGL update functions guard against null pointers and uninitialized states.
- Color mapping functions translate temperatures and humidity to semantic colors.
- Animation helpers provide lightweight transitions for panels, popups, alerts, and icons.
- Data structures encapsulate weather slots, calendar cells, and alert UI bindings.

```mermaid
classDiagram
class WeatherDaySlot {
+lv_obj_t* day_lbl
+lv_obj_t* max_lbl
+lv_obj_t* min_lbl
+lv_obj_t* icon_l1
+lv_obj_t* icon_l2
}
class WeatherHourSlot {
+lv_obj_t* time_lbl
+lv_obj_t* temp_lbl
+lv_obj_t* prob_lbl
+lv_obj_t* icon_l1
+lv_obj_t* icon_l2
}
class CentralPanelCtx {
+planning_wrap
+rain_wrap
+alert_cont
+info_wrap
+has_rain
+has_mf_alerts
+has_info
+current_panel
}
WeatherDaySlot <.. CentralPanelCtx : "used by"
WeatherHourSlot <.. CentralPanelCtx : "used by"
```

**Diagram sources**
- [tab5_custom.h:62-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L94)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)

**Section sources**
- [tab5_custom.h:62-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L94)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)

### Audio and Wake Word Integration
- Microphone and speaker configured via I2S with external ADC/DAC.
- Wake word detection integrated with media player lifecycle and voice assistant callbacks.
- Buffer durations tuned to mitigate streaming artifacts over Wi-Fi.

```mermaid
sequenceDiagram
participant Mic as "Microphone"
participant MW as "micro_wake_word"
participant VA as "voice_assistant"
participant SP as "Speaker/Media Player"
Mic->>MW : "audio stream"
MW-->>VA : "wake word detected"
VA->>SP : "start TTS/announcement"
SP-->>VA : "idle when done"
VA->>MW : "re-arm wake word if enabled"
```

**Diagram sources**
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)

**Section sources**
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)

## Dependency Analysis
- YAML packages depend on global tokens and styles for consistent layout and theming.
- API logic depends on C++ layer for parsing and LVGL updates.
- LVGL UI delegates gesture handling and complex logic to C++.
- Hardware configuration sets up peripherals and influences performance (PSRAM, SDIO frequency, buffer sizes).

```mermaid
graph LR
Styles["tab5-styles.yaml"] --> LVGL["tab5-lvgl.yaml"]
Globals["tab5-globals.yaml"] --> API["tab5-api-logic.yaml"]
API --> CPP["tab5_custom.*"]
LVGL --> CPP
HW["tab5-hardware.yaml"] --> LVGL
HW --> API
```

**Diagram sources**
- [architecture.md:45-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L45-L127)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)

**Section sources**
- [architecture.md:45-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L45-L127)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)

## Performance Considerations
- Memory Management in PSRAM:
  - Enable PSRAM for buffers and stack allocations where beneficial (e.g., microWakeWord task stack in PSRAM).
  - Use hex mode and appropriate speed settings to stabilize memory operations.
- CPU Utilization Reduction:
  - Push-only architecture eliminates polling cycles and reduces Wi-Fi radio wake-ups.
  - Batched payload parsing minimizes service calls and avoids repeated redraws.
- Rendering Optimizations:
  - Global style definitions reduce per-widget allocations in PSRAM.
  - Lightweight animations with reduced durations and amplitudes decrease repaint costs.
  - Avoid inline styles; reference IDs to reuse style objects.
- Network Stability:
  - Adjust TCP window size and yield during flash erase for stable OTA.
  - Pace push automations to avoid exhausting limited API connections.

**Section sources**
- [tab5-hardware.yaml:16-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L16-L22)
- [tab5-hardware.yaml:84-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L87)
- [tab5-hardware.yaml:290-294](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L294)
- [architecture.md:104-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L109)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)

## Troubleshooting Guide
- Console Overlay:
  - Access via the console button to view memory, network, system metrics, and management actions.
  - Not a log viewer; use ESPHome logs for payload/event traces.
- Log Analysis:
  - Monitor ESPHome logs for boot sequence issues, API connection state, and C++ log lines.
  - Close log sessions promptly to avoid holding API connections open.
- Marker Technique:
  - Insert debug markers in automation or code to observe real-time behavior without altering production logic permanently.
- Common Scenarios:
  - Black screen after software reboot due to GPIO expander settle time before display reset.
  - Stale data when push automations are gated behind a disabled helper flag.
  - STT/TTS broken due to entity ID collisions in dual-instance setups.
  - Touch not working because service calls are rejected in integration options.
  - Automation failure mid-stream due to schema validation errors; add continue-on-error guards.
  - API connections exhausted by leftover CLI processes.
  - Device reboots periodically when no API client connected; adjust reboot timeout.
  - Post-OTA black screen due to Wi-Fi co-processor link not coming up; requires full power cycle.

**Section sources**
- [debugging.md:9-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L31)
- [troubleshooting.md:13-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L21)
- [troubleshooting.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L31)
- [troubleshooting.md:33-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L33-L41)
- [troubleshooting.md:43-51](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L51)
- [troubleshooting.md:53-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L53-L61)
- [troubleshooting.md:73-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L81)
- [troubleshooting.md:83-91](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L91)
- [troubleshooting.md:93-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L111)

## Conclusion
The Tab5 HMI leverages a push-only architecture, single-page LVGL dashboard, and centralized C++ logic to deliver efficient, responsive, and maintainable user experiences. Performance is optimized through PSRAM usage, batched data processing, and lightweight animations. Debugging relies on the console overlay, structured logging, and targeted markers. ADRs capture the rationale behind key design choices, ensuring consistency and reducing future debates. Contributors should follow established workflows and guidelines to extend functionality safely.

## Appendices

### Architectural Decision Records (ADRs) Summary
- Push-only architecture, zero polling from the device.
- Single LVGL page with swipe navigation instead of multi-page tabs.
- Delimited-string payloads to reduce network overhead.
- No PNG alpha channel; pre-baked opaque backgrounds.
- Blocking boot delay before display reset sequence.
- Centralize LVGL logic in C++, not inline in sensor lambdas.
- Climate popup left un-factorized for clarity and stability.
- Single Home Assistant instance strategy.
- Shared modal shell header for consistent popups.

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [0002-single-page-swipe-navigation.md:1-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L1-L30)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [README.md:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/README.md#L1-L22)

### Advanced Configuration Options
- PSRAM mode and speed for improved memory performance.
- TCP window size and yield during flash erase for stable OTA.
- Watchdog timeouts and safe mode parameters for robustness.
- I2C bus frequency and GPIO expander addresses for peripheral stability.
- Display and touchscreen calibration values for accurate touch input.
- Audio buffer durations and sample rates to balance quality and latency.
- API encryption keys and reboot timeouts for security and resilience.

**Section sources**
- [tab5-hardware.yaml:16-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L16-L22)
- [tab5-hardware.yaml:84-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L87)
- [tab5-hardware.yaml:96-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L96-L99)
- [tab5-hardware.yaml:100-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L105)
- [tab5-hardware.yaml:130-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L142)
- [tab5-hardware.yaml:203-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L221)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)

### Extension Points for Custom Functionality
- Add new ESPHome API services in the API logic package and implement parsing/UI updates in C++.
- Extend LVGL UI by including additional component files and wiring gestures to C++ handlers.
- Introduce new global variables for shared state across packages.
- Create reusable scripts for multi-step actions to keep API logic clean.
- Implement custom game modules following the established pattern (isolated pages, lv_timer lifecycle, NVS persistence).

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [architecture.md:167-169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L167-L169)
- [architecture.md:224-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L237)

### Migration Guides for Version Upgrades
- When updating ESPHome components (e.g., official st7123 platform), remove obsolete external components and adjust references accordingly.
- If modifying include paths or package structure, run clean builds to avoid stale caches.
- Validate UI token changes across all components to prevent layout drift.
- Test push automations and API services after upgrades to ensure payload contracts remain compatible.
- Reboot devices fully after OTA if Wi-Fi co-processor fails to come up post-reboot.

**Section sources**
- [tab5-hardware.yaml:6-7](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L6-L7)
- [CONTRIBUTING.md:15-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/CONTRIBUTING.md#L15-L20)
- [architecture.md:104-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L109)
- [troubleshooting.md:93-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L111)

### Expert Usage Patterns and Profiling Techniques
- Use the console overlay to monitor SRAM/PSRAM usage, loop times, and network status in real time.
- Profile animations by adjusting durations and amplitudes to balance perceived smoothness and CPU load.
- Inspect LVGL widget trees and style references to eliminate redundant allocations.
- Leverage C++ helpers for atomic updates to avoid partial redraws and flicker.
- Employ markers in automations to trace silent failures and validate conditions under real contexts.

**Section sources**
- [debugging.md:9-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L31)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)
- [architecture.md:104-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L109)
- [tab5_custom.cpp:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L26)

### Contribution Guidelines
- Read agent and cartography documents before opening PRs.
- Copy config templates and create secrets securely.
- Ensure compilation passes and perform clean builds when modifying includes.
- Follow branching and commit conventions.
- Document user-visible changes in changelog and avoid committing sensitive files.

**Section sources**
- [CONTRIBUTING.md:7-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/CONTRIBUTING.md#L7-L22)
- [CONTRIBUTING.md:24-56](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/CONTRIBUTING.md#L24-L56)