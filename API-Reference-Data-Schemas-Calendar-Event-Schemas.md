# Calendar Event Schemas

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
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
10. [Appendices](#appendices)

## Introduction
This document specifies the calendar event schemas used by the Tab5 planning system. It covers:
- Monthly calendar payload structure, including date codes (two hex characters per day), time slot definitions (HH:MM-HH:MM), and event details with type classifications.
- Daily detail schema for appointment types (travail, ferie, vacances, rdv, anniv, fete) with text descriptions and icon mappings.
- Event priority rules, conflict detection behavior, and notification triggers.
- Examples of complete monthly payloads, daily event listings, and recurring event patterns.
- Timezone handling, daylight saving adjustments, and synchronization considerations between Home Assistant and the device.

## Project Structure
The calendar feature spans Home Assistant scripts that aggregate events from multiple calendars and push compact payloads to the device, and ESPHome UI components that render a monthly grid and a daily detail popup. The API layer bridges both sides.

```mermaid
graph TB
HA["Home Assistant<br/>scripts.tab5_calendrier_mois/jour"] --> API["ESPHome API<br/>tab5_maj_calendrier_mois/jour"]
API --> Store["Device State<br/>cal_store_month_data / globals"]
Store --> Render["LVGL Rendering<br/>cal_render_* functions"]
UI["Calendar UI<br/>calendar_popup + cal_day_cell"] --> Store
UI --> API
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api_logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)
- [tab5_custom.cpp:2664-2884](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2884)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api-logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

## Core Components
- Monthly payload producer: Home Assistant script aggregates events from four calendars and builds a compact month view payload.
- Daily detail producer: Home Assistant script builds a typed list of lines for a selected day.
- Device API handlers: ESPHome services receive payloads and update device state or render UI immediately if the relevant screen is active.
- UI components: A 7x6 monthly grid and a nested daily detail popup.

Key responsibilities:
- Encode each day as two hex digits representing a bitmask of categories.
- Encode work hours per day as HH:MM-HH:MM strings separated by pipe.
- Encode daily details as typed lines with sanitized text.

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api-logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

## Architecture Overview
The flow begins when the device opens the calendar popup or navigates months. It calls Home Assistant scripts to fetch events from multiple calendars, then receives compact payloads via ESPHome services. The device stores month data and renders the grid; tapping a cell requests the daily detail payload and renders up to six lines.

```mermaid
sequenceDiagram
participant Dev as "Tab5 Device"
participant HA as "Home Assistant Scripts"
participant Cal as "Calendars"
participant API as "ESPHome API"
participant LV as "LVGL UI"
Dev->>HA : "script.tab5_calendrier_mois(annee, mois)"
HA->>Cal : "calendar.get_events(start,end)"
Cal-->>HA : "events"
HA-->>Dev : "esphome.tab5_ha_hmi_tab5_maj_calendrier_mois(annee, mois, codes, heures, details)"
Dev->>API : "service tab5_maj_calendrier_mois"
API->>LV : "store month data + render if visible"
Dev->>HA : "script.tab5_calendrier_jour(date)"
HA->>Cal : "calendar.get_events(day)"
Cal-->>HA : "events"
HA-->>Dev : "esphome.tab5_ha_hmi_tab5_maj_calendrier_jour(date, payload)"
Dev->>API : "service tab5_maj_calendrier_jour"
API->>LV : "render daily detail popup"
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api-logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)

## Detailed Component Analysis

### Monthly Payload Schema
- Purpose: Provide a compact representation of the entire month for the grid view.
- Fields:
  - annee: Year string.
  - mois: Month number string.
  - codes: 62 hex characters (2 per day for days 1..31). Each byte is a bitmask:
    - Bit 1 (value 1): Travail (workday)
    - Bit 2 (value 2): Ferie (holiday)
    - Bit 4 (value 4): Vacances scolaires (school vacation)
    - Bit 8 (value 8): RDV (appointment)
    - Bit 16 (value 16): Anniversaire (birthday)
  - heures: 31 fields separated by pipe “|”. Each field is either empty or a time range in HH:MM-HH:MM format representing work hours for that day.
  - details: Optional embedded daily details for the whole month (31 fields separated by tilde “~”), each field being “type|texte;...” where semicolon separates lines within a day. If omitted or empty, tapping a day falls back to fetching the daily detail via the day script.

Notes:
- Only future-or-today dates are considered for non-static categories (work, holidays, appointments, birthdays); static school vacations apply regardless of past/future.
- Text sanitization replaces reserved separators: “|” becomes “/”, “;” becomes “,”, “~” becomes “-”.

**Section sources**
- [tab5_calendar.yaml:9-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L9-L14)
- [tab5_calendar.yaml:137-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L137-L221)
- [tab5_api-logic.yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)

### Daily Detail Schema
- Purpose: Show detailed lines for a single day in the daily popup.
- Payload: A string of up to six lines separated by semicolon “;”. Each line has the form “type|texte”.
- Types:
  - travail: Work shift with start/end times included when available.
  - ferie: Recognized holiday (from a whitelist).
  - vacances: School vacation period (Zone A).
  - rdv: Appointment (family or other calendar).
  - anniv: Birthday.
  - fete: Civil celebration not on the recognized holiday list.
- Text sanitization: Same as monthly details; reserved characters are replaced before transmission.

Rendering:
- Up to six lines are displayed with icons and text.
- If no lines exist, a status message indicates no plans.

**Section sources**
- [tab5_calendar.yaml:223-341](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L341)
- [tab5_api-logic.yaml:507-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L527)

### UI Mapping and Icons
- Legend shows visual cues for today’s outline, work hours, holidays, school vacations, appointments, and birthdays.
- Dots indicate presence of appointments and birthdays on a day cell.
- Work hours appear under the day number; early shifts (< 09:00) may be highlighted differently in related logic.

Icon mapping:
- Icons are rendered via LVGL font glyphs; specific glyph codes are defined in UI components and referenced during rendering.

**Section sources**
- [calendar_popup.yaml:157-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L157-L188)
- [cal_day_cell.yaml:27-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L27-L33)

### Event Priority and Conflict Handling
- Bitmask composition: Multiple flags can be set for a single day. For example, a day can simultaneously be a holiday and contain an appointment.
- Work hour extraction: When building monthly heures, only the first matching “Travail” event per day is used to avoid duplicates.
- Daily detail ordering: Holidays and vacations are listed first, followed by work shifts, then other appointments, birthdays, and civil celebrations.
- Deduplication: Work entries are deduplicated by exact start-end pair to prevent repeated lines.

Priority summary:
- Static categories (holidays, vacations) take precedence in listing order.
- Work shifts are prioritized for time ranges.
- Appointments and birthdays are appended after primary categories.

**Section sources**
- [tab5_calendar.yaml:143-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L143-L193)
- [tab5_calendar.yaml:265-341](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L265-L341)

### Notification Triggers and Alarm Integration
- Next-ring calculation uses calendar-derived work hours to compute wake-up times and enforce minimum rest after previous shifts.
- Upcoming appointments are pushed to the device and stored locally to ensure announcements even if Home Assistant disconnects momentarily.
- The alarm subsystem invalidates its schedule when calendar data changes to keep next ring accurate.

**Section sources**
- [alarm_clock.cpp:130-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L130-L153)
- [alarm_clock.cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)
- [tab5_api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)

### Timezone Handling and Daylight Saving
- Local date calculations use SNTP-synchronized time and normalize around noon to avoid DST edge effects near midnight.
- Calendar queries use Home Assistant’s timezone-aware datetimes; events are matched by date portion, ensuring correct coverage across multi-day events.
- The device relies on local time for rendering and alarms, while Home Assistant provides normalized payloads.

**Section sources**
- [tab5_custom.cpp:173-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L173-L187)
- [tab5_calendar.yaml:91-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L91-L119)

### Recurring Events
- Recurrence is handled by the underlying calendar providers (e.g., Google Calendar). The scripts match events by their effective start/end dates without interpreting recurrence rules directly.
- Multi-day events are covered by checking whether the target date falls within the event’s start-to-end range.

**Section sources**
- [tab5_calendar.yaml:153-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L153-L189)
- [tab5_calendar.yaml:265-341](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L265-L341)

## Dependency Analysis
```mermaid
graph LR
HA_Scripts["Home Assistant Scripts<br/>tab5_calendar.yaml"] --> API_Services["ESPHome Services<br/>tab5-api-logic.yaml"]
API_Services --> Device_State["Device State<br/>tab5_custom.cpp"]
Device_State --> UI_Rendering["UI Rendering<br/>calendar_popup.yaml, cal_day_cell.yaml"]
UI_Rendering --> User_Interaction["User Interaction<br/>calendar_popup.yaml"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api-logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)
- [tab5_custom.cpp:2664-2884](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2884)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api-logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)
- [tab5_custom.cpp:2664-2884](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2664-L2884)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [cal_day_cell.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L1-L45)

## Performance Considerations
- Monthly queries limit to current or future window to avoid unnecessary past events.
- Payloads are compact strings to minimize network overhead.
- Device-side caching avoids re-rendering unless the popup is open for the requested month.
- Deduplication prevents redundant lines in daily details.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty month grid: Ensure Home Assistant scripts return valid codes and heures; verify calendar entities are reachable and events exist.
- Stale month data: Reopen the calendar popup to trigger refresh; pre-fetching occurs at boot and reconnect.
- Missing daily details: If details are empty, tapping a day will call the day script; confirm the day script returns typed lines.
- Alarm mismatch after calendar updates: Calendar changes invalidate alarm schedules; wait for recalculation or trigger a refresh.

**Section sources**
- [tab5_calendar.yaml:120-131](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L131)
- [tab5_api-logic.yaml:497-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L497-L505)
- [tab5_api-logic.yaml:515-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L515-L527)
- [tab5_api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

## Conclusion
The Tab5 calendar system uses compact, typed payloads to efficiently synchronize monthly and daily views between Home Assistant and the device. Bitmask-based date codes encode multiple event categories per day, while daily details provide rich context with standardized types. Prioritization and deduplication ensure clear presentation, and integration with the alarm system leverages calendar data for smart notifications. Timezone-aware processing and DST-safe date math maintain correctness across regions and seasonal changes.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Monthly Payload Example
- An example monthly payload would include:
  - annee: e.g., “2026”
  - mois: e.g., “7”
  - codes: 62 hex characters, one pair per day, encoding bits for travail, ferie, vacances, rdv, anniv
  - heures: 31 pipe-separated fields, each either empty or “HH:MM-HH:MM”
  - details: optional tilde-separated fields for embedded daily details

[No sources needed since this section describes conceptual examples]

### Appendix B: Daily Listing Example
- A daily payload might look like:
  - Lines separated by semicolons
  - Each line “type|texte”
  - Types: travail, ferie, vacances, rdv, anniv, fete
  - Up to six lines

[No sources needed since this section describes conceptual examples]

### Appendix C: Recurring Patterns
- Recurring events are matched by effective dates; multi-day spans are detected by comparing the target date against start and end.
- No explicit recurrence rules are parsed in the scripts; rely on calendar provider expansion.

[No sources needed since this section describes conceptual behavior]