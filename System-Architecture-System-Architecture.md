# System Architecture

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document describes the Tab5 system architecture with a focus on its push-only data flow and modular YAML configuration. The device never initiates network requests; Home Assistant detects state changes and pushes updates via ESPHome API services, which are parsed and applied to LVGL widgets in a single pass. The design separates concerns across:
- LVGL UI layer (declarative pages and components)
- C++ logic layer (parsing, animations, color mapping, gesture handling)
- ESPHome framework (hardware, audio, Wi-Fi, OTA, API services)

The boot sequence initializes hardware, waits for Home Assistant connectivity, emits a connection event, and prepares LVGL and global state before accepting pushes. Data is packed as delimited strings to minimize network overhead and memory churn, then tokenized in C++ to update multiple widgets atomically.

**Section sources**
- [architecture.md:11-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L28)
- [0001-push-only-zero-polling.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L9-L17)

## Project Structure
The project uses a single entry-point ESPHome file that includes ten packages, each with a clear responsibility:
- UI tokens, hardware, diagnostics sensors, home automation sensors, API logic, styles, globals, scripts, LVGL layout, IMU, plus optional controls and alarm modules.

```mermaid
graph TB
A["tab5-ha-hmi.yaml<br/>Entry point"] --> B["tab5-ui-tokens.yaml"]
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
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Core Components
- Push endpoints: ESPHome API services receive payloads from Home Assistant and call C++ functions to parse and update LVGL.
- LVGL UI: Declarative pages and components define the dashboard and popups; gestures delegate to C++.
- C++ logic: Centralized helpers guard LVGL calls, tokenize payloads, manage animations, and compute colors.
- Globals: Shared state variables coordinate cross-component behavior and gate UI updates until boot completes.
- Hardware: Display, touch, audio, Wi-Fi co-processor, and peripherals configured via ESPHome.

Key responsibilities by component:
- tab5-api-logic.yaml: Service handlers for weather, climate, alerts, calendar, assistant responses, and more.
- tab5-lvgl.yaml: Page_main and game pages; gesture handling delegates to handle_swipe_gesture().
- tab5-globals.yaml: Global flags like boot_complete, conversation_mode, forecast_page_index, show_switches.
- tab5-hardware.yaml: MIPI-DSI display, st7123 touchscreen, I2S mic/speaker, ESP32-C6 hosted Wi-Fi, wake word.
- tab5_custom.h/.cpp: Tokenizers, LVGL helpers, animation primitives, color maps, central panel context.

**Section sources**
- [tab5-api-logic.yaml:11-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L100)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [tab5-hardware.yaml:9-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L36)
- [tab5_custom.h:16-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L95)
- [tab5_custom.cpp:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L25)

## Architecture Overview
The system follows a strict push-only paradigm:
- Home Assistant automations detect state changes and call ESPHome API services with payloads.
- The firmware parses payloads and updates LVGL widgets in one atomic pass.
- No polling from the device; CPU/network usage stays near zero when nothing changes.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant Logic as "C++ Logic"
participant LV as "LVGL UI"
HA->>ESP : "tab5_maj_previsions_jours_bulk(payload)"
ESP->>Logic : "parse_and_update_jours_bulk(payload)"
Logic->>LV : "refresh_daily_forecast(...)"
Logic-->>HA : "UI updated"
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)

**Section sources**
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)
- [0001-push-only-zero-polling.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L9-L17)

## Detailed Component Analysis

### Boot Sequence and Initialization Order
Boot priorities ensure safe initialization:
- Priority 700: Block for 1 second to allow GPIO expander stabilization before display reset.
- Priority 600: Resume LVGL, turn on backlight, set media player volume, enable amplifier, wait for HA API, emit connection event, set boot_complete, start wake word if enabled, initialize central panel context and weather slots, refresh alarms, start central rotator, prefetch calendar.

```mermaid
flowchart TD
Start(["Power On"]) --> Delay["delay(1000ms)<br/>Wait for PI4IOE5V6408"]
Delay --> LVGLResume["lvgl.resume + light.turn_on(backlight)"]
LVGLResume --> Volume["media_player.volume_set(1.0)"]
Volume --> Amp["switch.turn_on(speaker_enable)"]
Amp --> WaitAPI{"api.connected?"}
WaitAPI -- "Yes" --> Event["homeassistant.event(esphome.tab5_connected)"]
WaitAPI -- "No" --> Log["logger.log('HA unreachable')"]
Event --> BootDone["globals.set(boot_complete=true)"]
Log --> BootDone
BootDone --> WakeWord{"wake_word active?"}
WakeWord -- "Yes" --> MWStart["micro_wake_word.start()"]
WakeWord -- "No" --> MWStop["micro_wake_word.stop()"]
MWStart --> InitCtx["Initialize g_central_ctx & weather slots"]
MWStop --> InitCtx
InitCtx --> AlarmRefresh["alarm_refresh()"]
AlarmRefresh --> Rotator["central_rotator_auto()"]
Rotator --> Prefetch["calendar prefetch"]
Prefetch --> End(["Ready"))
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

### Push-Only Data Flow and Service Handlers
Each service handler validates inputs and calls C++ functions to parse and apply updates:
- Weather bulk updates: parse_and_update_heures_bulk / parse_and_update_jours_bulk
- Climate: update target/current/mode/preset/fan/swing and recolor icons
- Alerts: parse Meteo-France vigilance and HA alert slots
- Calendar: store month/day details and render if visible
- Assistant: set response text/image and open popup

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Svc as "ESPHome Services"
participant P as "Parser"
participant UI as "LVGL Widgets"
HA->>Svc : "tab5_maj_clim(target,current,mode,preset,fan,swing)"
Svc->>P : "Update globals and labels"
P->>UI : "Recolor climate icons via script"
UI-->>HA : "UI reflects new climate state"
```

**Diagram sources**
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)

**Section sources**
- [tab5-api-logic.yaml:41-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L100)
- [tab5-api-logic.yaml:200-285](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L285)
- [tab5-api-logic.yaml:375-425](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L425)

### Data Packing Strategy
Multi-valued datasets are serialized into delimited strings to reduce network calls and socket pressure:
- Daily/hourly forecasts use semicolon-delimited fields
- Meteo-France vigilance uses pipe-delimited fields
- Parsing uses strtok_r in a single pass; LVGL updates happen atomically

```mermaid
flowchart TD
In(["Payload string"]) --> Split["strtok_r split by delimiter"]
Split --> Map["Map fields to structs<br/>DayForecastData/HourForecastData"]
Map --> Update["refresh_*_forecast(...)"]
Update --> Done(["Widgets updated once"])
```

**Diagram sources**
- [0003-data-packing-delimited-strings.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L9-L17)
- [tab5-custom.cpp:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L25)

**Section sources**
- [0003-data-packing-delimited-strings.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L9-L17)
- [architecture.md:210-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L221)

### LVGL UI Layer and Gesture Handling
The dashboard is a single page with overlays and popups:
- Swipe gestures delegate to C++ for pagination and transitions
- Crossfade between forecast and switches layers
- Popups opened/closed with animations and scrim management

```mermaid
classDiagram
class LVGLPage {
+on_gesture()
+widgets[]
}
class CppLogic {
+handle_swipe_gesture()
+animate_crossfade_layers()
+animate_popup_open()
}
LVGLPage --> CppLogic : "delegates gestures/animations"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)

### C++ Logic Layer Responsibilities
Centralized logic ensures consistent UI updates and robust parsing:
- UTF-8 normalization and mojibake fixes
- Dismiss tracking for alerts/info
- Forecast slot structures and refresh functions
- Animation constants and helpers
- Central panel context synchronization

```mermaid
classDiagram
class CentralPanelCtx {
+planning_wrap
+rain_wrap
+alert_cont
+info_wrap
+ha_wrap[4]
+page_title_sub
+has_rain
+has_mf_alerts
+has_info
+has_ha[4]
+current_panel
}
class WeatherSlot {
+time_lbl
+temp_lbl
+prob_lbl
+icon_l1
+icon_l2
}
CentralPanelCtx --> WeatherSlot : "uses"
```

**Diagram sources**
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5_custom.h:62-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L81)

**Section sources**
- [tab5_custom.cpp:38-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L38-L101)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5_custom.h:258-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L300)

### Integration Patterns with Home Assistant
- Push-only: HA automations call ESPHome services with payloads
- Connection events: Device emits esphome.tab5_connected after boot
- Controls: Optional entities expose screen control to HA dashboards
- Audio pipeline: Media player format negotiated for optimal voice quality

**Section sources**
- [tab5-ha-hmi.yaml:94-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L116)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)

### Relationship Between UI Components and Service Handlers
- UI components declare widgets and gestures
- Service handlers parse payloads and call C++ functions
- C++ functions update specific widget IDs stored in global slot arrays
- Animations and transitions managed centrally

**Section sources**
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.h:86-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L86-L94)

## Dependency Analysis
The system has clear dependency boundaries:
- Entry point depends on all packages
- API logic depends on C++ logic
- LVGL depends on styles and globals
- Hardware configuration is independent but required by all

```mermaid
graph LR
Entry["tab5-ha-hmi.yaml"] --> API["tab5-api-logic.yaml"]
Entry --> LVGL["tab5-lvgl.yaml"]
Entry --> HW["tab5-hardware.yaml"]
Entry --> GLB["tab5-globals.yaml"]
API --> CPP["tab5_custom.h/.cpp"]
LVGL --> STY["tab5-styles.yaml"]
LVGL --> GLB
HW --> |Provides| API
HW --> |Provides| LVGL
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-api-logic.yaml:11-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L100)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Performance Considerations
- Push-only eliminates polling overhead
- Delimited-string payloads reduce network calls and socket pressure
- Fixed-size buffers prevent heap churn in hot paths
- PSRAM used for SDIO buffers and image decoding
- LVGL styles declared globally to minimize allocations
- Adaptive IMU polling reduces power at rest vs. active games

**Section sources**
- [0003-data-packing-delimited-strings.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L13-L17)
- [tab5-hardware.yaml:84-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L87)
- [architecture.md:104-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L110)

## Troubleshooting Guide
Common issues and mitigations:
- Black screen after software reboot: Blocking delay ensures GPIO expander stability
- API connections exhausted: Use bulk payloads to reduce connection count
- Stale screen state: Ensure HA automations fire correctly; device cannot self-catch up
- Memory pressure: Use fixed buffers and avoid std::string in parsing loops

**Section sources**
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [0001-push-only-zero-polling.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L13-L17)
- [0003-data-packing-delimited-strings.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L13-L17)

## Conclusion
The Tab5 system implements a robust push-only architecture with modular YAML configuration and clear separation between LVGL UI, C++ logic, and ESPHome framework. The design minimizes network overhead through delimited-string payloads, ensures reliable boot sequences, and provides resilient error handling. The technology stack leverages ESPHome ≥2026.7.0, LVGL 8.4, TensorFlow Lite Micro, and Wyoming protocol dependencies to deliver a responsive, offline-capable interface with rich interactive features.