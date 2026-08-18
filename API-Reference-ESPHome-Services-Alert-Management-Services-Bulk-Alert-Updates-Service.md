# Bulk Alert Updates Service

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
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
10. [Appendices](#appendices)

## Introduction
This document provides detailed API documentation for the tab5_maj_alertes_ha_bulk service endpoint that updates up to four Home Assistant alert entries on the Tab5 device. It explains the structured payload format, the local dismissal system using persistent storage, color coding based on severity, and integration with the central rotating card display. It also includes examples of constructing payloads from Home Assistant automations, handling alert state transitions, and managing the lifecycle through a dismissible notification system. Finally, it covers error handling for malformed payloads and performance considerations when multiple simultaneous updates occur.

## Project Structure
The bulk alert update mechanism spans both Home Assistant configuration and ESPHome firmware:
- Home Assistant defines the service contract and orchestrates automation triggers and persistence of dismissed alerts.
- ESPHome receives the service call, parses the payload, renders UI slots, manages dismissal state locally, and coordinates visibility within the central rotator.

```mermaid
graph TB
HA["Home Assistant"] --> |service call| ESPhome["ESPHome (Tab5)"]
ESPhome --> LVGL["LVGL UI Slots (4 max)"]
ESPhome --> Rotator["Central Panel Rotator"]
HA --> Store["input_text.tab5_alerts_dismissed"]
ESPhome --> LocalStore["Local dismissed list (tab5_dismissed_local)"]
```

**Diagram sources**
- [tab5-api-logic.yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_alerts.yaml:8-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L46)

**Section sources**
- [tab5-api-logic.yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_alerts.yaml:8-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L46)

## Core Components
- Service definition: tab5_maj_alertes_ha_bulk accepts a single string payload and delegates processing to C++ logic.
- Payload parser: parse_and_update_ha_alerts_bulk splits the payload into up to four alert entries, applies dismissal filtering, sets colors, and updates UI slots.
- Dismissal system:
  - Local: tab5_dismissed_local persists per-device dismissed IDs to avoid re-displaying dismissed alerts across pushes.
  - Persistent: input_text.tab5_alerts_dismissed stores dismissed IDs in Home Assistant; scripts manage adding/cleaning IDs and trigger refresh.
- Central rotator integration: The function updates flags indicating which HA alert panels are active and synchronizes visibility so only active panels appear in rotation.

**Section sources**
- [tab5-api-logic.yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

## Architecture Overview
The end-to-end flow for bulk alert updates:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPhome API"
participant Logic as "parse_and_update_ha_alerts_bulk"
participant UI as "LVGL Slots"
participant Rot as "Central Rotator"
participant Store as "Dismissed Storage"
HA->>API : "tab5_maj_alertes_ha_bulk(payload)"
API->>Logic : "payload + slot refs + ctx + font + dismissed_local"
Logic->>Store : "Check dismissed_local for each alert id"
alt "Alert not dismissed"
Logic->>UI : "Set text, color, show slot"
Logic->>Rot : "Update has_ha flags and current panel"
else "Alert dismissed"
Logic-->>UI : "Skip rendering"
end
Note over Logic,Rot : "Payload is pipe-delimited per entry and semicolon between entries"
```

**Diagram sources**
- [tab5-api-logic.yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

## Detailed Component Analysis

### API Endpoint: tab5_maj_alertes_ha_bulk
- Purpose: Update up to four HA alert entries in one push.
- Input:
  - payload: string containing up to four entries separated by semicolons (;). Each entry contains three fields separated by pipes (|):
    - id: stable identifier used for dismissal tracking (e.g., entity_id or special markers like ha:unavailable)
    - title: short title or severity label used for color mapping
    - subtitle: displayed text content
- Behavior:
  - Clears previous slot states before applying new data.
  - Parses entries and applies dismissal checks against local store.
  - Applies color based on title content (Rouge/Orange/Blanc).
  - Updates UI labels and visibility flags for each slot.
  - Synchronizes central rotator visibility based on active alerts.
  - Animates entry if a new alert appears while its panel is currently visible.

**Section sources**
- [tab5-api-logic.yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

### Payload Format and Parsing
- Entry separator: semicolon (;)
- Field separator: pipe (|)
- Fields per entry:
  - id: unique stable ID for dismissal matching
  - title: used to determine color scheme
  - subtitle: normalized UTF-8 text rendered to the slot
- Constraints:
  - Maximum of four entries per payload.
  - Payload length limited to 1024 bytes; longer payloads are rejected with an error log.
  - Malformed entries (missing fields) are skipped without breaking the batch.

Parsing steps:
- Split payload by semicolons to get entries.
- For each entry, split by pipes to extract fields.
- Validate presence of at least three parts; otherwise skip.
- Normalize subtitle text to UTF-8.
- Apply dismissal filter using local store.
- Render valid entries into available slots.

**Section sources**
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

### Color Coding Scheme
Colors are derived from the title field:
- Rouge: maps to red alert color.
- Orange: maps to warning color.
- Blanc: maps to primary text color (default).

Mapping behavior:
- If title contains “Rouge”, use ALERT_RED.
- Else if title contains “Orange”, use WARNING.
- Otherwise, default to TEXT_PRIMARY.

This ensures consistent visual hierarchy aligned with severity levels.

**Section sources**
- [tab5_custom.cpp:674-678](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L674-L678)

### Dismissal System
Two-tier dismissal:
- Local persistence:
  - tab5_dismissed_local stores dismissed IDs on the device.
  - Functions:
    - tab5_dismiss_local_add: add an ID to the local store.
    - tab5_dismiss_local_has: check if an ID is dismissed.
    - tab5_dismiss_local_prune: remove IDs no longer present in the current payload.
- Persistent persistence:
  - input_text.tab5_alerts_dismissed holds dismissed IDs in Home Assistant.
  - script.tab5_dismiss_alert adds an ID to this input_text and triggers a refresh automation.
  - An automation listens for firmware events and calls the script to persist dismissals.

Lifecycle:
- When a user taps to dismiss an alert:
  - Immediate UI hide occurs via dismiss_ha_alert_slot_immediate.
  - Local store is updated via tab5_dismiss_local_add.
  - A Home Assistant event triggers script.tab5_dismiss_alert to persist the ID.
  - On next push, dismissed alerts are filtered out by parse_and_update_ha_alerts_bulk.

Cleanup:
- A scheduled automation prunes obsolete dismissed IDs (e.g., when an update completes or sensors recover).

**Section sources**
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_alerts.yaml:121-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L172)
- [tab5_custom.cpp:886-900](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L886-L900)

### Central Rotator Integration
- The function updates g_central_ctx.has_ha[i] flags for each slot based on whether the slot has content after parsing.
- sync_central_panel_visibility hides inactive panels and shows the active one.
- If the current panel corresponds to an HA alert and becomes active, it remains visible; otherwise, the rotator advances to the next active panel.
- New alert animation:
  - If an alert is newly introduced (ID absent from previous batch), animate_alert_enter is triggered when that panel is currently shown.

**Section sources**
- [tab5_api_logic_yaml:437-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L437-L451)
- [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)
- [tab5_custom.cpp:863-869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L863-L869)

### Example: Constructing Payloads from Home Assistant Automations
Automations can construct payloads dynamically based on sensor states and conditions. Typical pattern:
- Build a list of active alerts with id, title, and subtitle.
- Join entries with semicolons.
- Call tab5_maj_alertes_ha_bulk with the constructed payload.

Example references:
- Alerts push automation demonstrates building payloads for other services; similar patterns apply for HA alerts.
- Use template expressions to assemble id/title/subtitle values and ensure proper escaping and normalization.

**Section sources**
- [automations_examples.yaml.example:297-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L297-L399)

### Handling Alert State Transitions
- Empty payload: clears all HA alert slots and resets visibility flags; rotator adjusts accordingly.
- Malformed payload: entries missing required fields are skipped; overall process continues safely.
- Oversized payload: rejected with an error log; no changes applied.
- New alert detection: compares current IDs with previous batch to detect new entries and animate their entrance.

**Section sources**
- [tab5_custom.cpp:794-803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L794-L803)
- [tab5_custom.cpp:844-852](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L844-L852)

## Dependency Analysis
Key dependencies and relationships:
- tab5_maj_alertes_ha_bulk depends on:
  - HaAlertSlotUI structure defining UI slot references.
  - CentralPanelCtx for rotator state management.
  - Local dismissal functions for filtering.
  - Color mapping utilities for severity-based styling.
- Home Assistant side depends on:
  - input_text.tab5_alerts_dismissed for persistent dismissal storage.
  - Scripts and automations to manage dismissal lifecycle and trigger refreshes.

```mermaid
classDiagram
class CentralPanelCtx {
+bool has_rain
+bool has_mf_alerts
+bool has_info
+bool has_ha[4]
+int current_panel
}
class HaAlertSlotUI {
+lv_obj_t* wrap
+lv_obj_t* lbl
+bool* has_flag
+std : : string* id_store
}
class ParseFunction {
+parse_and_update_ha_alerts_bulk(payload, slots, ctx, font, dismissed_local)
}
class DismissalFunctions {
+tab5_dismiss_local_add()
+tab5_dismiss_local_has()
+tab5_dismiss_local_prune()
}
ParseFunction --> CentralPanelCtx : "updates flags"
ParseFunction --> HaAlertSlotUI : "renders slots"
ParseFunction --> DismissalFunctions : "filters dismissed"
```

**Diagram sources**
- [tab5_custom.h:258-273](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L273)
- [tab5_custom.h:338-355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L338-L355)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

**Section sources**
- [tab5_custom.h:258-273](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L273)
- [tab5_custom.h:338-355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L338-L355)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

## Performance Considerations
- Batch updates: Processing up to four entries in a single payload reduces network overhead and UI redraws compared to individual updates.
- Payload size limit: Enforced at 1024 bytes to prevent excessive memory usage and parsing time.
- Dismissal filtering: Local store lookup avoids unnecessary UI updates for dismissed alerts.
- Animation optimization: Only new alerts trigger slide-in animations, reducing redundant repaints.
- Concurrency: Home Assistant automations use queued mode to prevent overlapping executions that could cause inconsistent state.

Recommendations:
- Keep payloads concise and well-formed to minimize parsing overhead.
- Avoid frequent rapid updates; batch related changes where possible.
- Monitor payload sizes to stay under the 1024-byte limit.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Payload too long: Check payload construction logic to ensure it stays under 1024 bytes.
- Malformed entries: Verify each entry contains exactly three pipe-separated fields; missing fields result in skipped entries.
- Dismissed alerts not appearing: Ensure local and persistent dismissal stores are synchronized; check script execution and event handling.
- No UI update: Confirm that the service call reaches ESPHome and that slot references are valid.

Debugging steps:
- Inspect ESPHome logs for payload length errors.
- Verify Home Assistant automation triggers and script executions.
- Check input_text.tab5_alerts_dismissed for unexpected dismissed IDs.
- Test with minimal payloads to isolate issues.

**Section sources**
- [tab5_custom.cpp:800-803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L800-L803)
- [tab5_alerts.yaml:121-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L121-L172)

## Conclusion
The tab5_maj_alertes_ha_bulk service provides an efficient mechanism for updating multiple alert entries on the Tab5 device with robust dismissal handling, color-coded severity indicators, and seamless integration with the central rotating card display. By adhering to the defined payload format and leveraging both local and persistent dismissal systems, developers can create responsive and user-friendly alert notifications that adapt to changing conditions while maintaining optimal performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- Service: tab5_maj_alertes_ha_bulk
- Parameter: payload (string)
- Max entries: 4
- Entry format: id|title|subtitle
- Entry separator: ;
- Error handling: Skips malformed entries, rejects oversized payloads
- Dismissal: Filters based on local and persistent stores

**Section sources**
- [tab5-api-logic.yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)