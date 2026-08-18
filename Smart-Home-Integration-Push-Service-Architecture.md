# Push Service Architecture

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the push-only service architecture that keeps Home Assistant and the Tab5 device synchronized in near real time without any polling from the device. It focuses on how ESPHome API services are declared, how payloads are parsed, and how C++ lambdas execute to update the UI efficiently. It also covers data flow from Home Assistant state changes through automations to device updates, payload formats, compression techniques, debouncing strategies, error handling, and retry considerations.

## Project Structure
The system is organized around a single entry point that includes multiple ESPHome packages. The most relevant package for this architecture is tab5-api-logic.yaml, which defines all push endpoints (services) that Home Assistant calls. Supporting files include:
- Decision documents describing the push-only paradigm and payload packing strategy
- Health monitoring automations that detect failures and alert operators
- Alert management scripts and automations that coordinate dismissals and rotation panels
- C++ declarations that implement parsing and UI updates

```mermaid
graph TB
HA["Home Assistant<br/>Automations"] --> API["ESPHome API Services<br/>tab5_maj_*"]
API --> PARSER["C++ Parsers<br/>parse_and_update_*"]
PARSER --> LVGL["LVGL UI Updates"]
subgraph "Device"
API
PARSER
LVGL
end
```

**Diagram sources**
- [architecture.md:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L16)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

**Section sources**
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)

## Core Components
- ESPHome API services: Each service handler receives parameters or a serialized payload, validates it, and invokes a C++ function to parse and apply changes to the UI.
- C++ parsers and helpers: Implement tokenization, color mapping, animation, and safe LVGL updates with null guards.
- Global state: Shared variables track current UI state, forecast pages, climate modes, and flags used by handlers and scripts.
- Health and alerts: Home Assistant health automations monitor connection status and unexpected reboots; alert scripts manage dismissal and rotation.

Key responsibilities:
- Registration of services via YAML under api.services
- Parameter extraction and payload parsing in lambdas
- Delegation to C++ functions for robust processing and UI updates
- Centralized global state to avoid redundant logic across handlers

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.h:16-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L94)
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)

## Architecture Overview
The architecture follows a strict one-way data flow: Home Assistant detects state changes and pushes them to the device via ESPHome API services. The device never initiates requests to poll for state. This eliminates unnecessary network traffic and CPU usage when nothing changes.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant L as "Lambda Handler"
participant C as "C++ Parser"
participant UI as "LVGL UI"
HA->>ESP : "esphome.tab5_maj_*" with payload
ESP->>L : "service handler"
L->>C : "parse_and_update_*()"
C-->>UI : "update labels/icons/colors"
UI-->>HA : "device reflects latest state"
```

**Diagram sources**
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)

## Detailed Component Analysis

### ESPHome Service Handlers in tab5-api-logic.yaml
Service registration and execution model:
- Each service is declared under api.services with typed variables (e.g., payload string, mode strings).
- The then block executes a lambda that performs validation and delegates to C++ functions.
- Lambdas guard against uninitialized UI elements and ensure updates only occur after boot completion and API connectivity checks.

Examples covered:
- Weather forecasts (hourly and daily bulk updates)
- Climate state updates (target temperature, current temperature, HVAC mode, preset, fan, swing)
- Météo-France weather alerts (vigilance levels and icons)
- Rain intensity visualization (per-slot bar heights and colors)
- Central info panel text updates (with color and metadata)
- Voice assistant responses (text and optional image URL)
- Home Assistant alerts bulk updates (slots, context synchronization)
- Calendar month/day detail updates (cached rendering)

```mermaid
flowchart TD
Start(["Service Received"]) --> Validate["Validate inputs / globals"]
Validate --> Parse{"Payload type?"}
Parse --> |Weather bulk| WParse["parse_and_update_heures_bulk/jours_bulk"]
Parse --> |Climate| CUpdate["Set clim globals + recolor script"]
Parse --> |Alerts MF| MFParse["Strtok_r split fields"]
Parse --> |Rain| RUpdate["Map intensity to color/height"]
Parse --> |Info text| IUpdate["update_info_text_ui"]
Parse --> |Voice| VUpdate["assist_set_response + open popup"]
Parse --> |HA Alerts| HAParse["parse_and_update_ha_alerts_bulk"]
Parse --> |Calendar| CalUpdate["cal_store_month_data / cal_render_day_detail"]
WParse --> UI["LVGL refresh"]
CUpdate --> UI
MFParse --> UI
RUpdate --> UI
IUpdate --> UI
VUpdate --> UI
HAParse --> UI
CalUpdate --> UI
UI --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)

### Data Flow from Home Assistant State Changes to Device Updates
- Home Assistant automations detect state changes and call specific ESPHome services with payloads.
- The ESPHome service handler runs a lambda that parses the payload and updates global state or directly modifies UI widgets.
- For complex datasets, payloads are compressed into delimited strings to minimize network calls and reduce socket pressure.
- The C++ layer tokenizes payloads in a single pass and applies atomic UI updates to avoid intermediate redraws.

```mermaid
sequenceDiagram
participant HA as "Home Assistant Automation"
participant SVC as "ESPHome Service"
participant L as "Lambda"
participant CPP as "C++ Parser"
participant UI as "LVGL"
HA->>SVC : "tab5_maj_previsions_jours_bulk(payload)"
SVC->>L : "execute lambda"
L->>CPP : "parse_and_update_jours_bulk(payload)"
CPP-->>UI : "refresh_daily_forecast(...)"
UI-->>HA : "Device shows updated forecast"
```

**Diagram sources**
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

**Section sources**
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)

### Payload Serialization Formats and Compression Techniques
- Delimited-string payloads replace per-field service calls. A single string encodes multiple values using semicolons or pipes depending on the dataset.
- Examples:
  - Daily forecast: semicolon-delimited records containing day index, condition, min/max temperatures, etc.
  - Hourly forecast: similar structure with hour text, condition, temperature, precipitation.
  - Météo-France vigilance: pipe-delimited fields for rain, wind, flood, storms, snow/ice, cold, waves/submersion, heatwave, avalanches.
  - Home Assistant alerts: semicolon-delimited slots with fields separated by pipes.
- Parsing uses strtok_r-based tokenization in fixed-size buffers to avoid heap churn and ensure safety.
- Atomic UI updates prevent flicker and reduce repaint overhead.

```mermaid
flowchart TD
Build["Build payload string<br/>('field;field;...')"] --> Send["Send via ESPHome service"]
Send --> Receive["Receive on device"]
Receive --> Tokenize["Tokenize with strtok_r"]
Tokenize --> Apply["Apply to UI atomically"]
Apply --> Done["Complete"]
```

**Diagram sources**
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

**Section sources**
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### Debouncing Mechanisms to Prevent Network Flooding
- Traffic pacing on the Home Assistant side inserts delays between service blocks and within loops to avoid overwhelming the device’s TCP stack while audio streams are active.
- ESPHome scripts provide debounced actions for volume, brightness, and climate interactions to limit the number of service calls during rapid user gestures.
- These measures reduce socket contention and prevent UI jank caused by excessive updates.

```mermaid
flowchart TD
Trigger["Rapid state change or gesture"] --> Debounce["Debounce timer (ms)"]
Debounce --> Coalesce{"Multiple events?"}
Coalesce --> |Yes| Merge["Merge into single update"]
Coalesce --> |No| Send["Send service call"]
Merge --> Send
Send --> Device["Device processes once"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [architecture.md:167-169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L167-L169)
- [architecture.md:206-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L206-L207)

### Error Handling for Failed Connections and Retry Logic
- Health automations monitor:
  - Primary instance activity (if disabled, pushes stop silently)
  - Unexpected reboots (uptime drops)
  - ESPHome API disconnection (off/unavailable for extended periods)
- Notifications and persistent alerts inform operators of issues.
- Device-side reboot_timeout prevents zombie states but can cycle reboots if HA is unreachable; configured conservatively to balance usability and safety.
- No automatic retry logic exists on the device; reliability depends on HA-side guards and notifications.

```mermaid
flowchart TD
Monitor["Health monitors"] --> Detect{"Issue detected?"}
Detect --> |Primary off| NotifyA["Notify operator"]
Detect --> |Reboot| NotifyB["Notify operator"]
Detect --> |API off| NotifyC["Notify operator"]
NotifyA --> End
NotifyB --> End
NotifyC --> End
```

**Diagram sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

### Custom Service Implementations and Payload Specifications
- Weather forecasts:
  - Hourly bulk: payload contains hourly slots with time, condition, temperature, precipitation.
  - Daily bulk: payload contains day records with indices, conditions, min/max temps, work hours.
- Climate states:
  - Parameters include target temperature, current temperature, HVAC mode, preset, fan mode, swing mode.
  - Globals are set and a centralized recolor script is executed to reflect state visually.
- Weather alerts:
  - Pipe-delimited fields for various hazards; UI maps severity to colors and icons.
- Rain intensity:
  - Per-slot updates map intensity levels to colors and bar heights; presence of any non-empty slot sets a rain flag.
- Central info panel:
  - Text and color updates with metadata for dismissal tracking.
- Voice assistant response:
  - Markdown text and optional image URL; opens popup automatically.
- Home Assistant alerts:
  - Bulk payload updates up to four slots with IDs and visibility flags; central panel context synchronized.
- Calendar:
  - Month payload includes codes, hours, and details; cached and rendered if visible.
  - Day detail payload provides lines for the selected date.

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.h:16-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L94)

### Performance Optimization Strategies
- Single-page LVGL layout reduces navigation overhead and simplifies state transitions.
- Global style definitions minimize allocations by referencing shared styles instead of inline styles per widget.
- Delimited-string payloads reduce network round-trips and socket pressure.
- Fixed-size buffers and strtok_r parsing avoid heap churn in hot paths.
- Animations tuned for short durations and small offsets reduce repaint costs.
- Adaptive IMU polling adjusts frequency based on interaction state to save CPU when idle.

**Section sources**
- [architecture.md:104-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L127)
- [architecture.md:224-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L237)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)

## Dependency Analysis
The push-only architecture creates clear dependencies:
- Home Assistant automations depend on entity states and templates to build payloads.
- ESPHome services depend on C++ parsers and LVGL UI components.
- Health automations depend on device sensors and binary sensors to detect issues.
- Alert scripts depend on input texts and automation triggers to manage dismissed items.

```mermaid
graph LR
HA_Auto["HA Automations"] --> SVC["ESPHome Services"]
SVC --> CPP["C++ Parsers"]
CPP --> UI["LVGL UI"]
Health["Health Monitors"] --> Notif["Notifications"]
Alerts["Alert Scripts"] --> Rotator["Central Panel"]
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)

## Performance Considerations
- Use bulk payloads to minimize network calls and reduce socket contention.
- Debounce rapid user interactions to coalesce updates.
- Keep animations short and subtle to reduce repaint overhead.
- Avoid inline styles; use global style references to minimize memory allocations.
- Monitor device uptime and API connectivity to proactively address issues.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- ESPHome API connections exhausted: Close lingering CLI sessions that hold connections; check for orphaned processes.
- Device reboots due to no API client connected: Adjust reboot_timeout to balance safety and usability; understand that 0s can leave the device mute until physical intervention.
- Black screen after OTA due to Wi-Fi co-processor link failure: Serial console reveals repeated errors; requires hardware reset or recovery steps.

Operational safeguards:
- Health automations notify about primary instance inactivity, unexpected reboots, and API disconnections.
- Alert scripts manage dismissal and cleanup of obsolete entries.

**Section sources**
- [troubleshooting.md:73-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L105)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

## Conclusion
The push-only architecture ensures efficient, responsive communication between Home Assistant and the Tab5 device by eliminating polling and centralizing updates through ESPHome API services. Payload compression, debouncing, and careful error handling maintain performance and reliability. The design balances minimal network usage with near-real-time UI updates, while health monitoring and alert management provide operational visibility and resilience.

[No sources needed since this section summarizes without analyzing specific files]