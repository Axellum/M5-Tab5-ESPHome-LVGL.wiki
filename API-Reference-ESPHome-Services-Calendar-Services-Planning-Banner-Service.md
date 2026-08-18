# Planning Banner Service

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [README.md (Tab5)](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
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
This document provides comprehensive API documentation for the planning banner service on the Tab5 device, focusing on how work schedule information is displayed as a two-line text banner in the central card. It explains:
- The deprecated direct service tab5_maj_planning and its backward compatibility behavior
- The modern approach where the planning banner is derived locally from the daily forecast data via build_planning_lines_from_jours()
- How update_planning_text_ui() updates the UI labels and integrates with planning text storage
- Text formatting rules, multi-line display, and character encoding considerations for French text
- The relationship between planning data and the alarm clock functionality
- Deprecation path and migration guidance for existing automations still using tab5_maj_planning directly

## Project Structure
The planning banner feature spans Home Assistant services, ESPHome logic, and C++ firmware:
- Home Assistant exposes an ESPHome service that triggers firmware-side lambdas
- The firmware parses incoming payloads, updates internal state, and refreshes LVGL UI elements
- Planning data originates from daily forecasts pushed to the device and is used both for the banner and for alarm scheduling

```mermaid
graph TB
HA["Home Assistant"] --> |API service call| ESP["ESPHome (tab5-api-logic.yaml)"]
ESP --> |Lambda| FW["Firmware (tab5_custom.cpp)"]
FW --> |Update UI| LVGL["LVGL Labels (planning banner)"]
FW --> |Read/Invalidate| ALARM["Alarm Clock (alarm_clock.cpp)"]
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)
- [alarm_clock.cpp:67-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L67-L153)

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)
- [alarm_clock.cpp:67-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L67-L153)

## Core Components
- Service definition: tab5_maj_planning accepts ligne1 and ligne2 strings to update the planning banner
- UI update function: update_planning_text_ui() normalizes UTF-8, strips optional prefixes, stores lines, and renders combined text
- Derived planning builder: build_planning_lines_from_jours() computes the next two working shifts from calendar data
- Alarm integration: alarm_clock.cpp reads the same calendar data to compute next ring times based on work schedules

Key responsibilities:
- Accepting and validating input parameters
- Updating persistent planning line storage
- Rendering formatted text with color markup support
- Deriving planning automatically when daily forecasts are updated
- Coordinating with alarm scheduling to respect work hours and rest periods

**Section sources**
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)
- [alarm_clock.cpp:106-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L106-L153)

## Architecture Overview
The planning banner system follows a layered architecture:
- Home Assistant layer defines the service contract and forwards calls to ESPHome
- ESPHome layer executes lambdas that call firmware functions
- Firmware layer handles data processing, UI updates, and cross-feature coordination

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
participant UI as "LVGL UI"
participant ALM as "Alarm Clock"
HA->>ESP : Call tab5_maj_previsions_jours_bulk(payload)
ESP->>FW : parse_and_update_jours_bulk(payload)
FW-->>ALM : alarm_invalidate()
ESP->>FW : build_planning_lines_from_jours(l1, l2)
FW->>UI : update_planning_text_ui(lbl, l1, l2, plan_ligne_1, plan_ligne_2)
Note over HA,UI : Direct push via tab5_maj_planning remains supported for compatibility
HA->>ESP : Call tab5_maj_planning(ligne1, ligne2)
ESP->>FW : update_planning_text_ui(lbl, ligne1, ligne2, plan_ligne_1, plan_ligne_2)
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)
- [alarm_clock.cpp:98-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L98-L98)

## Detailed Component Analysis

### Service Definition and Parameters
The tab5_maj_planning service accepts two string parameters:
- ligne1: First line of planning text (supports optional "1/" or "1/ " prefix)
- ligne2: Second line of planning text (supports optional "2/" or "2/ " prefix)

Both parameters are optional and can be empty strings. The service maintains backward compatibility while the preferred approach is to let the system derive planning automatically from daily forecasts.

**Section sources**
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [README.md (Tab5):77-77](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L77-L77)

### UI Update Mechanism
The update_planning_text_ui() function performs several operations:
- Strips optional line number prefixes ("1/", "1/ ", "2/", "2/ ")
- Stores the processed lines in global variables (plan_ligne_1, plan_ligne_2)
- Combines lines with a separator if both exist
- Normalizes UTF-8 encoding for proper French character display
- Updates the LVGL label with the final text

```mermaid
flowchart TD
Start([Function Entry]) --> StripPrefix["Strip Line Prefixes<br/>(1/, 1/ , 2/, 2/ )"]
StripPrefix --> StoreLines["Store Lines in Global Variables"]
StoreLines --> CombineText["Combine Lines with Separator"]
CombineText --> NormalizeUTF8["Normalize UTF-8 Encoding"]
NormalizeUTF8 --> UpdateLabel["Update LVGL Label"]
UpdateLabel --> End([Function Exit])
```

**Diagram sources**
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)

**Section sources**
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)

### Derived Planning Builder
The build_planning_lines_from_jours() function automatically generates planning text from calendar data:
- Scans up to 15 days of forecast data
- Filters out rest days and past time slots
- Formats day names in French (Auj., Dem., Lun., etc.)
- Applies color coding for early shifts (< 9:00)
- Returns up to two lines of upcoming work schedules

```mermaid
flowchart TD
Start([Function Entry]) --> CheckTime["Check System Time"]
CheckTime --> ScanDays["Scan Next 15 Days"]
ScanDays --> FilterRest{"Day is Rest?"}
FilterRest --> |Yes| SkipDay["Skip to Next Day"]
FilterRest --> |No| CheckPast{"Slot Already Started?"}
CheckPast --> |Yes| SkipDay
CheckPast --> |No| FormatLine["Format Day Name + Hours"]
FormatLine --> ColorEarly{"Early Shift (< 9h)?"}
ColorEarly --> |Yes| ApplyOrange["Apply Orange Color"]
ColorEarly --> |No| ApplyWhite["Apply White Color"]
ApplyOrange --> AddToLines["Add to Output Lines"]
ApplyWhite --> AddToLines
AddToLines --> MoreDays{"More Days to Process?"}
MoreDays --> |Yes| ScanDays
MoreDays --> |No| ReturnLines["Return Up to 2 Lines"]
SkipDay --> MoreDays
```

**Diagram sources**
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)

**Section sources**
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)

### Integration with Daily Forecasts
When daily forecasts are updated via tab5_maj_previsions_jours_bulk(), the system automatically:
- Parses and updates the calendar data
- Invalidates alarm clock calculations to reflect new schedules
- Derives planning lines from the updated data
- Updates the planning banner if not showing temporary content

This eliminates the need for separate planning pushes after forecast updates.

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

### Alarm Clock Relationship
The alarm clock functionality depends on the same planning data:
- Reads work schedules from cal_jours_data[] to determine next ring times
- Respects rest periods between work days
- Calculates lead times before work starts
- Uses the same shift parsing logic as the planning banner

```mermaid
classDiagram
class PlanningBanner {
+update_planning_text_ui(l1, l2)
+build_planning_lines_from_jours(out_l1, out_l2)
-cal_jours_data[15]
-cal_heures[15]
}
class AlarmClock {
+alarm_next_ring(now)
+alarm_invalidate()
-parse_shift_start(h)
-parse_shift_end(h)
-ring_minute_for_day(offset, day)
}
class CalendarData {
+heures_ouverture
+est_repos
+nom_jour
}
PlanningBanner --> CalendarData : "reads"
AlarmClock --> CalendarData : "reads"
PlanningBanner --> AlarmClock : "invalidates on changes"
```

**Diagram sources**
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)
- [alarm_clock.cpp:106-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L106-L153)

**Section sources**
- [alarm_clock.cpp:106-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L106-L153)

## Dependency Analysis
The planning banner system has clear dependency relationships:

```mermaid
graph LR
subgraph "Input Sources"
HA["Home Assistant Automations"]
Forecast["Daily Forecasts"]
end
subgraph "Processing Layer"
Service["tab5_maj_planning Service"]
Builder["build_planning_lines_from_jours()"]
Updater["update_planning_text_ui()"]
end
subgraph "Output Layer"
UI["LVGL Planning Banner"]
Storage["Global Line Storage"]
Alarm["Alarm Clock Engine"]
end
HA --> Service
Forecast --> Builder
Service --> Updater
Builder --> Updater
Updater --> UI
Updater --> Storage
Builder --> Alarm
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)

## Performance Considerations
- The planning derivation runs only when daily forecasts are updated, minimizing redundant calculations
- UTF-8 normalization ensures proper character handling without performance penalties
- The system avoids unnecessary UI updates by checking current panel state
- Alarm clock invalidation uses caching to prevent excessive recalculations

## Troubleshooting Guide
Common issues and solutions:
- **French characters not displaying correctly**: Ensure text passes through normalize_text_utf8() which converts Latin-1 to UTF-8
- **Planning not updating after forecast changes**: Verify alarm_invalidate() is called and planning banner is not showing temporary content
- **Direct service calls not working**: Check that LVGL labels are properly initialized before calling update_planning_text_ui()
- **Incorrect planning lines**: Validate that calendar data contains proper "HH:MM-HH:MM" format in heures_ouverture field

**Section sources**
- [tab5_custom.cpp:1024-1044](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1024-L1044)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

## Conclusion
The planning banner service provides a robust mechanism for displaying work schedule information on the Tab5 device. While the direct tab5_maj_planning service remains available for backward compatibility, the recommended approach is to use automatic derivation from daily forecasts via build_planning_lines_from_jours(). This approach ensures consistency between the planning display and alarm scheduling, reduces automation complexity, and provides better maintainability.

Migration from direct service calls to automatic derivation involves removing planning-specific automations and relying on the existing daily forecast update flow. The system will automatically generate appropriate planning text based on the latest calendar data.

## Appendices

### Text Formatting Examples
- Single line: "Lun. : 08:00-12:00"
- Two lines: "Lun. : 08:00-12:00 | Mar. : 14:00-18:00"
- Early shift highlighting: Automatic orange coloring for shifts starting before 9:00
- Rest days: Displayed as "repos" instead of time ranges

### Character Encoding Notes
- All text should be passed through normalize_text_utf8() for proper French character support
- The system handles accent marks and special characters in French day names and text
- LVGL labels receive properly encoded UTF-8 strings for correct rendering

### Migration Path
1. Remove any automations that call tab5_maj_planning directly
2. Ensure daily forecasts are being pushed via tab5_maj_previsions_jours_bulk
3. Verify planning banner updates automatically after forecast changes
4. Test alarm scheduling to ensure it respects new work schedules

**Section sources**
- [automations_examples.yaml.example:169-171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L169-L171)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)