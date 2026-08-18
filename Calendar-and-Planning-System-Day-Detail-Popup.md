# Day Detail Popup

<cite>
**Referenced Files in This Document**
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the day detail popup that appears when users tap a calendar cell on the monthly calendar view. It covers the nested modal architecture (day detail overlaying the main calendar popup), the six-line detail display with icon-text pairs, dynamic content loading from Home Assistant via specific service calls, and the status message system for loading states and connection issues. It also documents event handling for closing the popup, how calendar entities map to displayed information, and how template logic in Home Assistant derives additional calendar data.

## Project Structure
The day detail popup is implemented as a sub-popup layered over the main calendar popup:
- The main calendar popup defines the month grid and includes a hidden sub-popup container for day details.
- Each calendar cell triggers a script to open the day detail popup and load data.
- Home Assistant scripts compute calendar data and push updates back to the device through ESPHome services.

```mermaid
graph TB
A["Calendar Popup<br/>calendar_popup.yaml"] --> B["Day Detail Sub-popup<br/>calendar_popup.yaml"]
B --> C["Scrim Overlay<br/>modal_scrim.yaml"]
A --> D["Calendar Cells<br/>cal_day_cell.yaml"]
D --> E["Tap Handler<br/>tab5_scripts tab5_cal_day_tap"]
E --> F["HA Script: Month Data<br/>tab5_calendar.yaml tab5_calendrier_mois"]
E --> G["HA Script: Day Data<br/>tab5_calendar.yaml tab5_calendrier_jour"]
F --> H["ESPHome Service: Month Update<br/>tab5_api_logic tab5_maj_calendrier_mois"]
G --> I["ESPHome Service: Day Update<br/>tab5_api_logic tab5_maj_calendrier_jour"]
H --> J["C++ Renderers<br/>tab5_custom.cpp/.h"]
I --> J
```

**Diagram sources**
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [cal_day_cell.yaml:35-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L35-L44)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2845-2869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2845-L2869)
- [tab5_custom.h:445-473](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L473)

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5_custom.cpp:2845-2869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2845-L2869)
- [tab5_custom.h:445-473](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L473)

## Core Components
- Calendar cells: Each cell contains labels for the day number, work hours, and indicator dots for appointments and birthdays. Tapping a cell executes a script to open the day detail popup.
- Day detail sub-popup: A 780×540 overlay with its own scrim at reduced opacity, a header, a central status label, and six icon-text rows for detailed information.
- Scrim overlays: The main calendar uses an 85% opaque scrim; the day detail sub-popup stacks a 60% opaque scrim on top.
- Home Assistant scripts: Compute monthly codes/hours and daily detail lines from multiple calendar sources and push them back via ESPHome services.
- ESPHome API services: Receive payloads and update UI elements or trigger rendering functions in C++.
- C++ renderers: Map payload types to icons/colors and manage status messages and line rendering.

**Section sources**
- [cal_day_cell.yaml:27-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L27-L44)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2845-2869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2845-L2869)
- [tab5_custom.h:445-473](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L473)

## Architecture Overview
The day detail popup follows a nested modal pattern:
- User taps a calendar cell → script opens the day detail sub-popup.
- If cached day details exist, they are rendered instantly; otherwise, a “Loading…” status is shown while Home Assistant computes the day’s details.
- Home Assistant queries multiple calendars and templates to build a list of up to six detail lines, then pushes them back to the device.
- The device maps each line type to an icon and color, displays them, and updates the status to reflect availability or offline state.

```mermaid
sequenceDiagram
participant U as "User"
participant Cell as "Calendar Cell"
participant Script as "tab5_cal_day_tap"
participant HA as "HA Scripts"
participant Svc as "ESPHome Services"
participant UI as "LVGL UI"
U->>Cell : Tap
Cell->>Script : Execute with cell index
Script->>UI : Open cal_day_popup (780x540)<br/>Set status "Loading..."
Script->>HA : Call tab5_calendrier_jour(date)
HA-->>Svc : Push tab5_maj_calendrier_jour(payload)
Svc->>UI : Render 6 icon-text lines<br/>Update status based on payload
Note over UI : If no payload or HA offline,<br/>status shows "Nothing planned" or "HA offline"
```

**Diagram sources**
- [cal_day_cell.yaml:35-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L35-L44)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

## Detailed Component Analysis

### Nested Modal Architecture
- Main calendar popup: Full-screen modal with 85% scrim opacity and a month grid.
- Day detail sub-popup: 780×540 card layered on top with its own 60% scrim. Both use the shared scrim component but with different opacities to visually indicate nesting.
- Close behavior: Closing the day detail popup returns focus to the calendar popup; closing the calendar popup dismisses both.

```mermaid
flowchart TD
Start(["Open Calendar"]) --> Grid["Render Month Grid"]
Grid --> Tap{"Tap Cell?"}
Tap -- Yes --> OpenDetail["Open Day Detail Popup<br/>780x540"]
OpenDetail --> Scrim60["Apply 60% Scrim Overlay"]
Scrim60 --> LoadStatus["Show Status Label"]
LoadStatus --> Fetch{"Cached Details?"}
Fetch -- Yes --> RenderInstant["Render Icon-Text Lines Instantly"]
Fetch -- No --> HAQuery["Call HA Script for Day Details"]
HAQuery --> Update["Receive Payload via Service"]
Update --> RenderLines["Map Types to Icons/Colors<br/>Populate 6 Rows"]
RenderLines --> Done(["Close Popup"])
Tap -- No --> End(["Exit"])
```

**Diagram sources**
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)

### Six-Line Detail Display Format
- Layout: Six rows, each with an icon label and a text label aligned left within the 780×540 card.
- Content: Up to six lines derived from Home Assistant, including holidays, school vacations, work hours, appointments, birthdays, and civil holidays.
- Mapping: Each line type maps to a specific MDI icon and color in C++, ensuring consistent visual cues across the UI.

```mermaid
classDiagram
class CalDetailLineUI {
+lv_obj_t* icon
+lv_obj_t* txt
}
class TypeStyle {
+work : icon/color
+holiday : icon/color
+vacation : icon/color
+appointment : icon/color
+birthday : icon/color
+civil_holiday : icon/color
}
CalDetailLineUI --> TypeStyle : "maps payload type to icon/color"
```

**Diagram sources**
- [tab5_custom.h:460-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L460-L463)
- [tab5_custom.cpp:2850-2859](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2850-L2859)

**Section sources**
- [calendar_popup.yaml:213-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L213-L229)
- [tab5_custom.cpp:2850-2859](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2850-L2859)
- [tab5_custom.h:460-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L460-L463)

### Dynamic Content Loading from Home Assistant
- Monthly enrichment: When opening or navigating months, the device requests monthly data via a script that computes bitmask flags per day (work, holiday, school vacation, appointment, birthday) and work hours.
- Daily detail: On tapping a cell, the device requests day-specific details. If cached details exist, they are rendered instantly; otherwise, a loading status is shown while HA computes the result.
- Payload contract:
  - Monthly: codes (hex bitmask per day), heures (work hours per day), details (optional embedded day details).
  - Daily: payload string of up to six lines formatted as type|text pairs separated by semicolons.

```mermaid
sequenceDiagram
participant Dev as "Device"
participant HA as "Home Assistant"
participant Svc as "ESPHome Services"
participant UI as "LVGL UI"
Dev->>HA : script.tab5_calendrier_mois(year, month)
HA-->>Svc : esphome.tab5_ha_hmi_tab5_maj_calendrier_mois(codes, heures, details)
Svc->>UI : Store month data & re-render if visible
Dev->>HA : script.tab5_calendrier_jour(date)
HA-->>Svc : esphome.tab5_ha_hmi_tab5_maj_calendrier_jour(date, payload)
Svc->>UI : Render day detail lines & update status
```

**Diagram sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)

**Section sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)

### Status Message System
- States:
  - “Loading...” shown immediately upon opening the day detail popup when details are not cached.
  - “Nothing planned” when the payload contains no relevant lines for the selected date.
  - “HA offline” when Home Assistant is unreachable or fails to respond.
- Implementation: The status label is updated by the day detail renderer based on payload presence and connection state.

```mermaid
flowchart TD
Open["Open Day Detail"] --> CheckCache{"Cached Details?"}
CheckCache -- Yes --> ShowDetails["Render Lines"]
CheckCache -- No --> ShowLoading["Show 'Loading...'"]
ShowLoading --> QueryHA["Query HA for Day Details"]
QueryHA --> Response{"Response Received?"}
Response -- Yes --> UpdateStatus["Update Status Based on Payload"]
Response -- No --> Offline["Show 'HA offline'"]
UpdateStatus --> Done["Display Lines or 'Nothing planned'"]
Offline --> Done
```

**Diagram sources**
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [calendar_popup.yaml:213-215](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L213-L215)

**Section sources**
- [calendar_popup.yaml:213-215](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L213-L215)
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)

### Event Handling for Closing the Popup
- Scrim close: Tapping the scrim closes the current popup. For the day detail sub-popup, it only closes the sub-popup; for the main calendar popup, it closes both the calendar and any open day detail.
- Header close: The header includes a close button bound to the same close lambda for consistent behavior.

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [calendar_popup.yaml:190-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L212)

### Relationship Between Calendar Entities and Displayed Information
- Work hours: Derived from events labeled “Travail” in the primary calendar; displayed as time ranges in the month grid and detailed in the day popup.
- Holidays: Identified from a dedicated holidays calendar using a whitelist of known French holidays; marked in the month grid and shown as a holiday line in the day popup.
- School vacations: Static table for Zone A (Bordeaux) used to mark vacation periods; indicated in the month grid and shown as a vacation line in the day popup.
- Appointments: Events from family and other calendars appear as appointment lines in the day popup and dot indicators in the month grid.
- Birthdays: Events from a dedicated birthdays calendar produce birthday lines and a pink dot indicator in the month grid.

**Section sources**
- [tab5_calendar.yaml:15-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L15-L31)
- [tab5_calendar.yaml:120-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L222)
- [tab5_calendar.yaml:243-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L243-L342)
- [tab5_custom.h:445-458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L458)

### Template Sensor Configurations for Additional Calendar Data
- Monthly bitmask and hours: Templates aggregate events from multiple calendars to compute per-day flags and work hour ranges.
- Daily detail lines: Templates assemble up to six lines categorized by type (holiday, vacation, work, appointment, birthday, civil holiday), sanitizing special characters to fit the payload contract.
- Whitelists and static tables: Known holidays and school vacation intervals are defined statically to ensure accurate classification without relying solely on calendar titles.

**Section sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

## Dependency Analysis
- UI components depend on LVGL widgets and styles defined elsewhere; the day detail popup relies on shared modal header and scrim components.
- Scripts in Home Assistant depend on multiple calendar entities and static tables to derive calendar data.
- ESPHome services bridge HA outputs to C++ renderers, which update LVGL objects directly.

```mermaid
graph LR
HA_Calendars["HA Calendars"] --> HA_Scripts["HA Scripts"]
HA_Scripts --> HA_Services["ESPHome Services"]
HA_Services --> Cpp_Renderers["C++ Renderers"]
Cpp_Renderers --> LVGL_UI["LVGL UI"]
LVGL_UI --> Day_Detail["Day Detail Popup"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2845-2869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2845-L2869)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

**Section sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2845-2869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2845-L2869)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

## Performance Considerations
- Cached monthly data reduces network calls; day details are rendered instantly if available in cache.
- Stale-while-revalidate strategy ensures immediate display even if data is slightly outdated, with background refresh.
- Eviction policy limits cached months to three, balancing memory usage and responsiveness.
- Payload sanitization avoids excessive string processing on the device.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- “Loading...” persists: Verify HA script execution and service delivery; check network connectivity and HA logs for errors.
- “Nothing planned”: Confirm calendar entries and template whitelists; ensure events match expected categories and dates.
- “HA offline”: Check ESPHome API connection and HA server status; review reboot timeout and connection recovery settings.
- Incorrect indicators: Validate bitmask computation and work hour extraction; verify calendar entity names and event summaries.

**Section sources**
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

## Conclusion
The day detail popup provides a clear, layered modal experience with robust dynamic content loading from Home Assistant. Its design balances immediate feedback with reliable data retrieval, offering a comprehensive view of work hours, holidays, appointments, and birthdays. The integration between UI components, scripts, services, and C++ renderers ensures a responsive and informative user experience.

[No sources needed since this section summarizes without analyzing specific files]