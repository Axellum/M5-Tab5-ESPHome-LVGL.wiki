# Calendar and Planning Popup

<cite>
**Referenced Files in This Document**
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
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
This document explains the calendar and planning popup system used by the Tab5 Home Assistant HMI. It covers:
- SNTP-based date calculation for local month rendering
- Work schedule integration, holiday markers, school holidays, appointments, and birthdays
- Monthly grid navigation (previous/next/today), day cell rendering with event indicators
- Day detail sub-popup with event lines
- Integration with Home Assistant calendar entities, event filtering, and custom work schedules
- Customization options for appearance and display preferences

The system renders a 7×6 monthly grid locally using SNTP time and enriches it with data from Home Assistant calendars via scripts that push compact payloads to the device.

## Project Structure
The calendar UI is composed of LVGL components and ESPHome scripts:
- UI layout and widgets are defined in YAML under ui_components
- Rendering logic and caching live in C++
- Home Assistant scripts compute calendar data and push updates back to the device

```mermaid
graph TB
A["calendar_popup.yaml<br/>Modal + 7x6 grid + legend"] --> B["cal_day_cell.yaml<br/>Reusable day cell template"]
A --> C["tab5-scripts.yaml<br/>Navigation & render triggers"]
C --> D["tab5_custom.cpp/.h<br/>Local rendering, cache, helpers"]
C --> E["tab5_calendar.yaml<br/>HA scripts: month/day payloads"]
E --> F["Home Assistant Calendars<br/>Work, Holidays, Family, Birthdays"]
```

**Diagram sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.cpp:2624-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2624-L2928)
- [tab5_custom.h:530-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L530-L589)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.cpp:2624-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2624-L2928)
- [tab5_custom.h:530-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L530-L589)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

## Core Components
- Month popup modal with header, navigation buttons, weekly headers, 42-day grid, and legend
- Reusable day cell template with number, work hours, appointment/birthday dots, and tap handler
- Local rendering engine that computes month layout, highlights today/weekends/past, and applies HA-provided codes and hours
- Cache layer for monthly payloads with TTL and eviction policy
- Home Assistant scripts that aggregate events from multiple calendars into compact payloads and push them to the device

Key responsibilities:
- Local: grid layout, weekday alignment, weekend/past highlighting, today border, dots visibility, work hours text
- Remote: event aggregation, holiday/school holiday detection, work shift extraction, day detail lines

**Section sources**
- [calendar_popup.yaml:23-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L189)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

## Architecture Overview
The calendar popup uses a hybrid approach:
- The device calculates the month grid locally using SNTP time
- Home Assistant provides enriched data (work days, holidays, school holidays, appointments, birthdays) as compact payloads
- A stale-while-revalidate cache ensures immediate display while refreshing in the background

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "calendar_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant Device as "tab5_custom.cpp/.h"
participant HA as "tab5_calendar.yaml"
participant Cal as "HA Calendars"
User->>UI : Open calendar
UI->>Scripts : tab5_cal_render
Scripts->>Device : cal_render_month(SNTP date)
Device-->>UI : Grid numbers, today, weekends, past
Scripts->>Device : check cache (needs_fetch/stale?)
alt Missing or stale
Scripts->>HA : script.tab5_calendrier_mois(year, month)
HA->>Cal : get_events (filtered windows)
HA-->>Scripts : codes, heures, details
Scripts->>Device : store month data (cache)
Device-->>UI : Apply codes/hours/dots
end
User->>UI : Tap day cell
UI->>Scripts : tab5_cal_day_tap(cell_idx)
Scripts->>Device : resolve ISO date
alt Embedded details available
Scripts->>Device : read cached day detail
Device-->>UI : Show day detail
else Fallback
Scripts->>HA : script.tab5_calendrier_jour(date)
HA-->>Scripts : payload lines
Scripts->>Device : render day detail
Device-->>UI : Show day detail
end
```

**Diagram sources**
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.cpp:2624-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2624-L2928)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

## Detailed Component Analysis

### SNTP-Based Date Calculation and Local Rendering
- The device reads current date/time from SNTP and uses it to:
  - Initialize view year/month when opening the calendar
  - Compute weekday alignment for the first day of the month
  - Determine number of days in the month
  - Highlight today’s cell with a border and special color
  - Dim past dates and weekends
- Weekday computation uses a pure algorithm without external dependencies, ensuring correct behavior across leap years and time zones.

```mermaid
flowchart TD
Start(["Open calendar"]) --> ReadSNTP["Read SNTP time"]
ReadSNTP --> InitView["Set view_year/view_month from SNTP"]
InitView --> RenderMonth["Render month grid"]
RenderMonth --> CalcFirstCol["Compute first column (weekday of 1st)"]
CalcFirstCol --> LoopCells["Loop 42 cells"]
LoopCells --> IsInMonth{"Day within month?"}
IsInMonth -- No --> ClearCell["Clear number/sub/dots/background"]
IsInMonth -- Yes --> ApplyCode["Apply code bits (work/holiday/vacation/appointment/birthday)"]
ApplyCode --> ApplyHours["Apply work hours if present"]
ApplyCode --> HighlightToday["Highlight today / weekend / past"]
HighlightToday --> NextCell["Next cell"]
ClearCell --> NextCell
NextCell --> End(["Grid ready"])
```

**Diagram sources**
- [tab5-scripts.yaml:660-675](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L675)
- [tab5_custom.cpp:2710-2738](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2738)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)

**Section sources**
- [tab5-scripts.yaml:660-675](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L675)
- [tab5_custom.cpp:2710-2738](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2738)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)

### Monthly Grid Navigation
- Previous/Next buttons adjust view_month and wrap around years
- Today button jumps to the current month based on SNTP time
- Each navigation action closes the day detail sub-popup and re-renders the month

```mermaid
sequenceDiagram
participant UI as "calendar_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant Device as "tab5_custom.cpp/.h"
UI->>Scripts : btn_cal_prev pressed
Scripts->>Scripts : decrement month/year if needed
Scripts->>Device : hide day detail
Scripts->>Device : cal_render_month()
UI->>Scripts : btn_cal_next pressed
Scripts->>Scripts : increment month/year if needed
Scripts->>Device : hide day detail
Scripts->>Device : cal_render_month()
UI->>Scripts : btn_cal_today pressed
Scripts->>Device : set view to SNTP year/month
Scripts->>Device : hide day detail
Scripts->>Device : cal_render_month()
```

**Diagram sources**
- [calendar_popup.yaml:48-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L48-L102)
- [tab5-scripts.yaml:788-819](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L788-L819)

**Section sources**
- [calendar_popup.yaml:48-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L48-L102)
- [tab5-scripts.yaml:788-819](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L788-L819)

### Day Cell Rendering with Event Indicators
- Each cell shows:
  - Day number with color priority: today > past > holiday > weekend > normal
  - Work hours string if present; early shifts highlighted distinctly
  - Appointment dot (gold) and birthday dot (pink) visibility based on code bits
  - Background tint for school holidays and border highlight for today
- Cells outside the current month are cleared and non-interactive

```mermaid
classDiagram
class CalCellUI {
+lv_obj_t* cell
+lv_obj_t* num
+lv_obj_t* sub
+lv_obj_t* dot
+lv_obj_t* dot2
}
class CalMonthData {
+string codes
+string heures
+string details
+bool has_details
+uint32_t stored_at
}
CalMonthData --> CalCellUI : "drives rendering of 42 cells"
```

**Diagram sources**
- [tab5_custom.h:537-555](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L555)
- [tab5_custom.cpp:2628-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2677)
- [tab5_custom.cpp:2786-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2786-L2839)

**Section sources**
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)
- [tab5_custom.cpp:2786-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2786-L2839)

### Day Detail Sub-Popup
- Tapping a cell opens a sub-popup showing up to six detail lines
- Lines are typed (work, holiday, school holidays, appointment, birthday, civil holiday) with icons and colors
- If embedded details are available from the month payload, they are shown instantly; otherwise, a fallback day script is called

```mermaid
sequenceDiagram
participant UI as "calendar_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant Device as "tab5_custom.cpp/.h"
participant HA as "tab5_calendar.yaml"
UI->>Scripts : tab5_cal_day_tap(cell_idx)
Scripts->>Device : resolve ISO date
alt Embedded detail exists
Scripts->>Device : read cached day detail
Device-->>UI : render day detail immediately
else Fallback
Scripts->>HA : script.tab5_calendrier_jour(date)
HA-->>Scripts : payload lines
Scripts->>Device : render day detail
Device-->>UI : show lines
end
```

**Diagram sources**
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5_custom.cpp:2861-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2928)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

**Section sources**
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)
- [tab5_custom.cpp:2861-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2928)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

### Home Assistant Integration and Event Filtering
- The month script queries multiple calendar entities:
  - Work calendar (events tagged “Travail”)
  - French holidays calendar (with a whitelist of known holidays)
  - Family calendar (appointments)
  - Birthdays calendar (birthdays)
- For each day in the requested month:
  - School holidays (Zone A) are applied from a static table
  - Work vs appointment classification is determined by summary content
  - A per-day bitmask encodes flags: work, holiday, school holidays, appointment, birthday
  - Work hours are extracted as a start-end range for the day
- The day script builds detailed lines with types and sanitized text, limited to six lines

```mermaid
flowchart TD
Start(["script.tab5_calendrier_mois"]) --> GetEvents["Query calendars (work, holidays, family, birthdays)"]
GetEvents --> BuildCodes["For each day: build bitmask (work/holiday/vacation/appointment/birthday)"]
BuildCodes --> BuildHours["Extract work hours per day"]
BuildHours --> PushPayload["Push codes/heures/details to device"]
PushPayload --> End(["Device renders grid"])
```

**Diagram sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

**Section sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

### Work Schedule Integration
- Work schedule data comes from the work calendar and is represented as:
  - Per-day bitmask flag indicating a work day
  - Per-day hours string (“HH:MM-HH:MM”) displayed in the cell
  - Early shift detection highlights work hours distinctly
- Alarm scheduling integrates with work schedule data to compute next ring times respecting rest periods and boundaries

```mermaid
flowchart TD
ShiftStart["Parse shift start"] --> LeadTime["Apply lead time and bounds"]
ShiftEndPrev["Parse previous day shift end"] --> RestCheck{"Rest period required?"}
RestCheck -- Yes --> EnforceRest["Enforce minimum rest before alarm"]
RestCheck -- No --> Finalize["Finalize alarm minute"]
LeadTime --> Finalize
EnforceRest --> Finalize
```

**Diagram sources**
- [alarm_clock.cpp:28-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L28-L153)

**Section sources**
- [tab5_calendar.yaml:196-216](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L196-L216)
- [tab5_custom.cpp:2814-2826](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2814-L2826)
- [alarm_clock.cpp:28-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L28-L153)

### Customization Options
- Appearance tokens and styles are centralized; colors and fonts referenced in the calendar UI derive from shared style definitions
- Legend displays semantic meanings for visual indicators (today, work hours, holidays, school holidays, appointments, birthdays)
- Users can customize:
  - Calendar entity mappings in Home Assistant (which calendars provide work, holidays, family, birthdays)
  - School holiday ranges for their region (static table in the script)
  - Holiday whitelist to control which entries mark a day as a holiday
  - Work calendar event naming conventions (e.g., “Travail” tag)

**Section sources**
- [calendar_popup.yaml:157-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L157-L189)
- [tab5_calendar.yaml:58-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L58-L90)
- [tab5_calendar.yaml:144-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L144-L193)

## Dependency Analysis
- UI depends on LVGL objects defined in YAML and rendered by C++ functions
- Scripts coordinate between UI and Home Assistant services
- C++ module encapsulates rendering, caching, and helper functions
- Home Assistant scripts depend on configured calendar entities and static tables

```mermaid
graph LR
UI["calendar_popup.yaml"] --> S["tab5-scripts.yaml"]
S --> C["tab5_custom.cpp/.h"]
S --> H["tab5_calendar.yaml"]
H --> CA["Home Assistant Calendars"]
C --> UI
```

**Diagram sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.cpp:2624-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2624-L2928)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.cpp:2624-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2624-L2928)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

## Performance Considerations
- Stale-while-revalidate cache:
  - Displays cached data immediately even if older than TTL
  - Silently refreshes in background when stale
- Eviction policy:
  - Keeps only adjacent months (M-1, M, M+1) to limit memory usage
- Efficient rendering:
  - Static arrays of LVGL object pointers avoid repeated allocations
  - Compact payloads reduce network overhead
- Optimized event queries:
  - Filters events to relevant windows and ignores past events where possible

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Calendar not updating:
  - Verify SNTP time validity; without valid time, calendar initialization is skipped
  - Check whether month data is missing or stale; ensure scripts trigger fetches
- Day detail shows “Loading…” or “Home Assistant offline”:
  - Embedded details may be absent; fallback script will be invoked
  - Ensure Home Assistant connectivity and calendar entities are available
- Incorrect holiday marking:
  - Confirm holiday whitelist matches expected entries
  - Validate school holiday ranges for your region
- Work hours not displayed:
  - Ensure work calendar events include proper tags and timestamps
  - Verify hours extraction logic receives valid start/end times

**Section sources**
- [tab5-scripts.yaml:660-675](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L675)
- [tab5_custom.cpp:2861-2882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2882)
- [tab5_calendar.yaml:90-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L119)

## Conclusion
The calendar and planning popup combines robust local rendering with rich remote enrichment. SNTP-based date calculation ensures accurate grid layout, while Home Assistant scripts provide dynamic work schedules, holidays, school holidays, appointments, and birthdays. The design emphasizes responsiveness through caching, efficient payloads, and clear visual indicators, making it both performant and user-friendly.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Contracts and Payloads
- Month payload:
  - codes: 62 hex characters (2 per day) encoding bit flags
  - heures: 31 fields separated by “|”, each “HH:MM-HH:MM” or empty
  - details: optional 31 fields separated by “~”, each “type|text;...” or empty
- Day detail payload:
  - Up to six lines, each “type|text”, joined by “;”
  - Types include work, holiday, school holidays, appointment, birthday, civil holiday

**Section sources**
- [tab5_calendar.yaml:9-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L9-L14)
- [tab5_custom.cpp:2884-2928](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2884-L2928)