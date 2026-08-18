# Alert Aggregation System

<cite>
**Referenced Files in This Document**
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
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
This document explains the alert aggregation system that consolidates multiple Home Assistant alerts into four display slots on the Tab5 device. Alerts are pushed via a bulk service and parsed on-device to fill up to four rotator panels, each managed by a UI slot structure. The system integrates with the central context to coordinate visibility among weather alerts, rain phrases, info panels, and HA alert banners. It also supports local dismissal tracking and coordination with Home Assistant’s dismissed list to keep the UI consistent after user interactions.

## Project Structure
The alert pipeline spans two layers:
- Home Assistant side: builds and pushes the consolidated alert payload and maintains a dismissed list used for filtering.
- Device (ESPHome/LVGL) side: receives the payload, parses it into up to four slots, updates LVGL widgets, and coordinates with the central panel rotator.

```mermaid
graph TB
HA["Home Assistant<br/>Alert Builder"] --> |Pushes tab5_maj_alertes_ha_bulk| ESP["ESPHome API Logic"]
ESP --> |Calls C++ handler| Parser["parse_and_update_ha_alerts_bulk()"]
Parser --> Slots["HaAlertSlotUI[4]"]
Parser --> Ctx["CentralPanelCtx"]
Ctx --> Rotator["Central Panel Rotator"]
UserTap["User Tap Dismiss"] --> Script["Dismiss Scripts"]
Script --> HA
```

**Diagram sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L869)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

**Section sources**
- [tab5_api_logic_yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom_cpp:780-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L869)
- [tab5_alerts_yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

## Core Components
- HaAlertSlotUI: represents one of the four alert slots with references to LVGL objects and state storage.
- CentralPanelCtx: central context holding visibility flags for all central panels (planning, rain, MF alerts, info, and up to 4 HA alerts), plus current panel index.
- parse_and_update_ha_alerts_bulk(): main parser that converts the incoming payload into slot updates, handles dismissal filtering, colors, text normalization, and triggers animations for new alerts.
- Dismissal helpers: maintain a local dismissed list on the device and synchronize with Home Assistant’s dismissed list to avoid re-showing dismissed alerts.

Key responsibilities:
- Parse delimited payloads into structured alerts.
- Apply priority and filtering to fit up to four slots.
- Update LVGL labels, colors, and visibility.
- Coordinate with the central rotator to show/hide panels.
- Support immediate dismiss feedback and persistent dismissal across restarts.

**Section sources**
- [tab5_custom_h:258-355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L355)
- [tab5_custom_cpp:780-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L869)
- [tab5_custom_cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

## Architecture Overview
The alert flow is a push-based pipeline:
1. Home Assistant constructs a consolidated payload containing up to four alerts, including identifiers, color/priority, and display text.
2. The device receives the payload via an API service and calls the C++ handler.
3. The handler clears previous slots, parses tokens, filters out locally dismissed entries, applies colors and fonts, and updates LVGL widgets.
4. Visibility flags are synchronized with the central context; the rotator shows the appropriate panel.
5. If a new alert appears, an entrance animation is triggered when that panel is active.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API Logic"
participant Cpp as "C++ Handler"
participant LV as "LVGL UI"
participant Ctx as "CentralPanelCtx"
HA->>API : "tab5_maj_alertes_ha_bulk(payload)"
API->>Cpp : "parse_and_update_ha_alerts_bulk(payload, slots, ctx, font, dismissed_local)"
Cpp->>Cpp : "clear slots, parse tokens, filter dismissed"
Cpp->>LV : "update label text, color, font"
Cpp->>Ctx : "sync has_ha[] and current_panel"
Cpp-->>API : "visibility updated"
Note over Cpp,LV : "Animate entry if new alert is visible"
```

**Diagram sources**
- [tab5_api_logic_yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom_cpp:780-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L869)

## Detailed Component Analysis

### Payload Format and Parsing
- The payload is a string composed of up to four alert entries separated by semicolons.
- Each alert entry contains three fields separated by pipes:
  - Identifier (stable ID for dismissal tracking)
  - Color or priority indicator (e.g., Rouge, Orange, default)
  - Display text (UTF-8 normalized before rendering)
- The parser uses tokenization to split the payload and fields, then maps each entry to a slot if available and not dismissed.

Behavior:
- Empty payload clears slots and syncs visibility.
- Over-length payloads are rejected with logging.
- IDs are tracked per slot to detect new alerts and trigger animations.

**Section sources**
- [tab5_custom_cpp:780-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L869)

### Slot Management with HaAlertSlotUI
Each slot holds:
- A wrapper object reference for visibility control
- A label reference for text and color updates
- A boolean flag pointer indicating whether the slot has content
- A string pointer storing the alert ID for dismissal and new-alert detection

Processing steps:
- Clear all slots at start of update
- For each parsed alert, assign to next available slot
- Set label text, color, and font
- Mark slot as having content if text is non-empty
- Track seen IDs to prune stale dismissals

**Section sources**
- [tab5_custom_h:338-355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L338-L355)
- [tab5_custom_cpp:766-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L766-L869)

### Central Context Integration
The CentralPanelCtx aggregates visibility flags for:
- Planning panel
- Rain phrase panel
- Weather France alerts panel
- Info panel
- Up to four HA alert panels

Functions:
- sync_central_ctx(): sets flags and current panel from YAML globals
- sync_central_panel_visibility(): hides inactive panels and ensures the current panel is shown
- advance_central_panel_rotator(): moves to next active panel when needed

Integration points:
- After parsing, has_ha[] flags are updated and visibility synced
- When dismissing a slot, the rotator advances to the next active panel

**Section sources**
- [tab5_custom_h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom_cpp:708-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L764)

### Dismissal Handling and Local Persistence
Local dismissal:
- Maintained as a pipe-separated list in a global string
- Supports add, check, and prune operations
- Pruning removes IDs no longer present in the current payload

Home Assistant integration:
- On tap dismiss, device adds the alert ID to the local list and calls a Home Assistant script to persist the dismissal
- The Home Assistant script updates input_text.tab5_alerts_dismissed and triggers a screen refresh automation

Coordination:
- During parsing, locally dismissed alerts are skipped
- After parsing, the local list is pruned to only include IDs still present in the payload

**Section sources**
- [tab5_custom_cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5_scripts_yaml:575-616](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L575-L616)
- [tab5_alerts_yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

### Priority Handling and Filtering
Priority and filtering occur at two levels:
- Home Assistant side: builds the consolidated payload with up to four alerts, already filtered by dismissed status and prioritized by source logic
- Device side: enforces maximum four slots, skips dismissed alerts, and applies color mapping based on severity indicators

Color mapping:
- Rouge maps to red alert color
- Orange maps to warning color
- Default maps to primary text color

Text normalization:
- All display text is normalized to UTF-8 to ensure correct rendering of accents and special characters

**Section sources**
- [tab5_custom_cpp:674-678](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L674-L678)
- [tab5_custom_cpp:97-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L97-L101)
- [automations_examples_yaml_example:313-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L313-L336)

### Coordination with Weather Alerts and Rain Detection
The central context includes separate panels for:
- Rain phrase display
- Weather France vigilance alerts
- Info panel combining weather and health summaries

Integration behavior:
- Rain phrase updates are handled separately but share the same central rotator
- Weather France alerts use similar color coding and can affect date coloring in the home area
- The info panel can be dismissed along with weather alerts using a unified dismissal action

**Section sources**
- [tab5_api_logic_yaml:190-249](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L190-L249)
- [tab5_custom_cpp:962-984](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L984)

## Dependency Analysis
The alert system depends on several components working together:

```mermaid
graph LR
HA_Auto["Home Assistant Automation"] --> HA_Script["HA Dismiss Script"]
HA_Script --> InputText["input_text.tab5_alerts_dismissed"]
HA_Auto --> API_Service["tab5_maj_alertes_ha_bulk"]
API_Service --> Cpp_Handler["parse_and_update_ha_alerts_bulk"]
Cpp_Handler --> LVGL_Updates["LVGL Label Updates"]
Cpp_Handler --> Central_Ctx["CentralPanelCtx"]
User_Tap["User Tap"] --> Dismiss_Script["tab5_dismiss_ha_alert"]
Dismiss_Script --> HA_Script
```

**Diagram sources**
- [tab5_alerts_yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_api_logic_yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_scripts_yaml:575-616](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L575-L616)

**Section sources**
- [tab5_alerts_yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_api_logic_yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_scripts_yaml:575-616](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L575-L616)

## Performance Considerations
- Payload size limit: enforced at 1024 bytes to prevent memory issues
- Efficient parsing: uses strtok_r for in-place tokenization without excessive allocations
- Minimal LVGL updates: only updates widgets when content changes
- Animation optimization: short durations and reduced amplitudes for better performance
- Dismissal pruning: prevents accumulation of stale dismissed IDs

## Troubleshooting Guide
Common issues and solutions:
- Alerts not appearing: verify payload format and ensure IDs are not in the dismissed list
- Dismissal not persisting: check Home Assistant script execution and input_text entity updates
- Text encoding issues: ensure proper UTF-8 handling in Home Assistant templates
- Performance problems: monitor payload size and dismiss list length

Debugging steps:
- Check ESPHome logs for payload length errors
- Verify Home Assistant automation triggers and script executions
- Inspect local dismissed list contents
- Test with minimal payloads to isolate issues

**Section sources**
- [tab5_custom_cpp:800-803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L800-L803)
- [tab5_alerts_yaml:135-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L135-L172)

## Conclusion
The alert aggregation system provides a robust mechanism for consolidating multiple Home Assistant alerts into a compact, prioritized display on the Tab5 device. Through careful payload design, efficient parsing, and tight integration with the central context system, it delivers timely and relevant information while maintaining performance and user experience. The dual-layer dismissal system ensures consistency between device and Home Assistant, providing reliable alert management across restarts and updates.