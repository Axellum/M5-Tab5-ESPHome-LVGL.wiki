# Calendar and Planning Services

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the calendar and planning services that power the Tab5 monthly calendar popup and daily detail views. It focuses on:
- How Home Assistant scripts build encoded calendar payloads for a month and for a single day
- How the firmware receives, parses, caches, and renders these payloads
- The event type identification used by the calendar (work, holidays, school vacations, appointments, birthdays)
- The planning band behavior and how it is derived from daily schedule data

The services referenced here are:
- tab5_maj_calendrier_mois: receives monthly calendar data with hex-encoded day codes and work hours
- tab5_maj_calendrier_jour: receives daily detail lines for a tapped day
- tab5_maj_planning: legacy service to update the central planning band; now mostly replaced by local derivation after bulk forecast updates

## Project Structure
The calendar and planning features span Home Assistant configuration and ESPHome firmware:
- Home Assistant scripts compute calendar enrichment and push results via ESPHome API services
- ESPHome defines API services that call C++ functions to store and render calendar data
- Firmware maintains an in-memory cache per month to optimize rendering when the calendar popup is active

```mermaid
graph TB
HA["Home Assistant<br/>scripts.tab5_calendrier_mois / _jour"] --> API["ESPHome API<br/>tab5_maj_calendrier_mois / _jour"]
API --> Store["Firmware Cache<br/>cal_store_month_data()"]
Store --> Render["Calendar Rendering<br/>cal_render_month() / cal_render_day_detail()"]
UI["Calendar Popup UI<br/>calendar_popup.yaml"] --> Render
ForecastBulk["Forecast Bulk Update<br/>tab5_maj_previsions_jours_bulk"] --> Planning["Planning Band Derivation<br/>build_planning_lines_from_jours()"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2628-2700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2700)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

## Core Components
- Monthly calendar payload:
  - codes: 62 hex characters (two per day up to 31 days), each byte encodes bit flags for work, holiday, school vacation, appointment, birthday
  - heures: 31 pipe-separated fields representing work hours per day as "HH:MM-HH:MM" or empty if no work
  - details: optional 31 tilde-separated fields of day detail lines ("type|text;...") for instant popup rendering without extra round-trips
- Daily detail payload:
  - payload: up to six lines of the form "type|text", where types include work, holiday, school vacation, appointment, birthday, civil holiday
- Planning band:
  - Derived locally from forecast daily data after bulk updates; legacy service tab5_maj_planning remains for compatibility

Key firmware interfaces:
- cal_store_month_data(): stores monthly codes, heures, and optional details into a per-month cache
- cal_render_month(): renders the 7x6 grid using local date math and applies cached enrichment when available
- cal_render_day_detail(): renders the day detail sub-popup from a payload string
- build_planning_lines_from_jours(): builds two-line planning text from upcoming work schedules

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5-calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2628-2700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2700)
- [tab5_custom.cpp:900-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L900-L1099)

## Architecture Overview
The calendar flow uses a split between Home Assistant enrichment and firmware rendering:
- Firmware computes the calendar grid layout locally (day numbers, Monday-first alignment, weekends, today highlight)
- Home Assistant enriches each viewed month on demand with encoded day codes and work hours
- When a user taps a day, Home Assistant returns detailed lines; firmware can also use embedded details from the monthly payload to avoid a network round-trip
- A stale-while-revalidate cache keeps recent months fresh and allows immediate display even if data is slightly outdated

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Calendar Popup"
participant FW as "Firmware API"
participant HA as "Home Assistant Scripts"
participant Cal as "Calendar Entities"
User->>UI : Open monthly calendar
UI->>FW : Request month view (year, month)
FW->>FW : Check cache (cal_month_needs_fetch)
alt Month not cached or stale
FW->>HA : Call script.tab5_calendrier_mois(year, month)
HA->>Cal : Get events across calendars
HA-->>FW : Push tab5_maj_calendrier_mois(codes, heures, details)
FW->>FW : Store in cache (cal_store_month_data)
end
FW->>UI : Re-render month if visible (cal_render_month)
User->>UI : Tap a day
alt Embedded details available
FW->>UI : Show detail from cache (cal_cached_day_detail)
else No embedded details
FW->>HA : Call script.tab5_calendrier_jour(date)
HA-->>FW : Push tab5_maj_calendrier_jour(payload)
FW->>UI : Render detail (cal_render_day_detail)
end
```

**Diagram sources**
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5_custom.h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)
- [tab5_custom.cpp:2628-2700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2700)

## Detailed Component Analysis

### Monthly Calendar Service: tab5_maj_calendrier_mois
Purpose:
- Receives monthly enrichment from Home Assistant and stores it in firmware cache
- Optionally re-renders the calendar popup immediately if the current view matches the received month

Payload contract:
- annee, mois: target year and month
- codes: 62 hex characters (two per day, up to 31 days), each byte encodes bit flags
- heures: 31 pipe-separated fields "HH:MM-HH:MM" per day (empty if no work)
- details: optional 31 tilde-separated fields "type|text;..." per day (may be empty to signal presence)

Processing:
- Stores data via cal_store_month_data(), which records codes, heures, details, and timestamp
- If the calendar popup is open and showing the same month, triggers re-render via script execution

Event type bits:
- Work: bit 1
- Holiday: bit 2
- School vacation: bit 4
- Appointment: bit 8
- Birthday: bit 16

These bits are defined in firmware headers and consumed during rendering to color cells and show dots.

**Section sources**
- [tab5-api-logic.yaml:481-506](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L506)
- [tab5_custom.h:537-542](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L542)
- [tab5_custom.cpp:2664-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2677)

### Daily Detail Service: tab5_maj_calendrier_jour
Purpose:
- Renders the day detail sub-popup for a tapped day
- Ignores updates if the detail popup is closed or if the displayed date has changed

Payload contract:
- date: ISO date string for the selected day
- payload: up to six lines of "type|text", separated by semicolons

Types supported:
- travail (work)
- ferie (holiday)
- vacances (school vacation)
- rdv (appointment)
- anniv (birthday)
- fete (civil holiday)

Rendering:
- Validates visibility and date match
- Populates up to six detail lines with icons and text via cal_render_day_detail()

**Section sources**
- [tab5-api-logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [tab5_custom.h:582-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L582-L589)

### Home Assistant Scripts: tab5_calendrier_mois and tab5_calendrier_jour
Monthly script:
- Queries multiple calendar entities for the requested month window
- Computes per-day bit flags based on event overlap and titles
- Builds codes (hex bitmask), heures (work hours), and optionally details (embedded day lines)
- Pushes results via esphome.tab5_ha_hmi_tab5_maj_calendrier_mois

Daily script:
- Queries the same calendar entities for the specific day
- Builds up to six detail lines with sanitized text and ordered categories
- Pushes results via esphome.tab5_ha_hmi_tab5_maj_calendrier_jour

Data sources:
- Work calendar with events starting with “Travail”
- French holidays and other festivals calendar (filtered to known holidays)
- Family calendar for appointments
- Birthdays calendar for anniversaries

School vacations:
- Static table for Zone A (Bordeaux/Landes) with verified intervals
- Used to mark school vacation days in both monthly and daily flows

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

### Planning Band: tab5_maj_planning and Local Derivation
Legacy service:
- tab5_maj_planning accepts two lines and updates the planning band directly
- Kept for compatibility with older automations

Local derivation:
- After bulk forecast updates, the planning band is built locally from daily schedule data
- Function build_planning_lines_from_jours() scans upcoming days, filters past or rest days, and formats colored lines
- Early shifts (< 9h start) are highlighted distinctly

Behavior:
- If temporary planning overlay is not shown, the band is refreshed automatically after forecast bulk updates
- Ensures planning text stays consistent with the latest schedule data without relying on HA pushes

**Section sources**
- [tab5-api-logic.yaml:453-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L463)
- [tab5-custom.h:362-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L362-L364)
- [tab5_custom.cpp:1046-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1099)

### Payload Parsing and Encoding Details
Hex-encoded day codes:
- Two hex characters per day (up to 31 days)
- Each character represents a byte with bit flags for event types
- Bits: work=1, holiday=2, school vacation=4, appointment=8, birthday=16

Work hours field:
- Pipe-separated list of 31 entries
- Each entry is either empty or "HH:MM-HH:MM"
- Used to display work time inside calendar cells

Day detail lines:
- Tilde-separated list of up to 31 entries for the month
- Each entry is "type|text;..." for the corresponding day
- Text sanitization replaces reserved characters to ensure safe parsing and display

Parsing helpers:
- Field extraction by delimiter index supports empty fields
- Day detail retrieval checks month cache and availability of embedded details

**Section sources**
- [tab5_calendar.yaml:9-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L9-L14)
- [tab5_custom.h:537-542](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L542)
- [tab5_custom.cpp:2684-2700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2684-L2700)

### Caching Mechanism for Calendar Performance
Cache structure:
- Per-month map keyed by year*12 + (month-1)
- Stores codes, heures, details, flag indicating whether details were provided, and storage timestamp

Stale-while-revalidate:
- Immediate display of cached data even if older than TTL
- Silent background refresh recommended when data is stale
- TTL default is 10 minutes; callers can specify custom TTL

Eviction policy:
- Keeps only months within one step of the current view (M-1, M, M+1)
- Prevents unbounded growth and ensures fast access to relevant months

Usage:
- cal_month_needs_fetch() determines if a month must be fetched from HA
- cal_store_month_data() writes new data and timestamps
- cal_month_has_details() and cal_cached_day_detail() support instant detail rendering

**Section sources**
- [tab5_custom.h:557-565](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L565)
- [tab5_custom.cpp:2628-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2677)

### Calendar Popup UI Integration
- The monthly calendar popup defines a 7x6 grid with navigation controls and a legend
- Cells are templated and positioned for Monday-first alignment
- Day detail sub-popup shows up to six lines with typed icons and text
- Firmware renders the grid locally and overlays enrichment from cache when available

Interaction:
- Opening the calendar triggers month view logic
- Tapping a cell opens the day detail sub-popup
- Navigation buttons change the viewed month and trigger fetch/re-render as needed

**Section sources**
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

## Dependency Analysis
The calendar and planning features depend on several components:
- Home Assistant scripts rely on calendar entities to gather events
- ESPHome API services bridge HA scripts to firmware C++ functions
- Firmware functions manage cache state and UI updates
- UI components define the visual structure and interactions

```mermaid
graph LR
CalEntities["Calendar Entities<br/>(Work, Holidays, Family, Birthdays)"] --> ScriptMonth["script.tab5_calendrier_mois"]
CalEntities --> ScriptDay["script.tab5_calendrier_jour"]
ScriptMonth --> APIMonth["tab5_maj_calendrier_mois"]
ScriptDay --> APIDay["tab5_maj_calendrier_jour"]
APIMonth --> Cache["cal_store_month_data()"]
APIDay --> RenderDetail["cal_render_day_detail()"]
Cache --> RenderMonth["cal_render_month()"]
ForecastBulk["Forecast Bulk Update"] --> Planning["build_planning_lines_from_jours()"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2628-2700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2700)
- [tab5_custom.cpp:1046-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1099)

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.cpp:2628-2700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2628-L2700)
- [tab5_custom.cpp:1046-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1099)

## Performance Considerations
- Stale-while-revalidate caching avoids blocking the UI while fetching fresh data
- Evicting distant months reduces memory usage and keeps hot data accessible
- Embedded details in the monthly payload eliminate network round-trips for day details when available
- Local grid computation ensures the calendar remains usable even when Home Assistant is offline
- Planning band derivation runs locally after bulk updates, avoiding unnecessary HA calls

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing details field:
  - If the details field is absent or empty, the firmware falls back to requesting day details via script.tab5_calendrier_jour
  - Ensure Home Assistant sends the details field even if empty to signal capability
- Stale data:
  - If the calendar appears outdated, check TTL and consider triggering a silent refresh
  - Verify that cal_month_is_stale() indicates staleness and that a refresh is initiated
- Incorrect event classification:
  - Confirm that work events contain “Travail” in their summary
  - Validate holiday filtering against the known holidays list
  - Ensure family and birthdays calendars have correctly timed events
- Planning band not updating:
  - Verify that forecast bulk updates are processed and that build_planning_lines_from_jours() is called
  - Check that temporary planning overlay is not masking the band

**Section sources**
- [tab5_calendar.yaml:217-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L217-L221)
- [tab5_custom.cpp:2673-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2673-L2677)
- [tab5_custom.cpp:1046-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1099)

## Conclusion
The calendar and planning services provide a robust, performant system for displaying monthly and daily calendar information on the Tab5 device. Home Assistant scripts enrich calendar data with encoded payloads, while firmware efficiently caches and renders this data to minimize network overhead and maximize responsiveness. The planning band is derived locally from schedule data to keep the interface consistent and up-to-date. Together, these components deliver a seamless user experience for calendar and planning needs.

[No sources needed since this section summarizes without analyzing specific files]