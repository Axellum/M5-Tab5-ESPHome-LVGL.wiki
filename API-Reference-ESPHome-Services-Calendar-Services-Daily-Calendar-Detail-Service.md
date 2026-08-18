# Daily Calendar Detail Service

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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

## Introduction
This document specifies the API and behavior of the daily calendar detail service tab5_maj_calendrier_jour. It explains:
- The date parameter used to match the currently displayed day in the calendar popup.
- The payload format containing up to 6 lines of day events in "type|texte;" form, with supported types: travail, ferie, vacances, rdv, anniv, fete.
- The date matching mechanism that ignores responses when rapid navigation changes the displayed date before the response arrives.
- The UI rendering process that maps each payload line to a row in the day-detail popup with an icon and text.
- Examples for constructing payloads per event type, handling special characters, and integrating with the day cell component.
- Error handling for malformed payloads and graceful degradation when the popup is not visible or no events exist.

## Project Structure
The daily calendar detail feature spans Home Assistant (script), ESPHome API routing, and LVGL UI components:
- Home Assistant script builds the day’s detail payload from multiple calendars and pushes it via an ESPHome service.
- ESPHome receives the service call, validates the target date, and invokes C++ rendering logic.
- LVGL UI defines the day-detail popup layout and the 6 rows rendered by the firmware.

```mermaid
graph TB
HA["Home Assistant<br/>script.tab5_calendrier_jour"] --> Svc["ESPHome Service<br/>tab5_maj_calendrier_jour"]
Svc --> FW["Firmware Logic<br/>tab5_custom.cpp/h"]
FW --> UI["LVGL UI<br/>calendar_popup.yaml + cal_day_cell.yaml"]
```

**Diagram sources**
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

**Section sources**
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

## Core Components
- Home Assistant script tab5_calendrier_jour:
  - Accepts a date field (YYYY-MM-DD).
  - Queries multiple calendars for the requested day.
  - Builds a payload of up to 6 lines in "type|texte;" format.
  - Calls ESPHome service esphome.tab5_ha_hmi_tab5_maj_calendrier_jour with date and payload.

- ESPHome service handler tab5_maj_calendrier_jour:
  - Receives variables date and payload.
  - Validates that the day-detail popup is visible and that the current displayed date matches the incoming date.
  - If valid, calls C++ renderer to populate the 6-row detail view.

- Firmware renderer:
  - Parses the payload into lines.
  - Maps each type to an MDI icon and semantic color.
  - Updates the LVGL labels for icons and text, hides unused rows, and sets status messages.

**Section sources**
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

## Architecture Overview
End-to-end flow from user tap to UI update:

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Calendar Popup<br/>calendar_popup.yaml"
participant Cell as "Day Cell<br/>cal_day_cell.yaml"
participant Scripts as "Firmware Scripts<br/>tab5-scripts.yaml"
participant HA as "HA Script<br/>tab5_calendrier_jour"
participant API as "ESPHome Service<br/>tab5_maj_calendrier_jour"
participant FW as "Firmware Renderer<br/>tab5_custom.cpp"
User->>Cell : Tap day cell
Cell->>Scripts : Execute tab5_cal_day_tap
Scripts->>UI : Open day-detail popup (loading state)
Scripts->>HA : Call script.tab5_calendrier_jour(date)
HA-->>API : Push {date, payload}
API->>FW : Validate popup visible & date match
FW->>UI : Render up to 6 lines (icon + text)
```

**Diagram sources**
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [cal_day_cell.yaml:34-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L34-L45)
- [tab5-calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

## Detailed Component Analysis

### API Definition: tab5_maj_calendrier_jour
- Purpose: Update the day-detail popup with the selected day’s events.
- Input variables:
  - date: string, ISO date YYYY-MM-DD representing the day whose details are being pushed.
  - payload: string, up to 6 entries separated by ";", each entry "type|texte;".
- Behavior:
  - If the day-detail popup is hidden, ignore the update.
  - If the currently displayed date does not match the incoming date, ignore the update (handles rapid navigation).
  - Otherwise, render the payload into the 6-row detail area.

**Section sources**
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)

### Payload Format
- Separator: ";" between lines.
- Line format: "type|texte"
  - type must be one of: travail, ferie, vacances, rdv, anniv, fete.
  - texte is sanitized by the producer:
    - "|" replaced with "/"
    - ";" replaced with ","
    - "~" replaced with "-"
- Maximum lines: 6. Extra lines are ignored by the renderer.

Examples of payload construction by type:
- Travail: "travail|Travail 09:00 – 17:00"
- Ferie: "ferie|Le lundi de Pâques"
- Vacances: "vacances|Vacances de Noël (Zone A)"
- RDV: "rdv|14:30 · Réunion client"
- Anniv: "anniv|Anniversaire de Marie"
- Fete: "fete|Sainte Valentine"

Special character handling:
- Producer sanitizes reserved separators to avoid breaking parsing.
- Renderer normalizes UTF-8 text before display.

**Section sources**
- [tab5_calendar.yaml:259-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L259-L342)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

### Date Matching Mechanism
- The firmware stores the date associated with the currently open day-detail popup.
- On receiving tab5_maj_calendrier_jour:
  - If the popup is hidden, the update is ignored.
  - If the stored date differs from the incoming date, the update is ignored.
- This prevents stale updates caused by rapid month/day navigation.

**Section sources**
- [tab5-api-logic.yaml:515-518](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L515-L518)

### UI Rendering Process
- The day-detail popup defines 6 rows, each with an icon label and a text label.
- The renderer:
  - Splits the payload by ";" into lines.
  - For each line, splits by "|" into type and texte.
  - Maps type to an MDI icon and semantic color.
  - Sets icon text and color, sets text content, and shows the row.
  - Hides any unused rows beyond the number of lines provided.
  - Shows a status message if there are no lines ("No events planned today").

```mermaid
flowchart TD
Start(["Receive payload"]) --> Split["Split by ';' into lines"]
Split --> Loop{"For each line"}
Loop --> Parse["Split by '|' into type and texte"]
Parse --> MapType{"Map type to icon/color"}
MapType --> SetRow["Set icon/text and show row"]
SetRow --> NextLine{"More lines?"}
NextLine --> |Yes| Loop
NextLine --> |No| HideUnused["Hide remaining rows"]
HideUnused --> Status{"Any lines?"}
Status --> |Yes| Done(["Done"])
Status --> |No| ShowEmpty["Show 'No events' status"]
ShowEmpty --> Done
```

**Diagram sources**
- [calendar_popup.yaml:212-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L212-L229)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

**Section sources**
- [calendar_popup.yaml:212-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L212-L229)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

### Integration with Day Cell Component
- Each day cell includes an invisible button that triggers a firmware script on short click.
- The script opens the day-detail popup, attempts to use embedded details from the month cache, or requests live details from HA via the script.
- When HA responds with tab5_maj_calendrier_jour, the service handler renders the payload into the popup.

```mermaid
sequenceDiagram
participant Cell as "Day Cell<br/>cal_day_cell.yaml"
participant Scripts as "Firmware Scripts"
participant Popup as "Day-Detail Popup<br/>calendar_popup.yaml"
participant HA as "HA Script"
participant API as "Service Handler"
participant FW as "Renderer"
Cell->>Scripts : tab5_cal_day_tap(cell_idx)
Scripts->>Popup : Show loading state
Scripts->>HA : script.tab5_calendrier_jour(date)
HA-->>API : {date, payload}
API->>FW : Render if popup visible & date matches
FW->>Popup : Update rows and status
```

**Diagram sources**
- [cal_day_cell.yaml:34-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L34-L45)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

**Section sources**
- [cal_day_cell.yaml:34-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L34-L45)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

### Type Mapping and Visual Semantics
- Types and their visual mapping:
  - travail: work-related icon, info color
  - ferie: holiday icon, error color
  - vacances: school holidays icon, accent-alt color
  - rdv: appointment icon, gold color
  - anniv: birthday icon, warm-pink color
  - fete: celebration icon, text-dim color
- Unknown types fall back to a default icon and dim color.

**Section sources**
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

## Dependency Analysis
- Home Assistant script depends on calendar entities and produces the payload.
- ESPHome service handler depends on UI state (popup visibility and current date).
- Firmware renderer depends on LVGL object IDs defined in the UI YAML.

```mermaid
graph LR
HA["HA Script<br/>tab5_calendar.yaml"] --> API["Service Handler<br/>tab5-api-logic.yaml"]
API --> FW["Renderer<br/>tab5_custom.cpp/h"]
FW --> UI["UI Layout<br/>calendar_popup.yaml + cal_day_cell.yaml"]
```

**Diagram sources**
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

**Section sources**
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

## Performance Considerations
- Payload size is limited to 6 lines to keep rendering fast and UI readable.
- Text sanitization at the producer side avoids expensive parsing corrections in the firmware.
- Date matching prevents unnecessary re-renders during rapid navigation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Popup not visible:
  - The service handler ignores updates if the day-detail popup is hidden. Ensure the popup is opened before expecting updates.
- Date mismatch due to rapid navigation:
  - If the user navigates away before the response arrives, the update is ignored. Reopen the same day to trigger a new request.
- Malformed payload:
  - Lines without a "|" separator or empty texte are skipped.
  - Unknown types are rendered with a default icon and dim color.
- No events:
  - If the payload yields zero valid lines, the status message indicates no events planned for the day.

**Section sources**
- [tab5-api-logic.yaml:515-518](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L515-L518)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)

## Conclusion
The tab5_maj_calendrier_jour service delivers a robust, user-friendly daily calendar detail view. It uses a simple, well-defined payload format, enforces date matching to handle rapid navigation, and renders up to six categorized event lines with appropriate icons and colors. Proper sanitization and validation ensure resilience against malformed inputs, while graceful degradation keeps the UI responsive even when the popup is not visible or no events exist.