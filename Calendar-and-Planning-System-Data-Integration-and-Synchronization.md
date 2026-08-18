# Data Integration and Synchronization

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [0008-single-ha-instance.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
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
This document explains the calendar data integration between the Tab5 device and Home Assistant. It focuses on a push-based architecture where Home Assistant computes calendar information and pushes it to the device via ESPHome API services. The system combines work days, public holidays, school vacation periods, appointments, and birthdays into compact payloads using a bitmask encoding. On the Home Assistant side, template scripts compute these payloads from multiple calendar sources and send them to the device. On the device side, ESPHome services store and render the data with an efficient caching strategy and pre-fetch mechanism for fast navigation and resilience during boot or reconnection scenarios. Timezone handling, locale-specific holiday detection, and visual mapping of calendar entity types are also covered.

## Project Structure
The calendar integration spans two sides:
- Home Assistant configuration defines scripts that query calendars, compute day codes and details, and call ESPHome services to push updates.
- Tab5 firmware exposes ESPHome API services that receive payloads, cache month data, and update the UI. A popup UI renders the calendar grid and day detail sub-popup.

```mermaid
graph TB
HA["Home Assistant<br/>scripts.tab5_calendrier_mois / script.tab5_calendrier_jour"] --> |ESPHome service calls| ESP["ESPHome API<br/>tab5_maj_calendrier_mois / tab5_maj_calendrier_jour"]
ESP --> |Store + Render| FW["Firmware Cache & UI<br/>cal_store_month_data / cal_render_*"]
FW --> |LVGL widgets| UI["Calendar Popup UI<br/>calendar_popup.yaml"]
FW --> |SNTP time| TZ["Local date/time<br/>timezone-safe"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_scripts.yaml:657-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L786)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)

**Section sources**
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)

## Core Components
- Home Assistant scripts:
  - script.tab5_calendrier_mois: Computes per-day bitmask (work, holiday, school vacation, appointment, birthday), work hours, and optional day details; pushes via ESPHome service.
  - script.tab5_calendrier_jour: Builds detailed lines for a selected day and pushes via ESPHome service.
- ESPHome API services:
  - esphome.tab5_ha_hmi_tab5_maj_calendrier_mois: Stores month payload in cache and triggers rendering if the current month is visible.
  - esphome.tab5_ha_hmi_tab5_maj_calendrier_jour: Renders day detail lines into the sub-popup.
- Firmware cache and rendering:
  - Month cache with TTL and eviction policy (max 3 months around view).
  - Local rendering of calendar grid using SNTP-derived local dates.
  - Day detail rendering from embedded details or fallback to day script response.

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_scripts.yaml:657-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L786)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)
- [tab5_custom.cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)

## Architecture Overview
The system uses a push-only model:
- When the calendar popup opens or navigates, the device requests month data from Home Assistant.
- Home Assistant queries multiple calendar entities, merges events, applies timezone-aware logic, and builds compact payloads.
- The device stores payloads in a small cache and renders immediately; stale data is refreshed silently after a TTL threshold.
- Pre-fetching adjacent months improves navigation responsiveness.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Calendar Popup UI"
participant FW as "Firmware Scripts"
participant ESP as "ESPHome API Services"
participant HA as "Home Assistant Scripts"
participant Cal as "Calendar Entities"
User->>UI : Open calendar
UI->>FW : tab5_calendar_open()
FW->>FW : cal_cache_evict_distant(view_year, view_month)
FW->>FW : cal_render_month(...)
alt Month missing or stale
FW->>HA : script.tab5_calendrier_mois(year, month)
HA->>Cal : get_events(start,end)
Cal-->>HA : events
HA->>HA : build bitmask + heures + details
HA->>ESP : tab5_maj_calendrier_mois(codes,heures,details)
ESP->>FW : cal_store_month_data(...)
FW->>FW : cal_render_month(...)
end
FW->>FW : Pre-fetch M-1 and M+1 if absent
```

**Diagram sources**
- [tab5_scripts.yaml:657-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L786)
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_api_logic.yaml:481-506](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L506)
- [tab5_custom.cpp:2639-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2677)

## Detailed Component Analysis

### Bitmask Encoding System
Each day’s status is encoded into a two-character hex value representing a 5-bit mask:
- Bit 1: Work day
- Bit 2: Public holiday
- Bit 4: School vacation period (Zone A)
- Bit 8: Appointment
- Bit 16: Birthday

These bits are computed per day by scanning events from multiple calendar sources and applying filters such as “future-or-today” and title matching for work events. The resulting string is 62 hex characters (two per day up to 31 days).

```mermaid
flowchart TD
Start(["Per-day loop"]) --> CheckVac["Check school vacation intervals"]
CheckVac --> FutureOrToday{"Future or today?"}
FutureOrToday --> |No| SetBits["Set bits based on matches"]
FutureOrToday --> |Yes| ScanWork["Scan work events"]
ScanWork --> MarkWork{"'Travail' in summary?"}
MarkWork --> |Yes| SetWork["Set work bit"]
MarkWork --> |No| MarkRDV["Set appointment bit"]
ScanWork --> ScanHolidays["Scan holiday events"]
ScanHolidays --> MatchHoliday{"Title in known holidays?"}
MatchHoliday --> |Yes| SetHoliday["Set holiday bit"]
ScanHolidays --> ScanFamily["Scan family events"]
ScanFamily --> MarkFamilyRDV["Set appointment bit"]
ScanFamily --> ScanBirthdays["Scan birthday events"]
ScanBirthdays --> MarkBirthday["Set birthday bit"]
SetWork --> SetBits
MarkRDV --> SetBits
SetHoliday --> SetBits
MarkFamilyRDV --> SetBits
MarkBirthday --> SetBits
SetBits --> Encode["Encode bits to hex pair"]
Encode --> NextDay["Next day"]
NextDay --> End(["Month codes string"])
```

**Diagram sources**
- [tab5_calendar.yaml:142-195](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L142-L195)
- [tab5_custom.h:537-542](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L542)

**Section sources**
- [tab5_calendar.yaml:142-195](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L142-L195)
- [tab5_custom.h:537-542](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L542)

### Home Assistant Calendar Processing
- Data sources:
  - Work calendar with events labeled “Travail*” and timestamped entries.
  - French holidays calendar containing both official holidays and civil celebrations; only whitelisted titles are treated as holidays.
  - Family and birthday calendars for appointments and birthdays.
- Query window:
  - For month requests, events are fetched from the first of the month to the first of the next month. If the current month is already past, the start is clamped to today to avoid empty windows and unnecessary processing.
- Output:
  - codes: bitmask string for each day.
  - heures: work hours per day in “HH:MM-HH:MM” format separated by pipes.
  - details: optional per-day detail lines embedded in the month payload to avoid round-trips when tapping a day.

**Section sources**
- [tab5_calendar.yaml:55-131](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L55-L131)
- [tab5_calendar.yaml:132-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L132-L221)

### ESPHome Service Handlers
- tab5_maj_calendrier_mois:
  - Receives year, month, codes, heures, and details.
  - Stores month data in the firmware cache and triggers rendering only if the calendar popup is currently showing the same month.
- tab5_maj_calendrier_jour:
  - Receives date and payload lines.
  - Renders up to six detail lines into the day sub-popup, ignoring responses if the displayed date has changed due to rapid navigation.

```mermaid
sequenceDiagram
participant FW as "Firmware"
participant ESP as "ESPHome API"
participant UI as "Calendar UI"
FW->>ESP : tab5_maj_calendrier_mois(year,month,codes,heures,details)
ESP->>FW : cal_store_month_data(...)
alt Visible month matches
ESP->>FW : script.execute tab5_cal_render
FW->>UI : Update grid and dots/colors
else Not visible
ESP-->>FW : No-op render
end
FW->>ESP : tab5_maj_calendrier_jour(date,payload)
ESP->>FW : cal_render_day_detail(payload,...)
FW->>UI : Populate detail lines
```

**Diagram sources**
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_scripts.yaml:657-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L786)

**Section sources**
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)

### Caching Strategy and Eviction Policies
- Cache structure:
  - In-memory map keyed by year-month combination.
  - Each entry stores codes, heures, details, a flag indicating whether details were provided, and a timestamp of storage.
- TTL and staleness:
  - A month is considered stale if stored more than a configurable TTL ago (default 10 minutes). Stale data can still be displayed while a silent refresh is triggered.
- Eviction:
  - Only keep months within one month of the current view (M-1, M, M+1). This limits memory usage and ensures recent data remains available.
- Accessors:
  - Functions to check if a month needs fetching, if it is stale, and to retrieve embedded day details for quick taps.

```mermaid
classDiagram
class CalMonthData {
+string codes
+string heures
+string details
+bool has_details
+uint32_t stored_at
}
class CalendarCache {
+map<int, CalMonthData> s_cal_month_cache
+cal_cache_clear()
+cal_month_needs_fetch(year, month) bool
+cal_month_is_stale(year, month, ttl_ms) bool
+cal_cache_evict_distant(year, month)
+cal_store_month_data(annee, mois, codes, heures, details)
+cal_cached_day_detail(year, month, day) string
}
CalendarCache --> CalMonthData : "stores"
```

**Diagram sources**
- [tab5_custom.cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)
- [tab5_custom.h:557-580](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L580)

**Section sources**
- [tab5_custom.cpp:2639-2703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2703)
- [tab5_custom.h:557-580](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L580)

### Pre-Fetch Mechanism for Boot and Reconnection
- On opening the calendar popup:
  - Clear distant cached months to free space.
  - Render the current month immediately from cache if available.
  - If missing or stale, request month data from Home Assistant.
  - Silently pre-fetch adjacent months (previous and next) if not present in cache.
- Benefits:
  - Instant display even if data is slightly outdated.
  - Smooth navigation without waiting for network responses.
  - Resilience during boot or reconnection by warming the cache proactively.

**Section sources**
- [tab5_scripts.yaml:657-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L786)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)

### Error Handling for Network Failures and Data Inconsistencies
- Network failures:
  - ESPHome API services use continue_on_error patterns in Home Assistant scripts to prevent automation halts when calendar queries fail.
  - Device-side services guard against null UI pointers and ignore out-of-date day detail responses during rapid navigation.
- Data inconsistencies:
  - Payloads are validated (e.g., length checks for bulk payloads) to avoid memory issues.
  - Fallback behavior: if embedded details are absent or outdated, tapping a day falls back to requesting day details via the day script.
- Reboot protection:
  - A reboot timeout prevents zombie states where the device remains online but unresponsive due to lost API connections.

**Section sources**
- [tab5_calendar.yaml:120-131](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L131)
- [tab5_api_logic.yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)
- [tab5_custom.cpp:291-340](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L340)
- [troubleshooting.md:83-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L145)

### Timezone Handling and Locale-Specific Holiday Detection
- Timezone safety:
  - Local dates are derived from SNTP time and normalized to avoid DST edge cases near midnight. This ensures consistent day boundaries across systems.
- Locale-specific holidays:
  - Holidays are filtered by a whitelist of known French holiday titles to avoid misclassifying non-holiday celebrations.
  - School vacation periods are defined statically for Zone A (Bordeaux/Landes) and checked against local dates.

**Section sources**
- [tab5_custom.h:40-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L40-L48)
- [tab5_calendar.yaml:58-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L58-L90)

### Relationship Between Calendar Entity Types and Visual Representations
- Work days:
  - Highlighted background and work hours shown under the day number.
- Public holidays:
  - Distinct color applied to the day cell.
- School vacations:
  - Background tint indicates vacation periods.
- Appointments:
  - Gold dot indicator appears on cells with appointments.
- Birthdays:
  - Pink dot indicator appears on cells with birthdays.
- Day detail sub-popup:
  - Up to six lines with typed icons and sanitized text describe holidays, vacations, work hours, appointments, birthdays, and civil celebrations.

**Section sources**
- [calendar_popup.yaml:157-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L157-L188)
- [tab5_calendar.yaml:259-341](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L259-L341)

## Dependency Analysis
- Home Assistant scripts depend on calendar entities and produce payloads consumed by ESPHome services.
- ESPHome services depend on firmware functions to store and render data.
- UI components depend on firmware rendering functions to update LVGL widgets.
- Time synchronization depends on SNTP to ensure correct local dates.

```mermaid
graph LR
CalEnt["Calendar Entities"] --> HAScripts["Home Assistant Scripts"]
HAScripts --> ESPServices["ESPHome API Services"]
ESPServices --> FWFuncs["Firmware Functions"]
FWFuncs --> LVGL["LVGL Widgets"]
SNTP["SNTP Time"] --> FWFuncs
```

**Diagram sources**
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)

**Section sources**
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_api_logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)

## Performance Considerations
- Compact payloads:
  - Bitmask encoding reduces bandwidth and simplifies parsing on the device.
- Efficient caching:
  - Small cache size (max three months) minimizes memory usage while keeping frequently accessed data ready.
- Stale-while-revalidate:
  - Immediate display of cached data improves perceived performance; background refresh keeps data fresh.
- Pre-fetching:
  - Proactive loading of adjacent months reduces latency during navigation.
- Safe date arithmetic:
  - Normalized local dates avoid off-by-one errors around DST transitions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Device reboots while Home Assistant is unreachable:
  - Caused by ESPHome API reboot timeout; adjust or monitor the setting to avoid frequent cycles during HA startup delays.
- Missing weather/planning/climate updates:
  - Ensure push automations are enabled and not blocked by shared flags; verify the guard automation runs at HA boot.
- Calendar popup shows stale data:
  - Check TTL thresholds and network connectivity; confirm pre-fetch triggers and cache eviction behavior.
- Day detail not updating:
  - Verify embedded details presence and fallback to day script; ensure the displayed date matches the received payload date.

**Section sources**
- [troubleshooting.md:83-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L145)
- [tab5_api_logic.yaml:13-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L13-L37)

## Conclusion
The Tab5–Home Assistant calendar integration leverages a push-based architecture with compact bitmask payloads, robust caching, and proactive pre-fetching to deliver responsive and reliable calendar visualization. Home Assistant handles complex event merging and locale-specific logic, while the device focuses on efficient storage and rendering. Timezone safety and careful error handling ensure stability across network conditions and system changes. This design balances performance, maintainability, and user experience for real-time calendar updates on the Tab5 device.

[No sources needed since this section summarizes without analyzing specific files]