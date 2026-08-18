# Monthly Calendar Service

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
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
10. [Appendices](#appendices)

## Introduction
This document provides detailed API documentation for the monthly calendar service tab5_maj_calendrier_mois used by the Tab5 device to update its monthly calendar popup view. It explains the service parameters, payload contracts, caching and deferred rendering behavior, integration with Home Assistant scripts and LVGL UI components, and performance considerations for large datasets.

The monthly calendar is rendered locally on the device (month grid, weekends, “today” highlight), while Home Assistant enriches it with work days, holidays, school vacations, appointments, birthdays, and work hours. The service pushes compact payloads that are cached on-device; re-rendering only occurs when the calendar popup is open for the specific month/year.

## Project Structure
The monthly calendar feature spans three layers:
- Home Assistant backend: script.tab5_calendrier_mois builds the payload from multiple calendars and calls the ESPHome service.
- ESPHome API layer: service tab5_maj_calendrier_mois stores data in cache and triggers a re-render if the correct month is visible.
- Device UI: LVGL components render the 7x6 grid and day detail sub-popup.

```mermaid
graph TB
HA["Home Assistant<br/>script.tab5_calendrier_mois"] --> API["ESPHome API<br/>service tab5_maj_calendrier_mois"]
API --> Cache["Device Cache<br/>s_cal_month_cache"]
API --> Render["Render Trigger<br/>tab5_cal_render"]
Render --> UI["LVGL UI<br/>calendar_popup + cal_day_cell"]
UI --> Detail["Day Detail Sub-popup<br/>cal_day_popup"]
```

**Diagram sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_custom_cpp:2664-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2677)
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell_yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

**Section sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

## Core Components
- Service definition and handler: tab5_maj_calendrier_mois receives annee, mois, codes, heures, details; stores data via cal_store_month_data and re-renders if the popup is open for the same year/month.
- Payload builder: script.tab5_calendrier_mois aggregates events from multiple calendars and constructs codes (62 hex chars), heures (31 fields), and details (31 fields).
- Caching and rendering: cal_store_month_data persists month data with TTL; cal_month_needs_fetch decides whether to request new data; cal_render_month applies cached enrichment to the local grid.
- UI components: calendar_popup defines the modal and grid; cal_day_cell defines each cell’s widgets updated by the renderer.

Key responsibilities:
- Home Assistant: compute bit flags per day, build delimited strings, call the service.
- ESPHome API: validate inputs, store in cache, trigger UI refresh conditionally.
- LVGL: draw grid, apply colors and dots based on bits, show work hours, handle tap-to-detail.

**Section sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_custom_h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom_cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell_yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

## Architecture Overview
The monthly calendar flow integrates Home Assistant event aggregation with on-device rendering and caching.

```mermaid
sequenceDiagram
participant FW as "Firmware"
participant Scripts as "tab5-scripts.yaml"
participant HA as "script.tab5_calendrier_mois"
participant API as "service tab5_maj_calendrier_mois"
participant Cache as "s_cal_month_cache"
participant UI as "LVGL calendar_popup"
FW->>Scripts : Open calendar / navigate months
Scripts->>FW : cal_render_month(cells, lbl_month, view_year, view_month, today...)
Scripts->>HA : homeassistant.service(tab5_calendrier_mois, annee, mois) IF needs fetch
HA->>HA : calendar.get_events(start,end)
HA-->>API : esphome.tab5_ha_hmi_tab5_maj_calendrier_mois(annee, mois, codes, heures, details)
API->>Cache : cal_store_month_data(...)
API->>UI : if popup open AND matches year/month -> execute tab5_cal_render
UI-->>UI : Apply cached codes/heures/details to cells
```

**Diagram sources**
- [tab5_scripts_yaml:628-645](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L628-L645)
- [tab5_calendar_yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_custom_cpp:2664-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2677)

## Detailed Component Analysis

### Service: tab5_maj_calendrier_mois
- Purpose: Receive monthly calendar enrichment data and update the device UI if the calendar popup is currently showing the target month/year.
- Parameters:
  - annee: string representing the requested year.
  - mois: string representing the month (1–12).
  - codes: string of 62 hex characters (2 per day up to 31 days). Each byte encodes day properties using bit flags:
    - 1 = work days
    - 2 = holidays
    - 4 = school vacations (Zone A)
    - 8 = appointments
    - 16 = birthdays
  - heures: string with 31 fields separated by “|”, each field is “HH:MM-HH:MM” or empty if no work hours.
  - details: optional string with 31 fields separated by “~”, each field is “type|text;...” (same contract as daily detail); empty indicates absence of embedded details.
- Behavior:
  - Stores data in s_cal_month_cache via cal_store_month_data.
  - If the calendar popup is open and the current view matches the received year/month, executes tab5_cal_render to re-render the grid with enriched data.
  - Uses TTL-based staleness checks elsewhere to decide silent refreshes.

Payload construction examples (from Home Assistant):
- codes: built by iterating days 1..31, computing bit flags per day from calendar events and static vacation ranges, then formatting each day’s flag as two uppercase hex digits.
- heures: for each day, if there is a work event starting on that day, format start and end times as HH:MM-HH:MM; otherwise leave empty.
- details: optional; when provided, contains per-day detail lines; if absent or empty, the firmware falls back to fetching day details via tab5_maj_calendrier_jour.

**Section sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_calendar_yaml:137-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L137-L221)
- [tab5_custom_h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom_cpp:2664-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2703)

### Caching Mechanism
- Storage: s_cal_month_cache maps a key derived from year/month to CalMonthData containing codes, heures, details, has_details flag, and stored_at timestamp.
- Key generation: cal_cache_key(year, month) = year * 12 + (month - 1).
- Fetch decision: cal_month_needs_fetch returns true if the month is not present in cache.
- Staleness: cal_month_is_stale compares stored_at with current millis against TTL (default 10 minutes).
- Eviction: cal_cache_evict_distant keeps only months within ±1 of the current view, ensuring at most 3 entries.
- Store: cal_store_month_data validates year/month, sets has_details based on non-empty details, records stored_at, and inserts into cache.
- Retrieval: cal_month_has_details and cal_cached_day_detail allow checking and reading embedded details for a given day.

```mermaid
flowchart TD
Start(["Receive tab5_maj_calendrier_mois"]) --> Validate["Validate annee/mois"]
Validate --> Store["Store in s_cal_month_cache"]
Store --> CheckPopup{"Popup open AND view == received year/month?"}
CheckPopup --> |Yes| ReRender["Execute tab5_cal_render"]
CheckPopup --> |No| End(["Idle until next open/render"])
```

**Diagram sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_custom_cpp:2643-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2643-L2677)

**Section sources**
- [tab5_custom_cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)
- [tab5_custom_h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)

### UI Integration and Rendering
- Grid layout: calendar_popup.yaml defines a 7x6 grid (42 cells) with Monday-first alignment, headers, navigation buttons, legend, and a day detail sub-popup.
- Cell template: cal_day_cell.yaml defines reusable cell widgets (number label, work hours label, appointment dot, birthday dot, invisible button for tap handling).
- Rendering: cal_render_month computes local date math (weekdays, weekends, “today”), then applies cached enrichment (codes, heures, details) to update cell backgrounds, borders, labels, and dots.
- Day detail: When a cell is tapped, the firmware opens cal_day_popup and either uses embedded details (if available) or requests day details via tab5_maj_calendrier_jour.

```mermaid
classDiagram
class CalCellUI {
+lv_obj_t* cell
+lv_obj_t* num
+lv_obj_t* sub
+lv_obj_t* dot
+lv_obj_t* dot2
}
class CalDetailLineUI {
+lv_obj_t* icon
+lv_obj_t* txt
}
class CalendarPopup {
+grid_42_cells
+lbl_month
+day_detail_popup
}
CalendarPopup --> CalCellUI : "uses 42 instances"
CalendarPopup --> CalDetailLineUI : "renders up to 6 lines"
```

**Diagram sources**
- [tab5_custom_h:544-555](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L544-L555)
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell_yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

**Section sources**
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell_yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)
- [tab5_custom_h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)

### Home Assistant Script: script.tab5_calendrier_mois
- Inputs: annee (year), mois (month).
- Data sources:
  - Work calendar (events with “Travail” in summary).
  - Public holidays calendar (filtered by known holiday names).
  - Family calendar (appointments).
  - Birthdays calendar (birthdays).
  - Static school vacation ranges (Zone A).
- Processing:
  - Computes start/end window for get_events; clamps to today for current month to avoid past events.
  - Iterates days 1..31, determines flags per day, builds codes string (62 hex chars).
  - Builds heures string (31 pipe-delimited fields).
  - Optionally builds details string (31 tilde-delimited fields); if empty, firmware falls back to daily detail service.
- Output: Calls esphome.tab5_ha_hmi_tab5_maj_calendrier_mois with constructed payload.

Bit flag calculation:
- For each day, initialize flags to zero.
- Set work flag if a work event covers the day.
- Set holiday flag if a public holiday covers the day and name is whitelisted.
- Set vacation flag if the day falls within any Zone A vacation interval.
- Set appointment flag if any family event covers the day.
- Set birthday flag if any birthday event covers the day.
- Combine flags into a single byte and format as two uppercase hex digits.

Example payload construction references:
- codes: loop over days, compute flags, append formatted hex.
- heures: loop over days, find first work event starting on that day, format time range.
- details: optional; same structure as daily detail payload.

**Section sources**
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

### Navigation and Pre-fetching
- On calendar open or month change, firmware renders the month locally and checks if data is needed via cal_month_needs_fetch.
- If needed, it calls script.tab5_calendrier_mois with the current view’s year/month.
- Pre-fetching adjacent months (M-1, M+1) can be triggered during navigation to keep cache warm.

**Section sources**
- [tab5_scripts_yaml:628-645](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L628-L645)
- [tab5_scripts_yaml:749-783](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L749-L783)

## Dependency Analysis
- Home Assistant script depends on multiple calendar entities and static vacation tables.
- ESPHome API depends on LVGL widget IDs and global state to determine visibility and current view.
- Firmware rendering depends on SNTP time for accurate “today” highlighting and weekday calculations.
- UI components depend on consistent IDs and layouts defined in YAML.

```mermaid
graph LR
HA_Calendars["Home Assistant Calendars"] --> Script["script.tab5_calendrier_mois"]
Script --> API_Service["service tab5_maj_calendrier_mois"]
API_Service --> Cache["s_cal_month_cache"]
Cache --> Renderer["cal_render_month"]
Renderer --> LVGL_UI["calendar_popup + cal_day_cell"]
```

**Diagram sources**
- [tab5_calendar_yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_custom_cpp:2664-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2677)
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

**Section sources**
- [tab5_calendar_yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_custom_cpp:2664-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2677)

## Performance Considerations
- Deferred rendering: The service only triggers re-rendering when the calendar popup is open and the view matches the received month/year, avoiding unnecessary UI updates.
- Caching with TTL: Month data is cached with timestamps; stale data (>10 minutes default) can trigger silent refreshes without blocking UI.
- Memory management: Cache eviction keeps only the current month and adjacent months (max 3 entries), preventing unbounded memory growth.
- Payload size: Compact encoding (hex flags, delimited strings) minimizes network overhead and parsing cost.
- Local computation: Date math (weekdays, weekends, “today”) is computed on-device, reducing dependency on HA for basic grid layout.

Optimization recommendations:
- Ensure details payload is provided when possible to avoid extra round-trips for day details.
- Use pre-fetching for adjacent months during navigation to reduce latency.
- Monitor cache size and TTL to balance freshness and memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty codes or heures: Verify Home Assistant script outputs non-empty strings; check calendar entity availability and event coverage.
- Missing details: If details is empty, firmware falls back to daily detail service; ensure tab5_maj_calendrier_jour is functional.
- Popup not updating: Confirm the calendar popup is open and the view matches the received year/month; check LVGL widget IDs and flags.
- Stale data: Increase TTL or force refresh by navigating away and back; verify stored_at timestamps in cache.

Debugging steps:
- Inspect script.tab5_calendrier_mois logs for calendar queries and payload construction.
- Check ESPHome API logs for service invocation and cache operations.
- Validate LVGL widget visibility and IDs in calendar_popup.yaml and cal_day_cell.yaml.

**Section sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_calendar_yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [calendar_popup_yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

## Conclusion
The tab5_maj_calendrier_mois service provides a robust, efficient mechanism for updating the Tab5 monthly calendar popup with enriched data from Home Assistant. Its design emphasizes deferred rendering, compact payloads, and intelligent caching to maintain responsiveness and conserve resources. By integrating tightly with LVGL UI components and leveraging Home Assistant’s calendar capabilities, it delivers a seamless user experience for viewing work schedules, holidays, vacations, appointments, and birthdays.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Parameter Reference
- annee: string (year)
- mois: string (month 1–12)
- codes: string (62 hex chars, 2 per day; bit flags: 1=work, 2=holiday, 4=vacation, 8=appointment, 16=birthday)
- heures: string (31 pipe-delimited fields; “HH:MM-HH:MM” or empty)
- details: string (optional; 31 tilde-delimited fields; “type|text;...”)

**Section sources**
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_calendar_yaml:137-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L137-L221)

### Bit Flag Examples
- Work day only: 0x01
- Holiday only: 0x02
- School vacation only: 0x04
- Appointment only: 0x08
- Birthday only: 0x10
- Work + Appointment: 0x09
- Holiday + Vacation: 0x06

**Section sources**
- [tab5_custom_h:537-542](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L542)
- [tab5_calendar_yaml:137-195](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L137-L195)