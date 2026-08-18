# Calendar and Planning System

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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

## Introduction
This document explains the calendar and planning system that renders a monthly 7×6 grid on the device, computes dates locally from SNTP time, and enriches each day with Home Assistant calendar data. It covers:
- Monthly grid rendering and local date math (weekday calculation, month length, today/past/weekend detection).
- Color-coded markers for work hours, public holidays, school holidays, appointments, and birthdays.
- Tap-to-detail sub-popup showing enriched day content from Home Assistant.
- Integration with multiple Home Assistant calendar entities and scripts that compute per-day codes and details.
- Date calculation algorithms, timezone handling via SNTP, and holiday detection mechanisms.
- Entity mapping, payload contracts, and relationship between work schedule data and visual indicators.
- Performance considerations for efficient rendering and synchronization with Home Assistant.

## Project Structure
The calendar spans two layers:
- Device UI and logic (LVGL + ESPHome C++):
  - UI layout for the monthly popup and day detail sub-popup.
  - Local rendering of the 7×6 grid using SNTP-based dates.
  - In-memory cache for monthly payloads with TTL and eviction.
- Home Assistant backend:
  - Scripts to fetch events from multiple calendars and push compact payloads back to the device.
  - Day detail generation for the tap-to-detail sub-popup.

```mermaid
graph TB
A["Device UI<br/>calendar_popup.yaml"] --> B["Grid Cells<br/>cal_day_cell.yaml"]
B --> C["Local Rendering<br/>cal_render_month()"]
C --> D["Month Cache<br/>s_cal_month_cache"]
D --> E["Day Detail Sub-popup<br/>cal_show_day_detail_loading()<br/>cal_render_day_detail()"]
A --> F["Scripts & Navigation<br/>tab5-scripts.yaml"]
F --> G["HA Scripts<br/>tab5_calendrier_mois / tab5_calendrier_jour"]
G --> H["Calendar Entities<br/>Work, Holidays, Family, Birthdays"]
H --> G
G --> F
```

**Diagram sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.cpp:2861-2927](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2927)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.cpp:2861-2927](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2927)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

## Core Components
- Monthly grid UI:
  - 7×6 grid of reusable cells with labels for day number, optional work hours, and indicator dots for appointments and birthdays.
  - Header navigation (previous/next month, “Today”) and legend explaining visual markers.
- Local rendering engine:
  - Computes weekday using an algorithm independent of system timezones.
  - Determines days-in-month including leap years.
  - Highlights today, past days, weekends, and applies background/border styles based on HA-provided codes.
- Month cache:
  - Stores per-month payloads (codes, work hours, optional embedded details) with timestamps.
  - Supports stale-while-revalidate and eviction to keep only adjacent months.
- Day detail sub-popup:
  - Shows up to six lines of enriched information for the selected day.
  - Uses embedded details when available; otherwise triggers a request to HA for on-demand enrichment.

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2628-2707](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2707)
- [tab5_custom.cpp:2710-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2839)
- [tab5_custom.cpp:2861-2927](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2927)

## Architecture Overview
The system uses a split architecture:
- Device-side:
  - Renders the grid immediately using SNTP-derived dates.
  - Applies color coding and indicators from cached HA payloads.
  - Opens a day detail sub-popup on cell taps, either from embedded details or by requesting fresh data.
- Home Assistant-side:
  - Aggregates events from multiple calendar entities.
  - Produces compact payloads: per-day bitmasks and work hour ranges for the month view; structured lines for the day detail view.
  - Pushes updates back to the device via ESPHome services.

```mermaid
sequenceDiagram
participant User as "User"
participant Device as "Device UI<br/>calendar_popup.yaml"
participant Render as "Local Render<br/>cal_render_month()"
participant Cache as "Month Cache<br/>s_cal_month_cache"
participant Scripts as "ESPHome Scripts<br/>tab5-scripts.yaml"
participant HA as "HA Scripts<br/>tab5_calendar.yaml"
participant Calendars as "Calendar Entities"
User->>Device : Open calendar popup
Device->>Render : cal_render_month(view_year, view_month)
Render->>Cache : Check if month present
alt Month missing or stale
Device->>Scripts : Execute tab5_cal_render
Scripts->>HA : Call script.tab5_calendrier_mois(year, month)
HA->>Calendars : calendar.get_events(start,end)
Calendars-->>HA : Events
HA-->>Scripts : Payload (codes, heures, details?)
Scripts-->>Device : Update service call
Device->>Cache : Store month data
Device->>Render : Re-render with HA data
else Month cached
Render->>Cache : Read codes/heures/details
Render-->>Device : Apply colors, hours, dots
end
User->>Device : Tap cell
Device->>Render : cal_date_for_cell()
alt Embedded detail available
Render-->>Device : Show day detail instantly
else No embedded detail
Device->>HA : script.tab5_calendrier_jour(date)
HA-->>Device : Day detail payload
Device->>Render : cal_render_day_detail(payload)
end
```

**Diagram sources**
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.cpp:2861-2927](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2927)

## Detailed Component Analysis

### Monthly Grid Rendering and Visual Indicators
- Grid layout:
  - 42 cells arranged in 7 columns × 6 rows, Monday-first alignment.
  - Each cell includes: day number label, optional work hours label, appointment dot, birthday dot, and a transparent button to open the day detail.
- Local date math:
  - Weekday computed via an algorithm independent of system timezones.
  - Days-in-month computed with leap year rules.
  - Today detection compares view year/month/day against SNTP-derived current date.
  - Past detection compares view date against current date.
- Visual encoding:
  - Background tint for school holidays.
  - Border highlight for today.
  - Weekend dimming for Saturday/Sunday.
  - Work hours displayed inside cells; early shifts (< 9:00 start) highlighted.
  - Appointment and birthday dots shown when corresponding bits are set.

```mermaid
flowchart TD
Start(["Open Month View"]) --> ComputeFirstCol["Compute first column offset<br/>weekday of 1st"]
ComputeFirstCol --> LoopCells["Loop 42 cells"]
LoopCells --> ValidDay{"Cell within month?"}
ValidDay --> |No| ClearCell["Clear text, hide dots,<br/>transparent bg/border"]
ValidDay --> |Yes| LoadCode["Load bitmask from cache"]
LoadCode --> SetNumber["Set day number"]
SetNumber --> DetectTodayPastWeekend["Detect today/past/weekend"]
DetectTodayPastWeekend --> ApplyColors["Apply number color,<br/>background tint,<br/>border highlight"]
ApplyColors --> HoursCheck{"Has work hours?"}
HoursCheck --> |Yes| ShowHours["Show HH:MM-HH:MM,<br/>early shift color if <9h"]
HoursCheck --> |No| HideHours["Hide hours"]
ShowHours --> DotsCheck{"Bits RDV/Anniv?"}
HideHours --> DotsCheck
DotsCheck --> ShowDots["Show appointment/birthday dots"]
ShowDots --> NextCell["Next cell"]
NextCell --> LoopCells
ClearCell --> NextCell
```

**Diagram sources**
- [tab5_custom.cpp:2710-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2839)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

**Section sources**
- [calendar_popup.yaml:104-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L155)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom.cpp:2710-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2839)

### Day Detail Sub-popup and On-Demand Enrichment
- Opening:
  - Tap on a cell computes the ISO date for that cell.
  - If embedded detail exists in the month cache, it is rendered instantly.
  - Otherwise, the sub-popup shows a loading status and requests HA to build detailed lines.
- Payload parsing:
  - Up to six lines, each typed (work, holiday, school holidays, appointment, birthday, civil holiday).
  - Icons and colors mapped per type; UTF-8 normalization applied.
- Fallback behavior:
  - When embedded details are absent (e.g., older HA versions or clamped event windows), the system falls back to the day script to generate lines.

```mermaid
sequenceDiagram
participant User as "User"
participant Device as "Device UI"
participant Render as "cal_date_for_cell()<br/>cal_cached_day_detail()"
participant HA as "script.tab5_calendrier_jour"
participant Parser as "cal_render_day_detail()"
User->>Device : Tap cell
Device->>Render : Get ISO date and check embedded detail
alt Embedded detail present
Render-->>Device : Return detail string
Device->>Parser : Parse and render lines
Parser-->>Device : Show icons + texts
else No embedded detail
Device->>HA : Request day detail
HA-->>Device : Payload "type|text;..."
Device->>Parser : Parse and render lines
Parser-->>Device : Show icons + texts
end
```

**Diagram sources**
- [tab5_custom.cpp:2841-2927](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2841-L2927)
- [tab5-calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)

**Section sources**
- [tab5_custom.cpp:2841-2927](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2841-L2927)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-scripts.yaml:854-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L877)

### Home Assistant Scripts and Calendar Entity Mapping
- Month script:
  - Queries four calendar entities over a bounded window:
    - Work calendar (events containing “Travail”).
    - Public holidays and other French holidays.
    - Family calendar (appointments).
    - Birthdays calendar.
  - Builds per-day bitmask:
    - Bit 1: Work
    - Bit 2: Public holiday
    - Bit 4: School holidays (Zone A static table)
    - Bit 8: Appointment
    - Bit 16: Birthday
  - Builds per-day work hours range (HH:MM-HH:MM) for work events starting on that day.
  - Optionally builds embedded day details (31 fields separated by ~).
  - Sends payload via ESPHome service to update the device.
- Day script:
  - Queries the same calendar entities for the selected day.
  - Produces up to six lines with typed entries and sanitized text.
  - Sends payload via ESPHome service to update the day detail sub-popup.

```mermaid
classDiagram
class HAMonthScript {
+variables : year, month
+get_events() : events[]
+build_bitmask() : codes
+build_work_hours() : heures
+build_details() : details?
+push_to_device()
}
class HADayScript {
+variables : date
+get_events() : events[]
+build_lines() : payload
+push_to_device()
}
class CalendarEntities {
+Work
+PublicHolidays
+Family
+Birthdays
}
HAMonthScript --> CalendarEntities : "queries"
HADayScript --> CalendarEntities : "queries"
```

**Diagram sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

**Section sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

### Date Calculation Algorithms and Timezone Handling
- Local weekday computation:
  - Uses a well-known algorithm to determine the weekday without relying on system time functions, ensuring correctness across all Gregorian dates.
- Days-in-month:
  - Includes leap year checks for February.
- Today and past detection:
  - Compares view year/month/day against SNTP-derived current date.
- Timezone handling:
  - The device relies on SNTP for accurate local time; date calculations use this time to avoid DST edge cases near midnight by normalizing to noon before computing offsets.
  - HA scripts use HA’s own timezone-aware datetime handling for event queries and boundaries.

**Section sources**
- [tab5_custom.cpp:2710-2725](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2725)
- [tab5_custom.cpp:2799-2803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2799-L2803)
- [tab5_custom.cpp:173-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L173-L187)
- [tab5_calendar.yaml:90-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L119)

### Holiday Detection Mechanisms
- Public holidays:
  - Filtered from the public holidays calendar by a whitelist of known holiday titles to avoid marking non-holiday civil events as holidays.
- School holidays:
  - Static table for Zone A (Bordeaux/Landes) with intervals expressed in local dates; verified against official sources and includes estimated future periods where necessary.
- Appointments and birthdays:
  - Derived from family and birthdays calendars; marked as appointments or birthdays respectively.

**Section sources**
- [tab5_calendar.yaml:58-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L58-L89)
- [tab5_calendar.yaml:148-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L148-L189)

### Relationship Between Work Schedule Data and Visual Indicators
- Work hours:
  - Displayed inside cells as a range; early shifts (< 9:00 start) are highlighted distinctly.
- Work bit:
  - Sets the “work” flag for the day, used primarily for alarm scheduling and planning context elsewhere in the system.
- Visual hierarchy:
  - Today > Past > Holiday > Weekend > Normal for day number coloring.
  - Background tint for school holidays; border highlight for today.
  - Dots for appointments and birthdays overlay the cell corner.

**Section sources**
- [tab5_custom.cpp:2806-2837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2806-L2837)
- [tab5_custom.cpp:167-171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L167-L171)

## Dependency Analysis
- Device dependencies:
  - LVGL widgets defined in calendar_popup.yaml and cal_day_cell.yaml.
  - C++ rendering and caching in tab5_custom.h/.cpp.
  - Script orchestration in tab5-scripts.yaml for opening, rendering, navigating, and tapping.
- Home Assistant dependencies:
  - Calendar entities for work, holidays, family, and birthdays.
  - Scripts to compute payloads and push updates to the device.

```mermaid
graph LR
UI["calendar_popup.yaml"] --> Cell["cal_day_cell.yaml"]
UI --> Scripts["tab5-scripts.yaml"]
Scripts --> Cpp["tab5_custom.h/.cpp"]
Scripts --> HAScripts["tab5_calendar.yaml"]
HAScripts --> Calendars["Calendar Entities"]
Calendars --> HAScripts
HAScripts --> Scripts
Cpp --> UI
```

**Diagram sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2628-2707](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2707)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5-scripts.yaml:660-877](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L877)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2628-2707](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2707)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

## Performance Considerations
- Immediate rendering:
  - The grid is drawn locally using SNTP-derived dates so the UI remains responsive even without HA connectivity.
- Stale-while-revalidate:
  - Cached month data is displayed immediately; background refresh occurs if data is older than a threshold.
- Eviction policy:
  - Only three months (M-1, M, M+1) are kept in memory to minimize SRAM usage.
- Efficient payload formats:
  - Compact bitmask strings and delimited fields reduce network overhead and parsing cost.
- Event window bounds:
  - HA scripts bound event queries to avoid fetching unnecessary past events, improving performance.
- Pre-fetching:
  - Adjacent months are silently pre-fetched during rendering to improve navigation speed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Calendar not updating:
  - Verify SNTP time is valid; without it, reliable date calculations cannot occur.
  - Ensure HA scripts are reachable and that calendar entities are configured correctly.
- Missing day details:
  - If embedded details are absent, the system falls back to the day script; confirm the day script runs and returns a payload.
- Incorrect holiday marking:
  - Confirm the whitelist of known holidays matches your calendar source and that events have expected titles.
- Performance issues:
  - Check cache eviction and TTL settings; ensure only adjacent months are cached.
  - Validate event query windows in HA scripts to avoid excessive data retrieval.

**Section sources**
- [tab5-scripts.yaml:660-675](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L675)
- [tab5_calendar.yaml:120-131](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L131)
- [tab5_custom.cpp:2649-2662](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2649-L2662)

## Conclusion
The calendar and planning system combines robust local rendering with dynamic enrichment from Home Assistant. It delivers a responsive monthly grid with clear visual indicators for work, holidays, school breaks, appointments, and birthdays. The design emphasizes performance through caching, bounded event queries, and compact payloads, while maintaining accuracy via SNTP-based date calculations and careful timezone handling. The tap-to-detail sub-popup provides rich contextual information on demand, ensuring users can quickly understand their schedule at a glance.