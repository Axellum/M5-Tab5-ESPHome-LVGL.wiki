# Utility Entities

<cite>
**Referenced Files in This Document**
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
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
This document explains the utility entities that provide maintenance and administrative functions for the Tab5 calendar subsystem, with a focus on the calendar reload button (tab5_reload_calendar). It covers:
- Purpose: refresh calendar data when events do not appear immediately after creation or modification in Home Assistant.
- Use cases: newly added meetings, calendar sync delays, stale cache, or missing day details.
- Relationship to boot-time prefetch: how the reload button reuses the same background preloading mechanism used at device boot and HA reconnection.
- Integration points: ESPHome services, Home Assistant scripts, and calendar integrations.
- Performance impact and appropriate usage patterns.
- Automation triggers based on calendar sync status and troubleshooting steps for calendar display issues.

## Project Structure
The calendar reload functionality spans firmware and Home Assistant configuration layers:
- Firmware exposes a template button entity that triggers a script to preload current and next month calendar data.
- The script calls a Home Assistant service which queries multiple calendars and pushes enriched data back to the device.
- The UI layer renders the calendar grid and day detail popups, using cached data and refreshing as needed.

```mermaid
graph TB
A["User presses 'Recharger le calendrier'"] --> B["ESPHome button: tab5_reload_calendar"]
B --> C["Script: tab5_cal_prefetch_boot"]
C --> D["Home Assistant service: script.tab5_calendrier_mois<br/>Current month + Next month"]
D --> E["Home Assistant: calendar.get_events<br/>Multiple calendar sources"]
E --> F["Push via esphome.* services<br/>to device UI"]
F --> G["LVGL calendar popup renders<br/>with enriched metadata"]
```

**Diagram sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L17)

**Section sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L17)

## Core Components
- Calendar reload button (tab5_reload_calendar): A template button exposed by ESPHome that executes the same background preloading logic used at boot and HA reconnection. It is intended for manual refresh when calendar changes are not yet visible.
- Boot-time prefetch (tab5_cal_prefetch_boot): Loads current and next month calendar data into the device cache without opening the calendar popup. It runs on boot and on HA connection recovery to minimize perceived latency.
- Calendar scripts (tab5_calendrier_mois, tab5_calendrier_jour): Home Assistant scripts that query multiple calendar sources, compute per-day codes (workdays, holidays, school vacations, appointments, birthdays), and push results to the device. They also build detailed day lines for the day-detail popup.
- Calendar UI components: LVGL-based calendar popup and day-detail popup that render local grid layout immediately and enrich with Home Assistant data from cache or on-demand requests.

**Section sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [calendar_popup.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L17)

## Architecture Overview
The calendar system uses a push-only model from Home Assistant to the device. The reload button triggers the same background prefetch used at boot, ensuring consistency between manual refresh and automatic preloading.

```mermaid
sequenceDiagram
participant User as "User"
participant Button as "ESPHome Button : tab5_reload_calendar"
participant Script as "Firmware Script : tab5_cal_prefetch_boot"
participant HA as "Home Assistant Scripts"
participant Cal as "Calendar Integrations"
participant Device as "Device UI (LVGL)"
User->>Button : Press "Recharger le calendrier"
Button->>Script : Execute tab5_cal_prefetch_boot
Script->>HA : Call script.tab5_calendrier_mois (current month)
Script->>HA : Call script.tab5_calendrier_mois (next month)
HA->>Cal : calendar.get_events (multiple calendars)
Cal-->>HA : Events (work, holidays, vacations, appointments, birthdays)
HA-->>Device : Push enriched month/day data via esphome services
Device->>Device : Render calendar grid and enrich cells
Note over Device : Cache updated; day taps can show details instantly if available
```

**Diagram sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

## Detailed Component Analysis

### Calendar Reload Button (tab5_reload_calendar)
- Purpose: Manually refresh the current and next month calendar data when events added or modified in Home Assistant do not appear immediately on the device.
- Behavior: Executes the same background prefetch script used at boot and HA reconnection, avoiding UI disruption while updating the cache.
- When to use:
  - After adding or editing an appointment in Home Assistant calendars.
  - If the calendar popup shows stale data or missing day details.
  - When calendar sync delays cause events to be absent until the next scheduled refresh cycle.

```mermaid
flowchart TD
Start(["Press 'Recharger le calendrier'"]) --> Exec["Execute tab5_cal_prefetch_boot"]
Exec --> CurrentMonth["Request current month via script.tab5_calendrier_mois"]
Exec --> NextMonth["Request next month via script.tab5_calendrier_mois"]
CurrentMonth --> Push["Push enriched data to device"]
NextMonth --> Push
Push --> UpdateCache["Update device calendar cache"]
UpdateCache --> End(["Calendar refreshed"])
```

**Diagram sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

**Section sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

### Boot-Time Prefetch Mechanism (tab5_cal_prefetch_boot)
- Purpose: Preload current and next month calendar data in the background to reduce perceived latency when the user opens the calendar popup.
- Trigger points:
  - On device boot (when SNTP time is valid and HA is connected).
  - On HA connection recovery (status_ha rising edge).
- Behavior:
  - Calls script.tab5_calendrier_mois for current month and next month with a short delay between requests to avoid saturating the device’s TCP socket.
  - Updates the device cache so that subsequent navigation or day taps can render quickly.

```mermaid
sequenceDiagram
participant Boot as "Boot / HA Reconnect"
participant FW as "Firmware : tab5_cal_prefetch_boot"
participant HA as "Home Assistant : script.tab5_calendrier_mois"
participant Cal as "Calendar Sources"
participant Dev as "Device Cache"
Boot->>FW : Trigger prefetch
FW->>HA : Request current month
HA->>Cal : calendar.get_events (bounded window)
Cal-->>HA : Events
HA-->>Dev : Push month payload (codes, hours, details)
FW->>HA : Request next month (delayed)
HA->>Cal : calendar.get_events
Cal-->>HA : Events
HA-->>Dev : Push next month payload
```

**Diagram sources**
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

**Section sources**
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

### Calendar Scripts and Data Enrichment
- Month script (tab5_calendrier_mois):
  - Queries multiple calendar sources (work calendar, French holidays, family calendar, birthdays).
  - Computes per-day bitmask codes indicating workdays, holidays, school vacations, appointments, and birthdays.
  - Builds work hours strings for each day and pushes them to the device.
  - Uses bounded date windows to avoid unnecessary past events and ensures correct behavior even for fully past months.
- Day script (tab5_calendrier_jour):
  - Builds detailed lines for the selected day (holidays named, school vacations, work hours, appointments, birthdays, civil holidays).
  - Pushes up to six lines to the day-detail popup.

```mermaid
flowchart TD
Input["script.tab5_calendrier_mois(date range)"] --> Query["calendar.get_events (multiple calendars)"]
Query --> Compute["Compute per-day codes and work hours"]
Compute --> PushMonth["Push month payload to device"]
InputDay["script.tab5_calendrier_jour(date)"] --> QueryDay["calendar.get_events (single day)"]
QueryDay --> BuildLines["Build detail lines (max 6)"]
BuildLines --> PushDay["Push day payload to device"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

**Section sources**
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

### UI Rendering and Cache Behavior
- Calendar popup:
  - Renders local grid immediately (numbers, alignment, weekends, “today”).
  - Enriches cells with Home Assistant data from cache; if absent or stale (>10 minutes), triggers a silent refresh.
  - Day taps open a detail popup; if embedded details exist in cache, rendering is instant; otherwise, it requests day details from Home Assistant.
- Cache eviction:
  - Keeps only nearby months (previous, current, next) to balance memory and responsiveness.

```mermaid
classDiagram
class CalendarPopup {
+render_month()
+open_day_detail(date)
+use_cache_or_refresh()
}
class Cache {
+get_month(year, month)
+set_month(year, month, payload)
+evict_distant(year, month)
}
class Scripts {
+tab5_calendrier_mois(year, month)
+tab5_calendrier_jour(date)
}
CalendarPopup --> Cache : "reads/writes"
CalendarPopup --> Scripts : "requests enrichment"
```

**Diagram sources**
- [calendar_popup.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L17)
- [tab5_scripts.yaml:660-680](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L680)
- [tab5_scripts.yaml:854-899](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L899)

**Section sources**
- [calendar_popup.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L17)
- [tab5_scripts.yaml:660-680](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L680)
- [tab5_scripts.yaml:854-899](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L854-L899)

## Dependency Analysis
- Firmware dependencies:
  - ESPHome button triggers a script that calls Home Assistant services.
  - Script depends on SNTP time validity and HA connectivity before prefetching.
- Home Assistant dependencies:
  - Scripts depend on multiple calendar integrations and robust error handling (continue_on_error, guards).
  - Push automations coordinate updates across weather, climate, and calendar data.
- UI dependencies:
  - LVGL components rely on pushed payloads to render enriched calendar data.

```mermaid
graph LR
Button["tab5_reload_calendar"] --> Script["tab5_cal_prefetch_boot"]
Script --> HAService["script.tab5_calendrier_mois"]
HAService --> CalIntegrations["calendar.get_events"]
HAService --> Push["esphome.* services"]
Push --> LVGL["LVGL calendar UI"]
```

**Diagram sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

**Section sources**
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [tab5-scripts.yaml:822-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L822-L850)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)

## Performance Considerations
- Background prefetch minimizes perceived latency by loading current and next month data ahead of user interaction.
- Short delays between requests prevent saturating the device’s TCP socket during push operations.
- Stale-while-revalidate caching allows immediate rendering with background refresh when data is older than a threshold.
- Using the reload button manually should be reserved for cases where automatic mechanisms have not yet propagated changes (e.g., newly created events or sync delays).

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common symptoms and resolutions related to calendar display issues:
- Events not appearing immediately:
  - Cause: Calendar sync delays or stale cache.
  - Resolution: Press the “Recharger le calendrier” button to trigger background prefetch and update the device cache.
- Weather/planning/climate data missing despite online status:
  - Cause: Push automations gated behind a shared helper flag that may be off.
  - Resolution: Ensure the helper flag is on and the guard automation is enabled; manually trigger the push once.
- Calendar push breaking rest of automation:
  - Cause: Passing raw datetime objects to calendar.get_events causes validation failures.
  - Resolution: Format datetimes explicitly and add continue_on_error guards to individual actions.
- Touch not working but touchscreen detects presses:
  - Cause: Home Assistant rejecting service calls due to integration options.
  - Resolution: Enable “Allow service calls” in the ESPHome integration options for the device.

**Section sources**
- [troubleshooting.md:23-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L29)
- [troubleshooting.md:53-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L53-L59)
- [troubleshooting.md:43-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L49)

## Conclusion
The calendar reload button (tab5_reload_calendar) provides a reliable maintenance tool for refreshing calendar data when automatic mechanisms have not yet propagated changes. It leverages the same background prefetch used at boot and HA reconnection, ensuring consistent behavior and minimal performance impact. Proper usage involves triggering the reload after creating or modifying events, monitoring calendar sync status through automations, and following troubleshooting steps when display issues arise.

[No sources needed since this section summarizes without analyzing specific files]