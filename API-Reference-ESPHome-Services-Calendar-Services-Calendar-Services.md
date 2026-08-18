# Calendar Services

<cite>
**Referenced Files in This Document**
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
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
This document provides comprehensive API documentation for calendar-related ESPHome services that power the Tab5 device’s calendar UI, daily detail view, upcoming appointment announcements, and planning banner updates. It covers:
- Monthly calendar view updates via a service that pushes day codes, work hours, and optional embedded details.
- Daily detail view updates with structured event lines.
- Upcoming appointments with epoch-based scheduling and automatic announcement triggering on the device.
- Planning banner updates with two-line text display.
It also explains payload construction from Home Assistant scripts, caching mechanisms for calendar data, and integration with the alarm clock functionality for work schedule awareness.

## Project Structure
The calendar system spans Home Assistant scripts and ESPHome services:
- Home Assistant scripts build payloads from multiple calendars and push them to ESPHome services.
- ESPHome services parse payloads and update LVGL UI components through C++ helpers.
- The alarm clock uses cached work schedules to compute ring times and supports appointment announcements.

```mermaid
graph TB
HA["Home Assistant Scripts"] --> SVC1["ESPHome Service<br/>tab5_maj_calendrier_mois"]
HA --> SVC2["ESPHome Service<br/>tab5_maj_calendrier_jour"]
HA --> SVC3["ESPHome Service<br/>tab5_maj_rdv_prochains"]
HA --> SVC4["ESPHome Service<br/>tab5_maj_planning"]
SVC1 --> CAL_CACHE["Calendar Month Cache"]
SVC2 --> DAY_DETAIL["Day Detail Renderer"]
SVC3 --> RDV_STORE["Upcoming Appointments Store"]
SVC4 --> PLANNING_UI["Planning Banner UI"]
CAL_CACHE --> MONTH_RENDER["Month Grid Render"]
DAY_DETAIL --> POPUP_DAY["Day Popup"]
RDV_STORE --> ALARM_ENGINE["Alarm Engine"]
ALARM_ENGINE --> ANNOUNCEMENT["Announcement Trigger"]
```

**Diagram sources**
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_calendar.yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)

**Section sources**
- [tab5_api_logic_yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_reveil_yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)

## Core Components
- Monthly calendar service: receives year, month, day codes (62 hex characters), work hours (31 fields), and optional details (31 fields).
- Daily detail service: receives date and payload with up to 6 lines of events.
- Upcoming appointments service: receives epoch-based list of appointments with titles.
- Planning banner service: receives two lines of text for display.

These services are defined in ESPHome and implemented in C++ to update LVGL widgets safely.

**Section sources**
- [tab5_api_logic_yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_api_logic_yaml:455-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L455-L463)
- [tab5_api_logic_yaml:473-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L473-L479)

## Architecture Overview
The calendar architecture separates data preparation in Home Assistant from rendering in ESPHome:
- Home Assistant scripts query multiple calendars and construct compact payloads.
- ESPHome services validate and store data, then trigger UI updates.
- The alarm engine integrates with calendar data to compute ring times and announce appointments.

```mermaid
sequenceDiagram
participant User as "User"
participant HA as "Home Assistant Script"
participant ESP as "ESPHome Service"
participant Cpp as "C++ Logic"
participant UI as "LVGL UI"
User->>HA : Open calendar popup
HA->>HA : Build codes/heures/details
HA->>ESP : tab5_maj_calendrier_mois(year, month, codes, heures, details)
ESP->>Cpp : cal_store_month_data()
Cpp->>UI : cal_render_month() if visible
Note over HA,UI : Cached month avoids re-fetch on navigation
User->>HA : Tap day cell
HA->>HA : Build day payload
HA->>ESP : tab5_maj_calendrier_jour(date, payload)
ESP->>Cpp : cal_render_day_detail()
Cpp->>UI : Update day popup lines
```

**Diagram sources**
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api_logic_yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom_h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)

## Detailed Component Analysis

### Monthly Calendar View Updates
Service: `tab5_maj_calendrier_mois`
- Parameters:
  - `annee`: Year string
  - `mois`: Month string (1-12)
  - `codes`: 62 hex characters representing day properties (2 per day, 31 days max)
    - Bitmask: 1 = work day, 2 = holiday, 4 = school vacation, 8 = appointment, 16 = birthday
  - `heures`: 31 fields of work hours in HH:MM-HH:MM format separated by |
  - `details`: Optional 31 fields of day-specific information separated by ~
- Behavior:
  - Stores month data in cache
  - Re-renders month grid only if popup is currently viewing that month/year
  - Supports embedded details for instant day detail without round-trip

Payload construction in Home Assistant:
- Queries multiple calendars for work events, holidays, family events, birthdays
- Computes bitmask per day based on event types
- Extracts work hours for future days only
- Sanitizes text by replacing separators

```mermaid
flowchart TD
Start(["Script tab5_calendrier_mois"]) --> Query["Query calendars<br/>work/holidays/family/birthdays"]
Query --> ComputeCodes["Compute bitmask per day<br/>work=1, holiday=2, vacation=4,<br/>appointment=8, birthday=16"]
ComputeCodes --> ExtractHours["Extract work hours<br/>HH:MM-HH:MM for future days"]
ExtractHours --> BuildDetails["Build optional details<br/>type|text;... per day"]
BuildDetails --> PushService["Call ESPHome service<br/>tab5_maj_calendrier_mois"]
PushService --> CacheStore["Store in calendar cache"]
CacheStore --> RenderCheck{"Popup showing this month?"}
RenderCheck --> |Yes| RenderMonth["Render month grid"]
RenderCheck --> |No| End(["Done"])
```

**Diagram sources**
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)

**Section sources**
- [tab5_calendar_yaml:34-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L221)
- [tab5_api_logic_yaml:481-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L505)
- [tab5_custom_h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)

### Daily Detail View Updates
Service: `tab5_maj_calendrier_jour`
- Parameters:
  - `date`: Date string in YYYY-MM-DD format
  - `payload`: Up to 6 lines of day events in format "type|text;..."
    - Types: travail, ferie, vacances, rdv, anniv, fete
    - Text sanitization: replaces | with /, ; with ,
- Behavior:
  - Only updates if day popup is visible and matches current date
  - Renders structured lines with icons and formatted text
  - Falls back to script call if embedded details not available

Payload construction:
- Queries same calendars as monthly view
- Prioritizes holidays and vacations first
- Adds work hours and appointments with time formatting
- Limits to 6 lines maximum

```mermaid
sequenceDiagram
participant User as "User"
participant HA as "Home Assistant"
participant ESP as "ESPHome"
participant Cpp as "C++ Logic"
participant UI as "Day Popup"
User->>UI : Tap day cell
UI->>HA : Request day details
HA->>HA : Build payload with event lines
HA->>ESP : tab5_maj_calendrier_jour(date, payload)
ESP->>CPP : Validate date match
CPP->>UI : Render 6 lines with icons
Note over UI : Shows loading state during fetch
```

**Diagram sources**
- [tab5_calendar_yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5_api_logic_yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)

**Section sources**
- [tab5_calendar_yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)
- [tab5_api_logic_yaml:507-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L507-L528)

### Upcoming Appointments with Epoch Scheduling
Service: `tab5_maj_rdv_prochains`
- Parameter:
  - `payload`: String containing "epoch|title~epoch|title~..." (max 8 entries)
  - Epoch values are UTC timestamps of appointment start times
- Behavior:
  - Stores appointments locally on device
  - Triggers announcements automatically at precise times
  - Prevents duplicate announcements by tracking announced epochs
  - Works independently of Home Assistant connectivity

Implementation details:
- Parses payload into structured appointment records
- Maintains announcement status per epoch
- Calculates lead time notifications (configurable minutes before)
- Generates both screen text and speech output

```mermaid
stateDiagram-v2
[*] --> Stored : "Receive payload"
Stored --> Announced : "Epoch reached + lead time"
Announced --> Stored : "New payload arrives"
Stored --> Ignored : "Already announced same epoch"
Ignored --> Stored : "Next check"
```

**Diagram sources**
- [tab5_reveil_yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)

**Section sources**
- [tab5_reveil_yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)
- [alarm_clock_h:167-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L167-L189)

### Planning Banner Updates
Service: `tab5_maj_planning`
- Parameters:
  - `ligne1`: First line of planning text
  - `ligne2`: Second line of planning text
- Behavior:
  - Updates two-line planning banner display
  - Used for quick planning updates from Home Assistant
  - Now largely replaced by local computation from calendar data

Current usage:
- Primarily maintained for backward compatibility
- Main planning now computed from work schedule data
- Temporary planning displays show day-specific work hours

```mermaid
flowchart TD
Input["Receive ligne1, ligne2"] --> Validate{"UI elements exist?"}
Validate --> |No| Exit["Exit without update"]
Validate --> |Yes| Update["Update planning labels"]
Update --> Display["Display two-line text"]
Display --> Done["Complete"]
```

**Diagram sources**
- [tab5_api_logic_yaml:455-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L455-L463)

**Section sources**
- [tab5_api_logic_yaml:455-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L455-L463)

## Dependency Analysis
The calendar system has clear dependency relationships:

```mermaid
graph LR
HA_Scripts["Home Assistant Scripts"] --> ESP_Services["ESPHome Services"]
ESP_Services --> Cpp_Lib["C++ Library Functions"]
Cpp_Lib --> LVGL_UI["LVGL UI Components"]
Cal_Data["Calendar Data"] --> Month_Service["Monthly Service"]
Cal_Data --> Day_Service["Daily Service"]
Cal_Data --> Alarm_Engine["Alarm Engine"]
Alarm_Engine --> Announcement["Announcements"]
Month_Service --> Cache["Month Cache"]
Day_Service --> Popup["Day Popup"]
```

**Diagram sources**
- [tab5_api_logic_yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom_h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)
- [alarm_clock_h:167-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L167-L189)

**Section sources**
- [tab5_api_logic_yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom_h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)

## Performance Considerations
- **Caching**: Month data is cached to avoid repeated network calls during navigation
- **Payload Optimization**: Compact binary-like formats (hex codes, delimited strings) minimize bandwidth
- **Conditional Rendering**: UI updates only occur when relevant screens are visible
- **Background Processing**: Calendar prefetching happens in background without blocking UI
- **Memory Management**: Efficient parsing using char buffers instead of string allocations

Key performance features:
- Month cache with TTL and eviction policies
- Stale-while-revalidate pattern for calendar data
- Local computation of dates to avoid timezone issues
- Minimal payload sizes through bitmasks and compression

## Troubleshooting Guide
Common issues and solutions:

**Calendar Not Updating:**
- Check Home Assistant connectivity
- Verify calendar entities are accessible
- Ensure scripts have proper permissions

**Day Details Not Loading:**
- Confirm embedded details are available in monthly payload
- Check if day popup is still visible when response arrives
- Verify date matching between request and response

**Appointment Announcements Missing:**
- Validate epoch timestamps are correct
- Check lead time configuration
- Ensure device has valid time synchronization

**Planning Banner Issues:**
- Verify UI element pointers are initialized
- Check payload format matches expected structure
- Confirm service is being called with correct parameters

**Section sources**
- [tab5_calendar_yaml:24-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L24-L31)
- [alarm_clock_cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)

## Conclusion
The calendar services provide a robust, efficient system for displaying and managing calendar information on the Tab5 device. The separation between Home Assistant data processing and ESPHome rendering ensures reliability and performance. Key strengths include:

- **Resilient Design**: Works independently of Home Assistant for core functions
- **Efficient Caching**: Minimizes network calls while maintaining fresh data
- **Flexible Payloads**: Support for various calendar data formats
- **Integrated Features**: Seamless integration with alarm clock and announcements
- **User Experience**: Instant feedback with embedded details and smooth navigation

The system successfully balances real-time responsiveness with resource efficiency, making it suitable for embedded devices with limited capabilities.

## Appendices

### Payload Format Reference

**Monthly Calendar Codes:**
- Format: 62 hex characters (2 per day, 31 days)
- Bitmask values: 1=work, 2=holiday, 4=vacation, 8=appointment, 16=birthday
- Example: "01" = work day, "0F" = all flags set

**Work Hours Format:**
- Format: HH:MM-HH:MM separated by |
- Empty field means no work scheduled
- Example: "09:00-17:00||10:00-15:00|"

**Day Details Format:**
- Format: type|text;... separated by ~
- Types: travail, ferie, vacances, rdv, anniv, fete
- Text sanitization: | → /, ; → ,

**Upcoming Appointments Format:**
- Format: epoch|title~epoch|title~...
- Epoch: UTC timestamp (integer)
- Maximum 8 entries
- Titles sanitized of protocol separators

**Section sources**
- [tab5_calendar_yaml:9-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L9-L14)
- [tab5_reveil_yaml:19-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L19-L22)