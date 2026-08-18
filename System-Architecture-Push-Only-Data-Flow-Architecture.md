# Push-Only Data Flow Architecture

<cite>
**Referenced Files in This Document**
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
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
This document explains the push-only data flow architecture used by the Tab5 system to eliminate polling overhead on the embedded device. Instead of the device periodically requesting state, Home Assistant detects changes and pushes updates directly to the device via ESPHome API services named tab5_maj_*. The firmware is purely reactive: it receives payloads, parses them efficiently, and updates the LVGL UI.

Key benefits for embedded devices include:
- Near-zero CPU and network usage when nothing changes (no polling cycles, no Wi-Fi radio wake-ups).
- Reduced socket pressure on the ESP32-P4 by sending compact, delimited strings instead of many small service calls.
- Improved battery life through minimized radio activity and processing.
- Predictable UI responsiveness because updates are batched and paced to avoid overwhelming the TCP stack while audio streams run concurrently.

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [architecture.md:191-223](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L223)

## Project Structure
The push-only architecture spans two sides:
- Home Assistant side: automations/scripts detect state changes, build compact payloads, and call ESPHome services.
- Device side (ESPHome): service handlers receive payloads, parse them in C++, and update LVGL widgets.

```mermaid
graph TB
HA["Home Assistant<br/>Automations & Scripts"] --> SVC["ESPHome API Services<br/>tab5_maj_*"]
SVC --> PARSER["C++ Parser<br/>tab5_custom.cpp"]
PARSER --> LVGL["LVGL UI Updates"]
BOOT["Boot Sequence<br/>tab5-ha-hmi.yaml"] --> GLOBALS["Globals & Context<br/>tab5-globals.yaml"]
GLOBALS --> LVGL
```

**Diagram sources**
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [architecture.md:191-223](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L223)

## Core Components
- ESPHome API services: Define endpoints that accept payloads from Home Assistant and invoke C++ lambdas to process data and update the UI.
- C++ parser layer: Centralized logic in tab5_custom.cpp that tokenizes payloads and updates LVGL widgets safely.
- Globals and context: Shared state variables initialized at boot to coordinate UI components and ensure safe operations before LVGL is ready.
- Health and recovery: Boot-time safeguards and automatic reboot behavior when Home Assistant is unreachable for extended periods.

Examples of service handlers include:
- Weather forecasts (hourly/daily bulk), weather alerts, climate status, calendar month/day details, HA alerts, and voice assistant responses.

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)
- [tab5-globals.yaml:59-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L59-L148)
- [tab5-ha-hmi.yaml:17-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L17-L21)

## Architecture Overview
The end-to-end flow from a Home Assistant state change to LVGL UI updates:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Auto as "Automation/Script"
participant ESP as "ESPHome API Service"
participant CPP as "C++ Parser"
participant UI as "LVGL UI"
HA->>Auto : "State change detected"
Auto->>ESP : "Call esphome.tab5_maj_* with payload"
ESP->>CPP : "Lambda invokes parser function"
CPP->>UI : "Update labels, icons, colors"
Note over HA,UI : "Traffic pacing : 1s between service blocks,<br/>150ms within forecast loops"
```

**Diagram sources**
- [architecture.md:191-223](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L223)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:786-828](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L786-L828)

## Detailed Component Analysis

### ESPHome API Services (tab5_maj_*)
Service handlers receive payloads and delegate to C++ functions. They also perform light validation and trigger UI refreshes. Examples:
- Forecast bulk updates: parse_and_update_heures_bulk / parse_and_update_jours_bulk followed by LVGL refresh routines.
- Climate updates: set globals and recolor UI via scripts.
- Calendar updates: store month/day data and re-render if the popup is visible.
- Alerts and info text: parse delimited strings and update slots or banners.

```mermaid
flowchart TD
Start(["Service Received"]) --> Validate["Validate payload length/format"]
Validate --> Parse["Call C++ parser"]
Parse --> UpdateGlobals["Set globals/context"]
UpdateGlobals --> RefreshUI["Refresh LVGL widgets"]
RefreshUI --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-api-logic.yaml:426-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L529)

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)

### C++ Parser Layer (tab5_custom.cpp)
Centralized parsing and UI updates:
- Tokenizes delimited payloads using fixed-size buffers to avoid heap churn.
- Normalizes UTF-8 text and handles mojibake.
- Updates LVGL widgets only after validating pointers and ensuring boot completion.
- Manages central panel visibility and alert slots based on parsed data.

```mermaid
classDiagram
class Parser {
+parse_and_update_jours_bulk(payload)
+parse_and_update_heures_bulk(payload)
+parse_and_update_ha_alerts_bulk(payload, slots, ctx, fonts, store)
+normalize_text_utf8(in) string
}
class LVGL {
+update_labels()
+set_colors()
+refresh_forecast_page_title_ui(...)
}
Parser --> LVGL : "updates"
```

**Diagram sources**
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)
- [tab5_custom.cpp:786-828](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L786-L828)

**Section sources**
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)
- [tab5_custom.cpp:786-828](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L786-L828)

### Globals and Context (tab5-globals.yaml)
Shared state ensures consistent UI behavior across handlers:
- Forecast page index, current central panel, alert flags, and UI visibility toggles.
- Boot completion flag prevents premature LVGL calls during initialization.
- Alarm and assistant popup states coordinate background tasks and overlays.

```mermaid
graph LR
G["Globals<br/>tab5-globals.yaml"] --> H["Handlers<br/>tab5-api-logic.yaml"]
G --> U["UI State<br/>LVGL"]
```

**Diagram sources**
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)

**Section sources**
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)

### Boot and Recovery (tab5-ha-hmi.yaml)
Boot sequence includes:
- Delay to stabilize display hardware before LVGL resumes.
- Wait for API connection and emit events to Home Assistant.
- Initialize global contexts and pre-fetch calendar data for instant popup rendering.
- Automatic reboot timeout when no API client connects for an extended period.

```mermaid
flowchart TD
Boot["on_boot"] --> Delay["Delay for GPIO expander"]
Delay --> Resume["lvgl.resume + backlight"]
Resume --> Connect{"API connected?"}
Connect -- Yes --> Event["Emit event to HA"]
Connect -- No --> Log["Log unavailability"]
Event --> Init["Initialize globals & context"]
Init --> Prefetch["Pre-fetch calendar"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

### Home Assistant Calendar Push (tab5_calendar.yaml)
Scripts compute calendar codes and times, then push to the device:
- Month view: builds bitmask per day and time ranges; sends via service call.
- Day detail: compiles lines for holidays, work hours, appointments, birthdays; sends via service call.

```mermaid
sequenceDiagram
participant UI as "Calendar Popup"
participant Script as "HA Script"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
UI->>Script : "Request month/day data"
Script->>ESP : "Call tab5_maj_calendrier_mois/jour"
ESP->>FW : "Store data & render if visible"
```

**Diagram sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_api_logic_yaml:481-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L529)

**Section sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_api_logic_yaml:481-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L529)

### Health Monitoring and Error Handling (tab5_health.yaml)
Guard automations monitor:
- Primary instance active flag: alerts if push automation gating is off.
- Unexpected reboots: detects uptime drops and notifies.
- ESPHome API connectivity: alerts if disconnected for more than 2 minutes.

```mermaid
flowchart TD
Monitor["Monitor Entities"] --> CheckPrimary{"is_primary_active ON?"}
CheckPrimary -- No --> AlertPrimary["Notify primary inactive"]
CheckPrimary -- Yes --> CheckAPI{"API connected?"}
CheckAPI -- No --> AlertAPI["Notify API disconnected"]
CheckAPI -- Yes --> OK["Normal operation"]
```

**Diagram sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Dependency Analysis
The push-only architecture creates clear dependencies:
- Automations depend on entity states and scripts to build payloads.
- ESPHome services depend on C++ parsers to interpret payloads.
- LVGL depends on globals and boot completion to avoid crashes.
- Health monitoring depends on diagnostics entities to surface issues.

```mermaid
graph TB
Auto["HA Automations"] --> Payload["Payload Builder"]
Payload --> Service["ESPHome Services"]
Service --> Parser["C++ Parser"]
Parser --> UI["LVGL UI"]
Health["Health Monitors"] --> Notify["Notifications"]
Boot["Boot Sequence"] --> Globals["Globals"]
Globals --> UI
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:786-828](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L786-L828)
- [tab5-health_yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-ha-hmi_yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

## Performance Considerations
- Traffic pacing: Insert 1-second delays between service blocks and 150-millisecond delays within forecast loops to prevent TCP socket exhaustion alongside I2S audio streaming.
- Data packing: Use single delimited strings for multi-value datasets to reduce network round-trips and enable atomic UI updates.
- Memory efficiency: Fixed-size buffers and in-place tokenization avoid heap churn in hot paths.
- Reboot timeout: Extended reboot_timeout reduces unnecessary reboots during HA downtime while maintaining safety against zombie states.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Missing weather/planning/climate data despite online status: check shared automation gate flags and ensure guard automations are enabled.
- ESPHome API connections exhausted: close orphaned CLI sessions holding connections.
- Device reboots every ~15–20 minutes when HA is unreachable: adjust reboot_timeout to avoid cycling during long outages.
- Black screen after software reboot: ensure display reset delay is present before LVGL resume.

**Section sources**
- [troubleshooting.md:23-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L30)
- [troubleshooting.md:73-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L90)
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)

## Conclusion
The push-only architecture eliminates polling overhead by making Home Assistant the sole driver of data updates. Compact payloads, paced service calls, and efficient C++ parsing minimize network and CPU usage while keeping the LVGL UI responsive. Health monitoring and robust boot sequences provide resilience against Home Assistant outages and unexpected reboots. This design is well-suited for embedded devices where power and resources are constrained.

[No sources needed since this section summarizes without analyzing specific files]