# Alert System Integration

<cite>
**Referenced Files in This Document**
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the Tab5 device alert system that displays notifications and warnings from Home Assistant. It covers how alerts are pushed to the device, queued and managed on both sides, dismissed by user interaction, and rendered as a banner with severity-based color coding. It also documents persistent notification storage, integration with weather alerts, system health monitoring, custom alert sources, dismissal handling, history tracking, and customization options for the popup and banner interfaces.

## Project Structure
The alert system spans two main layers:
- Home Assistant layer: scripts, automations, and templates that build alert payloads, track dismissed alerts, and push updates to the device.
- Device (ESPHome/LVGL) layer: API services that receive payloads, parse them, update UI slots, manage rotation, and handle dismiss events back to Home Assistant.

```mermaid
graph TB
HA["Home Assistant<br/>Automations & Scripts"] --> |Push payload| ESP_API["ESPHome API Services<br/>tab5_maj_*"]
ESP_API --> Cpp["C++ Logic<br/>parse_and_update_ha_alerts_bulk()"]
Cpp --> LVGL["LVGL UI<br/>Alert slots + Central rotator"]
LVGL --> |User tap| ESP_API
ESP_API --> |Event| HA
HA --> |Persistent store| Dismissed["input_text.tab5_alerts_dismissed"]
```

**Diagram sources**
- [tab5-api-logic.yaml:200-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L451)
- [tab5_custom.cpp:643-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L643-L870)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

**Section sources**
- [tab5_api_logic.yaml:200-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L451)
- [tab5_custom.cpp:643-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L643-L870)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

## Core Components
- Home Assistant alert queue and persistence:
  - input_text entity stores dismissed alert IDs across restarts.
  - Scripts append or deduplicate IDs and trigger an automation to refresh the device screen.
  - A cleanup automation prunes stale entries at a scheduled time.
- Weather alerts and system health:
  - Weather vigilance levels drive colors and icons in the central banner.
  - System health (updates, problems, unavailable entities) is aggregated into alert items.
- Device-side alert rendering:
  - Four HA alert slots are displayed in the central rotator.
  - Severity-based coloring is applied per alert level.
  - Dismissal triggers local UI changes and sends an event back to Home Assistant.

**Section sources**
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_alerts.yaml:100-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L100-L172)
- [automations_examples.yaml.example:180-205](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L180-L205)
- [automations_examples.yaml.example:287-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L287-L326)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5-lvgl.yaml:353-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L629)
- [tab5-scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5-globals.yaml:79-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L120)

## Architecture Overview
End-to-end flow for alerts:
- Home Assistant builds a compact payload containing alert IDs, labels, and severity metadata.
- The payload is pushed via ESPHome API service to the device.
- The device parses the payload, maps each item to one of four alert slots, applies colors based on severity, and animates new alerts.
- User taps an alert slot to dismiss it; the device records the dismissal locally, updates UI, and notifies Home Assistant to persist the dismissal.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant CPP as "C++ Parser"
participant UI as "LVGL UI"
participant STORE as "Dismissed Store"
HA->>API : tab5_maj_alertes_ha_bulk(payload)
API->>CPP : parse_and_update_ha_alerts_bulk(...)
CPP->>UI : Update slots, set colors, animate new
UI-->>API : User tap on alert slot
API->>HA : esphome.event(tab5_alert_dismiss {alert_id})
HA->>STORE : Append alert_id to input_text.tab5_alerts_dismissed
HA-->>API : Trigger screen refresh automation
API->>CPP : Re-parse with updated dismissed list
CPP->>UI : Remove dismissed, advance panel if needed
```

**Diagram sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_alerts.yaml:121-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L133)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

## Detailed Component Analysis

### Home Assistant Alert Queue and Persistence
- Dismissed IDs are stored in a single text entity using pipe-separated values.
- Scripts ensure idempotent appending and enforce a maximum length.
- A cleanup automation runs daily to remove IDs whose source no longer exists or has resolved.

Key behaviors:
- Unique ID management prevents duplicates.
- Special markers include weather alert levels and system states like “unavailable”.
- After updating the store, an automation pushes a refresh to the device.

**Section sources**
- [tab5_alerts.yaml:8-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L46)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)
- [tab5_alerts.yaml:121-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L172)

### Weather Alerts Integration
- Weather vigilance levels (e.g., Yellow, Orange, Red) influence both the central banner date color and individual alert icon colors.
- Multiple weather categories are parsed and mapped to icons; only non-green/non-empty states are shown.
- Up to four active weather alerts are displayed simultaneously.

Color mapping:
- Default yellow for standard alerts.
- Warning color for orange-level alerts.
- Red color for red-level alerts.

**Section sources**
- [automations_examples.yaml.example:315-321](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L315-L321)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### System Health Monitoring Integration
- Pending updates and problem sensors are included in alert payloads when active.
- An unavailable count sensor reduces repeated scans by computing once every few minutes.
- These items appear as distinct alert lines with appropriate severity indicators.

**Section sources**
- [automations_examples.yaml.example:180-205](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L180-L205)
- [tab5_alerts.yaml:100-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L100-L118)

### Device-Side Alert Rendering and Rotation
- The central card contains multiple panels: rain forecast, weather alerts, info summary, and up to four HA alert banners.
- The rotator advances automatically every 8 seconds unless interrupted by interactions or temporary overlays.
- New alerts animate into view when detected.

UI elements:
- Four HA alert wrappers with invisible buttons to capture taps.
- Weather alert container with up to four icon slots.
- Info wrapper for summaries and weather messages.

**Section sources**
- [tab5-lvgl.yaml:353-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L629)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:643-678](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L643-L678)

### Dismissal Handling and History Tracking
- Tapping an alert slot triggers:
  - Local addition to the dismissed list.
  - Immediate UI removal and panel advancement.
  - Event sent to Home Assistant to persist the dismissal.
- The info panel dismissal can be permanent for weather-related items and navigational otherwise.
- History is tracked in the persisted input_text entity and pruned periodically.

```mermaid
flowchart TD
Start(["User taps alert slot"]) --> AddLocal["Add alert_id to local dismissed list"]
AddLocal --> UpdateUI["Hide slot, clear label, advance panel"]
UpdateUI --> NotifyHA["Send event to Home Assistant"]
NotifyHA --> Persist["Append alert_id to input_text.tab5_alerts_dismissed"]
Persist --> Refresh["Trigger device refresh automation"]
Refresh --> End(["Alert removed from device display"])
```

**Diagram sources**
- [tab5_scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_alerts.yaml:121-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L133)

**Section sources**
- [tab5_scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_alerts.yaml:121-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L133)

### Payload Parsing and Duplicate Prevention
- The device receives a delimited payload with fields separated by semicolons and pipes.
- Each alert includes an ID, label, and severity metadata.
- Previous IDs are saved before parsing to detect newly added alerts and trigger animations.
- The dismissed list is pruned against current IDs to avoid showing already-dismissed items.

Complexity considerations:
- Parsing uses bounded buffers and tokenization to prevent overflows.
- Slot limits cap rendering to four items to maintain readability.

**Section sources**
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

### Custom Alert Sources
- Any Home Assistant automation can push alerts by calling the bulk alert service with a properly formatted payload.
- The payload format supports multiple alert lines, each with an ID, label, and severity.
- This enables integrating third-party systems or custom logic into the same banner.

**Section sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)

### Popup Interface and Notification Customization
- While the primary alert banner is part of the central rotator, other popups exist for assistant responses, calendar details, lights, and more.
- Alert banners themselves do not open a separate popup; they are inline rows within the central card.
- Customization options include:
  - Severity-based colors for weather alerts.
  - Icon selection per category.
  - Rotator timing and behavior controlled by scripts.

**Section sources**
- [tab5-lvgl.yaml:353-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L629)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)

## Dependency Analysis
```mermaid
graph LR
HA_Auto["Home Assistant Automations"] --> HA_Script["Scripts & Templates"]
HA_Script --> HA_Store["input_text.tab5_alerts_dismissed"]
HA_Script --> ESP_API["ESPHome API Services"]
ESP_API --> Cpp["C++ Parser"]
Cpp --> LVGL["LVGL UI Slots"]
LVGL --> ESP_API
ESP_API --> HA_Event["esphome.events"]
HA_Event --> HA_Script
```

**Diagram sources**
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_alerts.yaml:121-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L133)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

**Section sources**
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_alerts.yaml:121-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L133)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

## Performance Considerations
- Avoid scanning all entities on every push; use precomputed counts and short-circuit paths for frequent updates.
- Limit payload size to fit within buffer constraints; the device enforces a maximum payload length.
- Cap the number of displayed alerts to four to keep UI responsive and readable.
- Use queued scripts and single-mode automations where appropriate to reduce contention.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Alerts not appearing:
  - Verify the payload format and field order.
  - Check that the dismissed list does not contain the alert ID.
  - Ensure the device received the API call and the parser ran without errors.
- Duplicate alerts:
  - Confirm unique IDs are used per alert instance.
  - Validate that the dismissed list is being appended correctly and not overwritten.
- Dismissal not persisting:
  - Check that the event is received by Home Assistant and the script updates the input_text entity.
  - Ensure the refresh automation triggers after store updates.
- Excessive payload size:
  - Reduce the number of fields or truncate long labels.
  - Monitor device logs for payload length errors.
- Weather alert colors incorrect:
  - Validate the vigilance level strings passed from Home Assistant.
  - Confirm the device maps levels to expected colors.

**Section sources**
- [tab5_custom.cpp:800-803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L800-L803)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_alerts.yaml:121-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L133)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

## Conclusion
The Tab5 alert system integrates Home Assistant alerts, weather vigilance, and system health into a cohesive banner interface. It uses a robust queue and persistence mechanism to manage dismissed alerts, ensures duplicate prevention, and provides immediate visual feedback with severity-based coloring. The design balances performance and usability through payload limits, slot caps, and efficient parsing. With clear APIs and modular components, custom alert sources can be integrated seamlessly.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Alert Creation Workflow
- Build a payload with alert lines including stable IDs, labels, and severity.
- Push via the bulk alert service to the device.
- On device, the parser maps each line to a slot, applies colors, and animates new entries.
- If the user dismisses, the device updates UI and notifies Home Assistant to persist the dismissal.

**Section sources**
- [automations_examples.yaml.example:287-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L287-L326)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)