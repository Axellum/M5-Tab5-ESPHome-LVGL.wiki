# Daily Forecast Service

<cite>
**Referenced Files in This Document**
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [scenarios.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py)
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
This document describes the tab5_maj_previsions_jours_bulk weather service used by the Tab5 device to display a 15-day daily forecast. It explains the payload format, how Home Assistant pushes data via ESPHome services, how the C++ layer parses and renders the forecast into a swipeable 5-window interface (3 days per window), and how errors and missing data are handled.

## Project Structure
The daily forecast UI is composed of LVGL components that render five cards per page, with three pages for 15 days total. The service handler updates internal arrays and refreshes the UI.

```mermaid
graph TB
HA["Home Assistant"] --> |service call| ESP["ESPHome Core"]
ESP --> |payload string| API["tab5_maj_previsions_jours_bulk handler"]
API --> Parse["C++ parse_and_update_jours_bulk()"]
Parse --> Data["cal_jours_data[15]"]
Data --> Render["refresh_daily_forecast()"]
Render --> LVGL["LVGL widgets<br/>forecast_daily.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

## Core Components
- Service handler: tab5_maj_previsions_jours_bulk receives a single string payload and updates the day forecast arrays, then refreshes the UI.
- Data model: DayForecastData holds per-day fields including name, condition, min/max temperatures, flags (rest day, Sunday, past), and opening hours.
- Parsing: In-place tokenization using strtok_r avoids heap fragmentation; each record contains nine pipe-delimited fields.
- Rendering: refresh_daily_forecast maps parsed data to LVGL slots, colors temperatures, sets icons, and hides/shows action buttons based on the current page.

Key responsibilities:
- Payload validation and sanitization occur before parsing (length check, safe copy).
- UI rendering uses cached icon states to avoid unnecessary redraws.
- Page index determines which 5-day window is visible (0–2 for daily pages).

**Section sources**
- [tab5_api_logic_yaml_handler:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom_h_structures:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom_cpp_parsing:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom_cpp_rendering:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

## Architecture Overview
End-to-end flow from Home Assistant to LVGL:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESPhome as "ESPHome Core"
participant Handler as "tab5_maj_previsions_jours_bulk"
participant Parser as "parse_and_update_jours_bulk()"
participant Model as "cal_jours_data[15]"
participant Renderer as "refresh_daily_forecast()"
participant LVGL as "LVGL Widgets"
HA->>ESPhome : Call service with payload string
ESPhome->>Handler : Invoke lambda with payload
Handler->>Parser : parse_and_update_jours_bulk(payload)
Parser->>Model : Update fields per day (0..14)
Handler->>Renderer : refresh_daily_forecast(g_day_slots, page_index)
Renderer->>LVGL : Set labels, colors, icons, visibility
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

## Detailed Component Analysis

### Payload Format (Daily Forecast)
- Transport: Single UTF-8 string passed as the payload parameter to the service.
- Record separator: Semicolon “;” between records; trailing semicolon allowed.
- Field separator: Pipe “|” within each record.
- Fields per record (nine):
  - Index: integer 0–14
  - Day label: string (e.g., “Auj 15”, “Mer 16”)
  - Condition: string mapped to weather icons
  - Min temperature: float
  - Max temperature: float
  - Rest day flag: “1” or “0”
  - Sunday flag: “1” or “0”
  - Past day flag: “1” or “0”
  - Opening hours: string (e.g., “09h00 - 17h30”)
- Size limit: Firmware rejects payloads longer than 2048 bytes to prevent out-of-memory conditions.

Example construction (conceptual):
- Build an array of 15 records with the above fields.
- Join records with “;”.
- Ensure total byte length ≤ 2048.

Validation and sanitization:
- Empty payload is ignored.
- Length guard prevents oversized payloads.
- Safe stack buffer copy ensures null termination.
- Each record must have at least nine fields; otherwise it is skipped.

**Section sources**
- [tab5_custom_cpp_parsing_length_check:384-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L399)
- [tab5_custom_cpp_parsing_fields:400-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L400-L436)
- [scenarios_payload_builders:139-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L139-L152)

### C++ Parsing Logic
- Uses strtok_r to split records by “;” and fields by “|” in place.
- Converts numeric fields with atoi/atof.
- Maps boolean flags by checking first character (“1” vs others).
- Stores results into cal_jours_data[jour] for jour in 0..14.

Complexity:
- Time: O(N) where N is number of characters in payload.
- Space: O(1) extra beyond the fixed-size stack buffer.

Edge cases:
- Missing or malformed fields cause the record to be skipped.
- Out-of-range indices are ignored.

**Section sources**
- [tab5_custom_cpp_parsing:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)

### UI Rendering and Swipeable Interface
- Five cards per page, three pages for 15 days.
- Page index mapping:
  - Daily pages start at index 2; page 2 shows days 0–4, page 3 shows 5–9, page 4 shows 10–14.
- For each card:
  - Title label set to either HA-provided day name or computed short date.
  - Temperature labels colored by value; hidden if past day.
  - Weather icons updated only when condition changes; animated roll-in effect applied.
  - Action buttons shown only on the first daily page (page 2).

Swipe navigation:
- Gesture handling supports left/right swipes across forecast pages.
- Returns automatically to main forecast page after inactivity.

**Section sources**
- [tab5_custom_cpp_refresh_daily:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily_yaml_cards:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_day_title_tab_yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-15)
- [forecast_day_temp_tab_yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)

### Home Assistant Integration Examples
Service call pattern:
- Invoke service tab5_maj_previsions_jours_bulk with variable payload of type string.
- Inside the ESPHome lambda:
  - Call parse_and_update_jours_bulk(payload).
  - Compute daily page index from forecast_page_index.
  - Call refresh_daily_forecast with global slot arrays and fonts.
  - Refresh central page title to reflect current range.
  - Invalidate alarm planning and update derived planning banner.

Concrete example (conceptual steps):
- Prepare a payload string containing 15 daily records.
- Call the service with payload set to that string.
- On success, the UI updates immediately without additional pushes.

**Section sources**
- [tab5-api-logic_yaml_service:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

### Data Models
- DayForecastData fields:
  - nom_jour: string
  - condition: string
  - tmin: float
  - tmax: float
  - est_repos: bool
  - est_dimanche: bool
  - est_passe: bool
  - heures_ouverture: string
- HourForecastData fields (used for hourly view but relevant for context):
  - heure_texte: string
  - condition: string
  - temp: float
  - pluvio: float

These structures are populated by the parser and consumed by the renderer.

**Section sources**
- [tab5_custom_h_structures:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)

### Error Handling and Fallback Behavior
- Oversized payload: Rejected early with logging; no state change.
- Malformed records: Skipped silently; existing values remain unchanged.
- Missing data:
  - If SNTP not synchronized, long date labels fall back to short names pushed by HA.
  - Past days hide temperature ranges and reduce opacity.
  - Icons do not animate on first boot fill to avoid unnecessary repaints.

**Section sources**
- [tab5_custom_cpp_parsing_length_check:384-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L399)
- [tab5_custom_cpp_icon_cache:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom_cpp_title_fallback:624-648](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L624-L648)

## Dependency Analysis
High-level dependencies among components:

```mermaid
graph LR
YAML_API["tab5-api-logic.yaml"] --> CPP_PARSE["tab5_custom.cpp parse_and_update_jours_bulk"]
YAML_API --> CPP_RENDER["tab5_custom.cpp refresh_daily_forecast"]
CPP_PARSE --> DATA_MODEL["tab5_custom.h DayForecastData"]
CPP_RENDER --> LVGL_UI["forecast_daily.yaml + tabs"]
SCENARIOS["tools/demo/scenarios.py"] --> PAYLOAD["Payload builder functions"]
PAYLOAD --> YAML_API
```

**Diagram sources**
- [tab5-api-logic_yaml_service:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom_cpp_parsing:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom_cpp_rendering:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [tab5_custom_h_structures:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [forecast_daily_yaml_cards:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [scenarios_payload_builders:139-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L139-L152)

**Section sources**
- [tab5-api-logic_yaml_service:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom_cpp_parsing:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom_cpp_rendering:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily_yaml_cards:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [scenarios_payload_builders:139-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L139-L152)

## Performance Considerations
- In-place parsing with strtok_r minimizes heap usage and avoids memory fragmentation on constrained devices.
- Stack-based buffer copy ensures safe handling of up to 2048 bytes.
- Icon change caching prevents redundant LVGL invalidations when conditions do not change.
- Staggered icon animations create a wave effect while limiting repaint cost.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No UI update after service call:
  - Verify payload length ≤ 2048 bytes; oversized payloads are rejected.
  - Confirm payload has exactly nine fields per record and indices 0–14.
- Partial updates:
  - Check logs for “Payload jours trop long” messages indicating rejection.
  - Validate field order and types; non-numeric temps will parse to zero.
- Incorrect dates on later pages:
  - Ensure SNTP synchronization; otherwise titles fall back to HA-pushed short names.
- Excessive icon flicker:
  - Confirm condition strings are stable; repeated identical conditions should not trigger animations.

**Section sources**
- [tab5_custom_cpp_parsing_length_check:384-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L399)
- [tab5_custom_cpp_icon_cache:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom_cpp_title_fallback:624-648](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L624-L648)

## Conclusion
The tab5_maj_previsions_jours_bulk service delivers a compact, efficient 15-day forecast payload to the Tab5 device. The C++ layer parses the string safely and updates LVGL widgets to show a swipeable 5-window interface with three days per window. Robust error handling and fallbacks ensure reliable operation even with incomplete or delayed data. Integrators should construct payloads according to the documented format and keep them within size limits for optimal performance.