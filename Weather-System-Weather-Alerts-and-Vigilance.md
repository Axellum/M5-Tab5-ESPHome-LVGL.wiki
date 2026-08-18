# Weather Alerts and Vigilance

<cite>
**Referenced Files in This Document**
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_api_logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [scenarios.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py)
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
This document explains how the system integrates official Météo-France vigilance alerts into the Tab5 device’s rotating information card, how alert data is classified and color-coded, and how notifications are handled when severe weather is detected. It also covers configuration options for thresholds and preferences, fallback behavior when weather data is unavailable, and performance considerations for processing large volumes of weather alerts efficiently on embedded hardware.

## Project Structure
The weather alert and vigilance system spans Home Assistant (HA) and the ESPHome firmware:
- HA side: packages and automations that read official weather entities, build compact payloads, and push updates to the device.
- Firmware side: API services that parse payloads, update UI panels, and manage rotation of the central card.

```mermaid
graph TB
subgraph "Home Assistant"
A["Weather entity<br/>sensor.*_weather_alert"]
B["Template sensors<br/>(phrase_prochaine_pluie, etc.)"]
C["Automations<br/>(push alerts/info)"]
D["Dismiss state<br/>input_text.tab5_alerts_dismissed"]
end
subgraph "ESPHome Device"
E["API service<br/>tab5_maj_alerte_meteo_france"]
F["Central panel rotator<br/>(planning/rain/alerts/info)"]
G["UI slots<br/>alert icons + info text"]
end
A --> C
B --> C
C --> E
E --> F
F --> G
D --> C
```

**Diagram sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)

**Section sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)

## Core Components
- Alert payload builder in HA: collects the next rain phrase and all Météo-France vigilance levels per hazard type, plus an overall level, into a pipe-delimited string.
- Firmware alert processor: parses the payload, sets date color based on overall level, filters active hazards, and renders up to four alert icons with severity-based colors.
- Central card rotation: includes planning (always), rain (when present), weather alerts (when present), and info panel (when present).
- Dismiss management: local and remote tracking of dismissed alerts to avoid re-displaying stale items.

Key responsibilities:
- HA automations: trigger on changes to weather entities or dismiss state; call the firmware service with a compact payload.
- Firmware API: map vigilance levels to UI colors and visibility flags; update the central panel accordingly.
- Health monitoring: detect prolonged outages or unexpected reboots and notify operators.

**Section sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)

## Architecture Overview
The flow begins with official Météo-France vigilance data in HA. An automation builds a concise payload and pushes it to the device via an ESPHome API service. The firmware parses the payload, updates the central card’s alert panel, and adjusts the date color according to the overall vigilance level. If no alerts are active, the rotation continues with other panels.

```mermaid
sequenceDiagram
participant WF as "Météo-France Entity"
participant HA as "HA Automation"
participant FW as "ESPHome API Service"
participant UI as "Central Panel Rotator"
WF-->>HA : State changes (overall + per-hazard levels)
HA->>FW : tab5_maj_alerte_meteo_france(payload)
FW->>FW : Parse payload (phrase, overall, hazards)
FW->>UI : Update date color by overall level
FW->>UI : Render active hazard icons (up to 4)
UI-->>UI : Rotate among planning/rain/alerts/info
```

**Diagram sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)

## Detailed Component Analysis

### Alert Classification and Color Coding
- Overall vigilance level drives the date color under the clock: default/green if none, pale yellow/orange/pale red for jaune/orange/rouge.
- Per-hazard icons are colored by their own severity: yellow (vigilance jaune), orange, or red (vigilance rouge). Green (“Vert”) and unknown values are filtered out.
- Supported hazard types include wind, flooding, storms, rain-flooding, snow/ice, cold, waves/submersion, heatwave, and avalanches.

Implementation highlights:
- HA automation constructs a pipe-delimited payload including the next rain phrase, overall level, and per-hazard levels.
- Firmware maps each hazard to an icon and applies severity-based coloring. Up to four active hazards are shown.

```mermaid
flowchart TD
Start(["Receive payload"]) --> Parse["Parse fields:<br/>rain phrase, overall, hazards"]
Parse --> DateColor{"Overall level?"}
DateColor --> |Jaune| SetYellow["Set date color to yellow"]
DateColor --> |Orange| SetOrange["Set date color to orange"]
DateColor --> |Rouge| SetRed["Set date color to red"]
DateColor --> |None| KeepDefault["Keep default color"]
Parse --> FilterHazards["Filter hazards:<br/>ignore 'Vert'/'unknown'/empty"]
FilterHazards --> MapIcons["Map to icons + severity"]
MapIcons --> LimitSlots{"Active count ≤ 4?"}
LimitSlots --> |Yes| Show["Show icons with severity color"]
LimitSlots --> |No| Truncate["Truncate to 4 slots"]
Show --> End(["Update UI"])
Truncate --> End
SetYellow --> End
SetOrange --> End
SetRed --> End
KeepDefault --> End
```

**Diagram sources**
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)

**Section sources**
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)

### Integration with Home Assistant Weather Entities
- The automation triggers on changes to the department weather alert entity and related template sensors.
- It reads the overall alert level and per-hazard attributes to build the payload.
- It calls the firmware service to update the device immediately upon changes.

Configuration notes:
- Replace placeholder entity names with your actual department sensor identifiers.
- Ensure the automation runs with low latency; use queued mode and minimal processing to avoid delays.

**Section sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)

### Rotating Information Card Behavior
- The central card rotates every 8 seconds between planning (always), rain (if present), weather alerts (if present), and info panel (if present).
- When alerts are active, the alert panel shows one icon per active hazard, color-coded by severity.
- The date color reflects the overall vigilance level independently of the rotation.

Operational details:
- Flags such as has_rain and has_alerts control inclusion in the rotation.
- Tapping forecast temperatures can temporarily interrupt rotation to show a specific day’s schedule.

**Section sources**
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)

### Notification Mechanisms for Severe Weather
- Immediate visual notification: alert panel appears in rotation with severity-colored icons; date color changes to reflect overall level.
- Info panel: can display a single-line Météo-France alert banner pushed via a separate service, colored by severity.
- Dismiss handling: users can dismiss alerts locally; HA tracks dismissed IDs to prevent re-display until new data arrives.

Fallback behavior:
- If no alerts are active, the rotation continues with planning and other panels.
- If HA is offline or data unavailable, the device retains last known state; health automations alert operators to connectivity issues.

**Section sources**
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_api_logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [screens.md:36-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L49)

### Configuration Options and Thresholds
- Payload composition: ensure the automation includes the next rain phrase, overall level, and per-hazard levels. Default values are used for missing hazards.
- Dismiss list: maintain a persistent list of dismissed alert IDs; cleanup routines remove obsolete entries.
- Health checks: monitor primary instance status, unexpected reboots, and API connectivity; notify operators via persistent notifications and messaging services.

Practical guidance:
- Use short, efficient templates to minimize processing time.
- Avoid heavy scans in hot paths; precompute counts and cache results where possible.

**Section sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

### Local Processing of Alert Data
- Firmware parses the payload into a fixed-size buffer and splits fields using a delimiter.
- Filters out non-active hazards and maps them to icons with severity-based colors.
- Updates UI elements directly through LVGL calls, minimizing allocations during updates.

Performance note:
- Buffer size is sized to accommodate long phrases; truncation safeguards prevent silent failures.

**Section sources**
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [scenarios.py:77-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L77-L95)

## Dependency Analysis
The alert system depends on:
- Official Météo-France weather entities in HA.
- Template sensors for derived phrases and summaries.
- Automations to build and push payloads.
- Firmware API services to render UI updates.
- Health automations to detect and report connectivity issues.

```mermaid
graph LR
WF["Météo-France Entity"] --> AUT["HA Automation"]
TS["Template Sensors"] --> AUT
AUT --> SVC["ESPHome API Service"]
SVC --> ROT["Central Panel Rotator"]
ROT --> ICONS["Alert Icons"]
HEALTH["Health Automations"] --> NOTIF["Notifications"]
```

**Diagram sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [automations_examples.yaml.example:307-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L336)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Performance Considerations
- Push-only architecture: the device does not poll; updates are pushed from HA to reduce network overhead and keep the UI responsive.
- Compact payloads: pipe-delimited strings minimize bandwidth and parsing cost.
- Efficient filtering: firmware ignores inactive hazards early to reduce UI work.
- Limited slots: showing up to four active hazards prevents excessive rendering.
- Precomputed diagnostics: unavailable entity counts are computed periodically to avoid repeated scans in hot paths.
- Health monitoring: automations detect prolonged outages and notify operators without blocking alert flows.

Recommendations:
- Keep templates simple and avoid heavy iterations in alert triggers.
- Cache derived values where feasible to reduce repeated computation.
- Monitor payload sizes to stay within firmware buffer limits.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No alerts displayed: verify the weather entity name and attributes in the automation; ensure the automation triggers on state changes.
- Stale alerts persist: check the dismissed list and cleanup routine; ensure new payloads have different IDs or updated content.
- Device freezes or no updates: confirm HA API connectivity and primary instance status; health automations will notify if disconnected.
- Unexpected reboots: monitor uptime sensor; investigate power supply and logs if reboots occur frequently.

Actions:
- Re-trigger screen updates via console management if necessary.
- Validate payload construction against expected field order and defaults.

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

## Conclusion
The weather alert and vigilance system integrates official Météo-France data into the Tab5 device through a streamlined push-based pipeline. Alerts are classified by severity, color-coded consistently, and presented in a rotating central card alongside planning and rain forecasts. Dismiss mechanisms and health monitoring ensure robust operation even under adverse conditions. By keeping payloads compact, filtering efficiently, and leveraging HA automations for lightweight processing, the system performs well on embedded hardware while providing clear, timely warnings for severe weather.