# Calendar and Planning Integration

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains how the device integrates calendar and planning features: work schedules, appointments, holidays, school vacations, birthdays, and alarm functionality with morning briefings. It covers how Google Calendar events are fetched, filtered, and rendered on the device UI; how monthly views show work days, holidays, and appointment highlights; and how the alarm system uses schedule awareness to ring before work or at fixed times, including snooze, rest-day behavior, and appointment reminders. It also documents time zone handling, recurring event processing, and troubleshooting synchronization, parsing, and notification issues.

## Project Structure
The integration spans Home Assistant scripts for data aggregation and ESPHome firmware for rendering and scheduling:
- Home Assistant packages define scripts that query calendars, compute day codes, build daily details, and push compact payloads to the device.
- The device UI defines a monthly calendar popup and day detail sub-popup.
- The alarm engine runs locally, using cached schedule data and SNTP time to decide when to ring, and optionally announces upcoming appointments and a morning briefing via Home Assistant.

```mermaid
graph TB
HA["Home Assistant Scripts"] --> |Pushes payload| FW["ESPHome Firmware"]
FW --> |LVGL UI| UI["Calendar Popup + Day Detail"]
FW --> |Alarm Engine| ALM["Alarm Clock Logic"]
ALM --> |Optional TTS| HA
FW --> |SNTP Time| ALM
FW --> |Cached Schedule| ALM
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)
- [calendar_popup.yaml:23-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L229)
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [alarm_clock.h:38-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L38-L73)

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup.yaml:23-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L229)
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [alarm_clock.h:38-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L38-L73)
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)

## Core Components
- Calendar month/day scripts: fetch events from multiple calendars, filter by date ranges, compute per-day bitmasks (work, holiday, school vacation, appointment, birthday), and send hours-of-work strings to the device.
- Device calendar UI: renders a 7x6 grid with day numbers, work hours, weekend dimming, “today” highlight, and dots for appointments/birthdays; opens a day detail sub-popup.
- Alarm engine: computes next ring time based on mode (fixed, workdays-only, or before opening), enforces earliest/latest bounds, minimum rest after previous closing, and supports snooze and dismissal.
- Appointment reminders: firmware stores upcoming appointments pushed by Home Assistant and announces them on-screen and optionally via speech.
- Morning briefing: Home Assistant script reads today’s work and first appointment to generate a spoken summary.

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup.yaml:23-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L229)
- [alarm_clock.cpp:108-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L230)
- [alarm_clock.h:38-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L38-L73)
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)

## Architecture Overview
The system separates concerns cleanly:
- Data preparation happens in Home Assistant, which queries multiple calendars and returns compact payloads to the device.
- The device renders UI and drives the alarm engine using local time (SNTP) and cached schedule data.
- Optional enhancements (speech announcements, custom media) rely on Home Assistant but do not block core alarm functionality.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Calendar Popup"
participant HA as "HA Scripts"
participant FW as "Firmware"
participant Cal as "Calendars"
User->>UI : Open monthly view
UI->>FW : Request month data
FW->>HA : Call tab5_calendrier_mois(annee, mois)
HA->>Cal : calendar.get_events(start,end)
Cal-->>HA : Events
HA-->>FW : Payload (codes, heures, details)
FW->>UI : Update cells, legend, hours
User->>UI : Tap cell
UI->>FW : Request day detail
FW->>HA : Call tab5_calendrier_jour(date)
HA->>Cal : calendar.get_events(day range)
Cal-->>HA : Events
HA-->>FW : Day lines (holiday, vacation, work, rdv, anniv)
FW->>UI : Show day detail sub-popup
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup.yaml:23-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L229)

## Detailed Component Analysis

### Calendar Month View and Filtering Rules
- Event sources:
  - Work calendar (“Planing boulo”) for work blocks.
  - Holidays calendar for French public holidays.
  - Family calendar for appointments.
  - Birthdays calendar for birthdays.
- Date windowing:
  - For the current month, start is clamped to today to avoid fetching past events.
  - If the entire requested month is in the past, the script still queries the full civil month to avoid an invalid empty window error; results are ignored for past days.
- Per-day bitmask:
  - Bit 1: work day
  - Bit 2: holiday
  - Bit 4: school vacation (Zone A)
  - Bit 8: appointment
  - Bit 16: birthday
- Hours string:
  - For each future day, if a work event exists with a timestamped start/end, the HH:MM-HH:MM range is included; otherwise empty.
- Holiday filtering:
  - Only known holidays from a whitelist are treated as holidays; other “fêtes” are shown separately in day detail.
- School vacations:
  - Static table for Zone A (Bordeaux/Landes) with intervals [start, end).
- Recurring events:
  - Handled by calendar.get_events over the queried window; no special logic needed in scripts.

```mermaid
flowchart TD
Start(["Open month"]) --> BuildWindow["Build start/end<br/>clamp to today if current month"]
BuildWindow --> Query["Query calendars for events"]
Query --> LoopDays{"For each day"}
LoopDays --> CheckFuture{"Future or today?"}
CheckFuture --> |No| SetPast["Set bits from static vacations only"]
CheckFuture --> |Yes| MatchEvents["Match events by date coverage"]
MatchEvents --> MarkWork{"Contains 'Travail'?"}
MarkWork --> |Yes| SetWork["Set work bit"]
MarkWork --> |No| SetAppt["Set appointment bit"]
MatchEvents --> HolidayCheck{"Holiday in whitelist?"}
HolidayCheck --> |Yes| SetHoliday["Set holiday bit"]
MatchEvents --> VacCheck{"In vacation interval?"}
VacCheck --> |Yes| SetVac["Set vacation bit"]
MatchEvents --> AnnivCheck{"Birthday event?"}
AnnivCheck --> |Yes| SetAnniv["Set birthday bit"]
SetWork --> NextDay["Next day"]
SetAppt --> NextDay
SetHoliday --> NextDay
SetVac --> NextDay
SetAnniv --> NextDay
SetPast --> NextDay
NextDay --> End(["Send payload to device"])
```

**Diagram sources**
- [tab5_calendar.yaml:90-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L221)

**Section sources**
- [tab5_calendar.yaml:90-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L221)

### Monthly View Rendering and Legend
- Grid layout: 7 columns (Monday-first), 6 rows, 42 cells.
- Cell content:
  - Day number colored by context (white/weekend/holiday/past).
  - Work hours label if present.
  - Dots for appointments (gold) and birthdays (pink).
  - “Today” highlight and border styling.
- Navigation:
  - Previous/next month buttons and “Today” button.
- Legend:
  - Explains today marker, work hours, holiday, school vacation, appointment, and birthday indicators.

**Section sources**
- [calendar_popup.yaml:43-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L43-L189)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)

### Day Detail Sub-popup
- Triggered by tapping a cell.
- Shows up to six lines: named holiday, school vacation, work hours, appointments (with time if available), birthdays, and non-holiday “fêtes”.
- Text sanitization replaces protocol separators to avoid breaking the payload contract.

**Section sources**
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)

### Alarm Engine and Work Schedule Awareness
- Modes:
  - Fixed time on selected weekdays.
  - Fixed time only on workdays detected by the calendar.
  - Before opening: derived from work start minus lead minutes, bounded by earliest/latest, and respecting minimum rest after previous day’s closing.
- Rest-day behavior:
  - Silence or fixed-time ringing depending on configuration.
- Snooze and dismissal:
  - Snooze sets a future repeat time; dismissal advances the skip floor so the same day does not ring again.
- Grace period:
  - After boot or OTA, a small grace window avoids missing a near-future alarm while preventing immediate re-ring due to stale settings.
- Labels and status:
  - Provides human-readable next alarm labels and details, including work hours if known.

```mermaid
flowchart TD
Tick(["Every second"]) --> CheckEnabled{"Alarm enabled?"}
CheckEnabled --> |No| WaitTick["Wait next tick"]
CheckEnabled --> |Yes| ComputeNext["Compute next ring time"]
ComputeNext --> Due{"Now >= next?"}
Due --> |No| WaitTick
Due --> |Yes| Ring["Start ring sequence"]
Ring --> Snooze{"Snooze?"}
Snooze --> |Yes| SetSnooze["Set snooze until"]
Snooze --> |No| Dismiss{"Dismiss?"}
Dismiss --> |Yes| AdvanceFloor["Advance skip floor"]
Dismiss --> |No| ContinueRing["Continue ring loop"]
SetSnooze --> WaitTick
AdvanceFloor --> WaitTick
ContinueRing --> WaitTick
```

**Diagram sources**
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [alarm_clock.h:75-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L75-L119)

**Section sources**
- [alarm_clock.cpp:108-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L230)
- [alarm_clock.h:38-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L38-L73)
- [tab5-alarm.yaml:425-476](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L476)

### Appointment Reminders and Morning Briefing
- Upcoming appointments:
  - Home Assistant pushes a list of the next 24 hours’ appointments (excluding work events) every 5 minutes and on connection.
  - Firmware stores entries and checks for due reminders based on configured lead time, showing on-screen text and optionally speaking a reminder.
- Morning briefing:
  - Triggered by firmware after alarm starts; Home Assistant builds a message including today’s work hours and the first appointment, plus weather if available.

```mermaid
sequenceDiagram
participant FW as "Firmware"
participant HA as "Home Assistant"
participant Cal as "Calendars"
FW->>HA : Push request for next appointments
HA->>Cal : Get events (next 24h)
Cal-->>HA : Events
HA-->>FW : Payload (epoch|title~...)
FW->>FW : Store and check due
FW->>HA : Optional TTS announcement
FW->>HA : Trigger morning briefing after alarm
HA->>Cal : Get today's events
Cal-->>HA : Events
HA-->>FW : Spoken briefing
```

**Diagram sources**
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)
- [alarm_clock.cpp:420-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L420-L532)

**Section sources**
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)
- [alarm_clock.cpp:420-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L420-L532)

### Time Zone Handling and Recurring Events
- Time zones:
  - Device time comes from SNTP; all calculations use local time functions to correctly handle DST transitions.
  - Home Assistant scripts format dates explicitly to avoid microsecond precision issues and ensure correct boundaries.
- Recurring events:
  - Handled by calendar.get_events over the specified windows; no special logic required in scripts.

**Section sources**
- [alarm_clock.cpp:46-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L46-L59)
- [tab5_calendar.yaml:90-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L120)
- [tab5_reveil.yaml:28-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L28-L31)

## Dependency Analysis
- Home Assistant scripts depend on multiple calendar entities and push payloads via ESPHome services.
- Firmware depends on:
  - SNTP time source.
  - Cached schedule data (work hours and rest days).
  - LVGL UI components for rendering.
  - Optional Home Assistant services for TTS and media.

```mermaid
graph LR
Calendars["Calendars"] --> HAScripts["HA Scripts"]
HAScripts --> FWService["ESPHome Services"]
FWService --> FWCore["Firmware Core"]
FWCore --> LVGL["LVGL UI"]
FWCore --> Alarm["Alarm Engine"]
Alarm --> OptionalTTS["Optional TTS/Media"]
```

**Diagram sources**
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_reveil.yaml:45-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L45-L99)
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)

**Section sources**
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_reveil.yaml:45-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L45-L99)
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)

## Performance Considerations
- Calendar queries are bounded to relevant windows:
  - Current month clamped to today to avoid unnecessary past events.
  - Past months fully queried only to avoid API errors; results are ignored for past days.
- Payloads are compact:
  - 31-byte bitmask per month plus per-day hours strings.
  - Day detail limited to six lines.
- Alarm engine caches next ring time and recalculates infrequently:
  - On setting changes, calendar updates, or snooze/dismissal.
  - At most once per minute as a safety net for DST or SNTP resync.
- I2S bus considerations:
  - Speaker and microphone share a bus; alarm sequences manage wake word and speaker state to avoid conflicts.

**Section sources**
- [tab5_calendar.yaml:90-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L120)
- [alarm_clock.h:17-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L17-L25)
- [tab5-alarm.yaml:35-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L35-L46)

## Troubleshooting Guide
- Calendar synchronization issues:
  - Ensure Home Assistant has access to all required calendar entities and they are online.
  - Verify scripts run without errors; continue_on_error is used but template rendering failures can still break flows.
  - Confirm date windows are valid (end > start); the script handles edge cases for past months.
- Event parsing errors:
  - Titles are sanitized to avoid breaking the payload contract; if titles contain reserved characters, they will be replaced.
  - Ensure events have proper start/end times; all-day events are excluded from appointment reminders.
- Notification delivery problems:
  - Appointment reminders rely on periodic pushes; verify the automation triggers every 5 minutes and on device connection.
  - If Home Assistant is down, reminders and briefings are delayed until connectivity resumes; alarms still ring using local logic.
- Alarm not ringing:
  - Check that SNTP time is synchronized.
  - Validate alarm mode and bounds (earliest/latest, rest hours).
  - Confirm schedule data is loaded; without it, modes fall back to fixed time to avoid missing work.
  - Review snooze and dismissal states; dismiss advances the skip floor to prevent immediate re-ring.

**Section sources**
- [tab5_calendar.yaml:90-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L90-L120)
- [tab5_reveil.yaml:28-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L28-L31)
- [tab5_reveil.yaml:161-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L161-L199)
- [alarm_clock.cpp:108-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L230)
- [alarm_clock.h:116-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L116-L119)

## Conclusion
The calendar and planning integration provides a robust, offline-capable alarm system enhanced by Home Assistant-driven calendar data and optional speech features. The design ensures reliable scheduling through careful date windowing, compact payloads, and local time handling. The monthly calendar view clearly communicates work days, holidays, vacations, and appointments, while the alarm engine respects work schedules, rest periods, and user preferences. With clear separation between data preparation and device logic, the system remains resilient to network interruptions and easy to maintain.