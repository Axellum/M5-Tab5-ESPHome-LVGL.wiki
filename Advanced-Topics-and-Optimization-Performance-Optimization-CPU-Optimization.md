# CPU Optimization

<cite>
**Referenced Files in This Document**
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains how the Tab5 system is optimized for CPU efficiency and smooth user experience on an ESP32-P4 with LVGL. It covers:
- Push-only architecture benefits: zero polling overhead, event-driven processing, reduced network stack usage
- LVGL rendering optimizations: frame pacing, partial updates, efficient widget hierarchies
- Efficient data packing: delimited strings, binary-friendly parsing, compression considerations
- Interrupt handling, task scheduling, and background processing patterns
- CPU throttling strategies, power-aware processing, and performance monitoring via system metrics

## Project Structure
The system is organized into modular ESPHome packages that are composed by a single entry point. The key layers are:
- Hardware and peripherals (display, touch, audio, Wi-Fi co-processor)
- UI layout and pages (LVGL)
- API service handlers (push endpoints from Home Assistant)
- Central C++ logic (parsing, LVGL helpers, animations, state machines)
- Diagnostics and sensors (system metrics, SNTP, intervals)
- Scripts (reusable sequences, debounces, game lifecycle)
- IMU (adaptive polling for tilt input and tap-to-wake)

```mermaid
graph TB
HA["Home Assistant"] --> API["ESPHome API Services<br/>tab5_maj_*"]
API --> Logic["C++ Logic<br/>tab5_custom.cpp"]
Logic --> LVGL["LVGL UI<br/>tab5-lvgl.yaml"]
HW["Hardware Config<br/>tab5-hardware.yaml"] --> LVGL
Diag["Diagnostics<br/>tab5-sensors-diagnostics.yaml"] --> LVGL
Scripts["Scripts<br/>tab5-scripts.yaml"] --> LVGL
IMU["IMU<br/>tab5-imu.yaml"] --> Logic
Globals["Globals<br/>tab5-globals.yaml"] --> Logic
```

**Diagram sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5_custom.cpp:339-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L569)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-hardware.yaml:116-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L167)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [architecture.md:19-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L163)

## Core Components
- Push-only API layer: Home Assistant calls ESPHome services to push payloads; device remains reactive with no polling.
- Central C++ parser and LVGL helpers: tokenizes bulk payloads, guards LVGL calls, animates icons, refreshes forecast widgets.
- LVGL page model: single-page dashboard with layered overlays and separate fullscreen game pages; styles centralized to reduce allocations.
- Adaptive IMU: dynamic update interval based on active game context; internal axes avoid saturating HA.
- Diagnostics and intervals: periodic updates for console metrics; SNTP drives clock/date without HA dependency.
- Scripts: debounce interactions, manage popups, orchestrate central rotator, and control game open/close lifecycle.

**Section sources**
- [architecture.md:82-124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L124)
- [tab5_custom.cpp:339-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L569)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)

## Architecture Overview
The system uses a push-only data flow: Home Assistant detects changes and invokes ESPHome API services with compact payloads. The firmware parses them once and updates LVGL atomically. This eliminates polling loops, reduces TCP socket pressure, and keeps CPU idle when nothing changes.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API Service"
participant CPP as "C++ Parser<br/>tab5_custom.cpp"
participant LV as "LVGL UI<br/>tab5-lvgl.yaml"
HA->>API : "tab5_maj_previsions_jours_bulk(payload)"
API->>CPP : "parse_and_update_jours_bulk()"
CPP-->>LV : "refresh_daily_forecast() + icon roll-in"
Note over HA,CPP : "One network call replaces N per-field calls"
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:384-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L532)
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)

**Section sources**
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

## Detailed Component Analysis

### Push-Only Data Flow and Network Efficiency
- Zero polling: Device never requests state; all updates are pushed from Home Assistant automations.
- Traffic pacing: Automations insert delays between service blocks and within loops to prevent TCP socket exhaustion alongside I2S audio streams.
- Payload contract: Delimited strings carry multi-value datasets; parsers use fixed-size buffers and strtok_r to avoid heap churn.

```mermaid
flowchart TD
Start(["Push Received"]) --> Validate["Validate payload length"]
Validate --> |OK| Parse["Tokenize with strtok_r"]
Validate --> |Too long| Drop["Drop to avoid OOM"]
Parse --> Update["Update structs and LVGL widgets"]
Update --> End(["Done"])
Drop --> End
```

**Diagram sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)

**Section sources**
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)

### LVGL Rendering Optimizations
- Single-page dashboard: All home automation features live on one 1280×720 page; games use dedicated fullscreen pages marked skip to avoid swipe navigation overhead.
- Partial updates: Only changed icons animate; temperature/humidity labels update without full redraws; crossfade transitions hide/show layers instead of recreating widgets.
- Style reuse: Global style definitions minimize PSRAM allocations; inline styles avoided across 80+ widgets.
- Gesture delegation: Swipe pagination delegated to C++ to keep YAML declarative and reduce runtime decisions in UI code.

```mermaid
classDiagram
class LVGLPage {
+id : page_main
+on_gesture()
+widgets[]
}
class CentralCard {
+planning_wrap
+rain_wrap
+alert_cont
+info_wrap
+ha_wrap[4]
}
class ForecastLayers {
+layer_forecast_daily
+layer_forecast_hourly
+pagination_container
}
LVGLPage --> CentralCard : "contains"
LVGLPage --> ForecastLayers : "contains"
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

### Efficient Data Packing and Parsing
- Delimited strings: Multi-value datasets serialized into semicolon-delimited strings; each item further split by pipe delimiters.
- In-place parsing: Fixed-size char buffers and strtok_r avoid std::string allocations in hot paths.
- Atomic updates: After parsing, LVGL updates occur in a single pass, preventing intermediate redraws.

```mermaid
flowchart TD
A["Receive payload"] --> B["Copy to fixed buffer"]
B --> C{"Length OK?"}
C --> |No| D["Log error and drop"]
C --> |Yes| E["strtok_r(';') loop"]
E --> F["strchr('|') split fields"]
F --> G["Write to DayForecastData/HourForecastData"]
G --> H["refresh_*_forecast() once"]
```

**Diagram sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)

**Section sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)

### Interrupt Handling and Background Processing
- Touch interrupt: Touchscreen uses an interrupt pin; polling stops after ISR attachment, reducing CPU wake-ups.
- Tap-to-wake: IMU acceleration Z triggers backlight on tap with debounce; internal axes avoid HA traffic.
- Interval-based tasks: Central rotator, diagnostics, and IMU adaptive polling run on intervals, not busy loops.

```mermaid
sequenceDiagram
participant IMU as "BMI270 IMU"
participant ESP as "ESPHome Scheduler"
participant CB as "on_value callback"
participant UI as "Backlight / Games"
IMU-->>ESP : "acceleration_z value"
ESP->>CB : "Invoke callback"
CB->>UI : "Tap-to-wake -> turn_on backlight"
CB->>UI : "Forward ax/ay/az to game engines"
```

**Diagram sources**
- [tab5-hardware.yaml:130-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L149)
- [tab5-imu.yaml:32-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L87)

**Section sources**
- [tab5-hardware.yaml:130-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L149)
- [tab5-imu.yaml:32-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L87)

### Task Scheduling and Game Lifecycle
- lv_timer lifecycle: Games create timers on open and destroy on close; zero CPU cost when inactive.
- Pre-allocated LVGL pool: Sprites and labels created once, then recycled via show/hide and set_pos.
- Adaptive IMU polling: Switches between 10 Hz at rest and 30 Hz during tilt-controlled games.

```mermaid
flowchart TD
Open["Game open()"] --> Create["Create lv_timer"]
Create --> Pool["Reuse pre-allocated LVGL objects"]
Pool --> Loop["Game loop runs while open"]
Loop --> Close["Game close()"]
Close --> Destroy["Destroy lv_timer"]
```

**Diagram sources**
- [architecture.md:224-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L236)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

**Section sources**
- [architecture.md:224-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L236)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

### CPU Throttling and Power-Aware Processing
- Display update strategy: MIPI display configured with update_interval: never and auto_clear disabled; LVGL controls redraws explicitly.
- Backlight control: Light component pauses/resumes LVGL on off/on; tap-to-wake reactivates display efficiently.
- IMU adaptive rate: Lower poll rate when idle; higher rate only when tilt input is needed.
- Heartbeat and timeouts: OTA safe mode and reboot timeout guard against zombie states without constant polling.

**Section sources**
- [tab5-hardware.yaml:116-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L167)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)

### Performance Monitoring Through System Metrics
- Console diagnostics: Uptime, RSSI, core temperature, free RAM, loop time updated periodically when console visible.
- SNTP-driven clock: Date/time updates independent of HA; avoids extra network calls.
- Intervals: 2–5–60 second intervals balance responsiveness and CPU usage.

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)

## Dependency Analysis
Key dependencies and coupling:
- API services depend on C++ parsing functions; any change to payload format requires coordinated updates.
- LVGL depends on global style IDs and centralized helpers; direct lv_* calls are funneled through tab5_custom.cpp.
- Scripts coordinate UI flows and debounce actions; they rely on globals for shared state.
- IMU callbacks feed multiple game namespaces; adaptive polling minimizes unnecessary work.

```mermaid
graph LR
API["tab5-api-logic.yaml"] --> CPP["tab5_custom.cpp"]
CPP --> LVGL["tab5-lvgl.yaml"]
SCRIPTS["tab5-scripts.yaml"] --> LVGL
IMU["tab5-imu.yaml"] --> CPP
DIAG["tab5-sensors-diagnostics.yaml"] --> LVGL
GLOBALS["tab5-globals.yaml"] --> CPP
```

**Diagram sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5_custom.cpp:339-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L569)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5_custom.cpp:339-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L569)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Performance Considerations
- Avoid polling: Rely on push events; do not add pull cycles unless absolutely necessary.
- Batch updates: Use bulk payloads and atomic LVGL refresh to minimize redraws.
- Reuse resources: Pre-allocate LVGL objects; recycle via visibility toggles rather than reallocating.
- Minimize allocations: Use fixed buffers and strtok_r; avoid std::string in hot paths.
- Throttle sensors: Publish only diagnostic IMU values at low rates; keep high-rate axes internal.
- Control display updates: Explicit redraws with update_interval: never; leverage LVGL’s dirty region optimization.
- Debounce inputs: Group rapid gestures into single HA calls to reduce network and CPU load.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- API connections exhausted: Caused by too many small service calls; prefer bulk payloads and paced pushes.
- Black screen after software restart: Ensure blocking delay before display reset pin activation; verify GPIO expander stabilization.
- Stale state: If an automation fails to fire, the device cannot self-catch up; ensure HA-side guards and continue_on_error.
- Audio glitches: Speaker ring buffer duration tuned to avoid gaps; microphone gain moved to analog stage to improve SNR.

**Section sources**
- [0003-data-packing-delimited-strings.md:13-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L13-L18)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)

## Conclusion
Tab5 achieves high CPU efficiency and smooth UI through a disciplined push-only architecture, compact data packing, and careful LVGL management. Adaptive IMU polling, interval-based tasks, and robust diagnostics provide responsive behavior while conserving power. Following these patterns ensures scalable performance on constrained embedded hardware.

[No sources needed since this section summarizes without analyzing specific files]