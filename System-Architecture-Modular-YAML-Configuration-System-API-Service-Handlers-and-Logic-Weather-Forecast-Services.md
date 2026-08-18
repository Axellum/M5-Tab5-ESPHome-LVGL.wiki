# Weather Forecast Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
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
This document explains the weather forecast API services that power the Tab5 device’s weather UI:
- tab5_maj_previsions_heures_bulk: pushes 5 hourly forecast cards at a time
- tab5_maj_previsions_jours_bulk: pushes 5 daily forecast cards at a time
- tab5_maj_alerte_meteo_france: pushes Meteo-France vigilance alerts and recolors the date
- tab5_maj_probabilites: updates probability indicators for UV, frost, and snow
- tab5_meteo_actuelle (service name used by integrations): updates current condition, temperature, humidity, and predictive rain icon color

These services receive compact, delimited payload strings from Home Assistant automations, parse them efficiently on-device, update internal data structures, and refresh LVGL widgets to show hourly/daily forecasts, alerts, and probabilities. The central card display integrates with these services to reflect active panels such as rain, alerts, and info banners.

## Project Structure
The weather system spans three layers:
- API contract layer (ESPHome services) in YAML
- Parsing and rendering logic in C++
- UI components (LVGL templates) for hourly and daily forecast cards

```mermaid
graph TB
HA["Home Assistant"] --> SVC["ESPHome Services<br/>tab5-api-logic.yaml"]
SVC --> PARSER["C++ Parser & Updaters<br/>tab5_custom.cpp"]
PARSER --> DATA["In-memory Data<br/>cal_heures_data[], cal_jours_data[]"]
PARSER --> UIH["Hourly Cards<br/>forecast_hourly.yaml"]
PARSER --> UID["Daily Cards<br/>forecast_daily.yaml"]
PARSER --> CENTRAL["Central Card Panels<br/>g_central_ctx"]
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)

## Core Components
- Service handlers in tab5-api-logic.yaml define the contract and call C++ functions to process payloads and refresh UI.
- C++ parsing functions read bulk payloads into global arrays and trigger targeted UI refreshes.
- UI components define the layout and IDs for forecast cards and central panels.
- Globals track state like current page index, alert flags, and humidity/temperature values used for color coding.

Key responsibilities:
- Bulk parsing: split records by semicolon, fields by pipe, and store into fixed-size buffers to avoid heap fragmentation.
- UI refresh: compute colors, set labels/icons, animate icons when conditions change, and update central panel visibility.
- Alert handling: parse 11-field Meteo-France payload, filter non-green levels, and render up to 4 alert slots with severity-based colors.
- Probability indicators: switch between raindrop and snowflake based on snow probability threshold; derive humidity-based color otherwise.

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-api-logic.yaml:200-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L319)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5-globals.yaml:63-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L123)

## Architecture Overview
The flow from Home Assistant to the device UI is designed for low memory usage and fast updates:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant SVC as "ESPHome Service<br/>tab5-api-logic.yaml"
participant CPP as "C++ Logic<br/>tab5_custom.cpp"
participant UI as "LVGL Widgets"
HA->>SVC : Call service with payload
SVC->>CPP : parse_and_update_* (bulk or single)
CPP->>CPP : Split payload (records; fields|)
CPP->>UI : Update labels, icons, colors
CPP-->>SVC : Done
SVC-->>HA : Return
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)

## Detailed Component Analysis

### tab5_maj_previsions_heures_bulk
Purpose: Push up to 5 hourly forecast cards per call. Payload format:
- Records separated by semicolon (;)
- Fields within each record separated by pipe (|)
- Expected fields: index, hour text, condition, temperature, precipitation amount

Processing:
- Validates payload length (rejects >2048 bytes to prevent OOM)
- Parses in-place using strtok_r to avoid heap allocations
- Stores parsed data into cal_heures_data[15]
- Triggers refresh_hourly_forecast() which:
  - Maps page_index to visible slots
  - Computes temperature color via get_temperature_color()
  - Sets precipitation label or dash if zero
  - Updates weather icons and animates roll-in only when condition changes

UI integration:
- forecast_hourly.yaml defines 5 cards with reversed visual order (leftmost card shows latest hour)
- Central title updates to show time range boundaries

```mermaid
flowchart TD
Start(["Receive heures bulk payload"]) --> CheckLen{"Length <= 2048?"}
CheckLen --> |No| Drop["Drop payload (OOM protection)"]
CheckLen --> |Yes| Parse["Split by ';' then '|'"]
Parse --> Store["Store into cal_heures_data[idx]"]
Store --> Refresh["refresh_hourly_forecast()"]
Refresh --> Colors["Compute temp color<br/>Set precip label"]
Colors --> Icons["Update icons<br/>Animate if changed"]
Icons --> Title["Update central title bounds"]
Title --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

### tab5_maj_previsions_jours_bulk
Purpose: Push up to 5 daily forecast cards per call. Payload format:
- Records separated by semicolon (;)
- Fields within each record separated by pipe (|)
- Expected fields: day index, day name, condition, min temp, max temp, rest flag, Sunday flag, past flag, opening hours

Processing:
- Validates payload length (rejects >2048 bytes)
- Parses in-place and stores into cal_jours_data[15]
- Triggers refresh_daily_forecast() which:
  - Shows short date labels on pages 2–4, or HA-provided names on page 0
  - Computes min/max temperatures with color-coded labels
  - Updates weather icons and applies staggered roll-in animation when conditions change
  - Colors day names based on context (today, weekend, rest, early shift, past)
  - Hides/shows action buttons depending on page index

Additional effects:
- Invalidates alarm planning since work hours may have changed
- Derives local planning lines from updated days if not showing temporary planning

```mermaid
flowchart TD
Start(["Receive jours bulk payload"]) --> CheckLen{"Length <= 2048?"}
CheckLen --> |No| Drop["Drop payload (OOM protection)"]
CheckLen --> |Yes| Parse["Split by ';' then '|'"]
Parse --> Store["Store into cal_jours_data[idx]"]
Store --> Refresh["refresh_daily_forecast()"]
Refresh --> Labels["Set day labels<br/>Tmin/Tmax with colors"]
Labels --> Icons["Update icons<br/>Animate if changed"]
Icons --> DayColor["Color day names<br/>(today/weekend/rest/early/past)"]
DayColor --> Actions["Show/hide actions by page"]
Actions --> Planning["Invalidate alarm & build planning lines"]
Planning --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)

### tab5_maj_alerte_meteo_france
Purpose: Push Meteo-France vigilance alerts and recolor the date based on global alert level. Payload format:
- 11 pipe-delimited fields: phrase_pluie, globale, vent, inondation, orages, pluie_inondation, neige_verglas, grand_froid, vagues_submersion, canicule, avalanches
- Default value “Vert” for all except phrase_pluie (empty string default)

Processing:
- Copies payload into a 1024-byte buffer and splits by pipe
- Updates rain phrase UI and hides numeric rain units
- Recolors date label based on globale level: Yellow, Orange, Red
- Filters active alerts (non-empty, non-“Vert”, non-“unknown”) and maps to icons
- Renders up to 4 alert slots with severity-based colors:
  - Yellow → ALERT_YELLOW
  - Orange → WARNING
  - Red → ALERT_RED
- Sets has_alerts flag for central panel rotator

```mermaid
flowchart TD
Start(["Receive alert payload"]) --> Copy["Copy to 1024-byte buffer"]
Copy --> Split["Split by '|' into 11 fields"]
Split --> Phrase["Update rain phrase UI"]
Phrase --> DateCol["Recolor date by globale level"]
DateCol --> Filter["Filter active alerts (skip Vert/empty/unknown)"]
Filter --> MapIcons["Map to MDI icons"]
MapIcons --> Render["Render up to 4 slots with severity colors"]
Render --> Flag["Set has_alerts flag"]
Flag --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

**Section sources**
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### tab5_maj_probabilites
Purpose: Update probability indicators for UV, frost, and snow. Inputs:
- uv, gel, neige (strings representing integer percentages)

Processing:
- Converts inputs to integers and stores snow probability in global_neige
- If snow probability >= 5:
  - Switches predictive icon to snowflake
  - Applies WARNING color
- Else:
  - Uses raindrop icon
  - Derives color from humidity via get_humidity_color(global_humidite)

Integration:
- Works with tab5_meteo_actuelle to ensure humidity-driven color is applied when snow is not dominant

```mermaid
flowchart TD
Start(["Receive uv, gel, neige"]) --> Convert["Convert to integers"]
Convert --> SnowCheck{"neige >= 5?"}
SnowCheck --> |Yes| SnowIcon["Set snowflake icon<br/>Apply WARNING color"]
SnowCheck --> |No| RainIcon["Set raindrop icon<br/>Apply humidity color"]
RainIcon --> End(["Done"])
SnowIcon --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:281-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L303)

**Section sources**
- [tab5-api-logic.yaml:281-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L303)

### tab5_meteo_actuelle
Purpose: Update current weather condition, temperature, and humidity, and adjust the predictive rain icon color. Inputs:
- condition, temperature, humidite (strings)

Processing:
- Stores humidity in global_humidite
- If snow probability < 5:
  - Recomputes humidity-based color and applies it to the predictive rain icon
- Otherwise, keeps snowflake icon and WARNING color set by probabilities service

Note:
- The large central weather icon was removed from the UI; this service primarily affects the predictive icon and humidity display

**Section sources**
- [tab5-api-logic.yaml:305-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L319)

## Dependency Analysis
The services depend on shared globals and C++ helpers to maintain consistency across UI updates:

```mermaid
graph LR
SVC["Services<br/>tab5-api-logic.yaml"] --> PARSER["Parsers<br/>tab5_custom.cpp"]
PARSER --> GLOBALS["Globals<br/>tab5-globals.yaml"]
PARSER --> UIH["Hourly UI<br/>forecast_hourly.yaml"]
PARSER --> UID["Daily UI<br/>forecast_daily.yaml"]
GLOBALS --> CENTRAL["Central Panel Flags<br/>has_rain, has_alerts, etc."]
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-globals.yaml:63-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L123)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-globals.yaml:63-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L123)

## Performance Considerations
- Payload size limits: Both hourly and daily bulk services reject payloads exceeding 2048 bytes to prevent out-of-memory errors on the ESP32-P4.
- In-place parsing: Uses strtok_r and char buffers instead of std::string to minimize heap usage.
- Conditional animations: Icon roll-in animations only trigger when the underlying condition actually changes, reducing unnecessary LVGL invalidations.
- Efficient color computation: Temperature and humidity colors are computed via optimized functions that avoid floating-point heavy operations in hot paths.
- Central panel visibility: Flags like has_rain and has_alerts are updated incrementally to avoid full redraws.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Payload too long: Ensure bulk payloads stay under 2048 bytes. Split larger datasets into multiple calls as demonstrated in demo scenarios.
- Missing fields: For alert payloads, missing fields default to “Vert” (except phrase_pluie). Verify field order and delimiters.
- Incorrect payload structure: Hourly payloads require 5 fields per record; daily payloads require 9 fields per record. Mismatches will be silently ignored.
- UI not updating: Check that forecast_page_index is correctly set and that the relevant UI layer is visible.
- Alert icons not showing: Ensure alert levels are not “Vert”, empty, or “unknown”. Only non-default levels are rendered.

**Section sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

## Conclusion
The weather forecast services provide a robust, memory-efficient pipeline for pushing bulk weather data to the Tab5 device. By using compact delimited payloads, in-place parsing, and targeted UI updates, the system maintains responsiveness while supporting rich visualizations of hourly and daily forecasts, Meteo-France alerts, and probability indicators. The integration with the central card display ensures users see relevant information through a rotating panel system that adapts to active conditions like rain, alerts, and info banners.

[No sources needed since this section summarizes without analyzing specific files]