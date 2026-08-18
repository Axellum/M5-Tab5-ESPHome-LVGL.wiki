# Data Schemas

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [scenarios.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py)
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
This document specifies all data schemas used by the Tab5 system, focusing on:
- Weather payload formats (hourly forecasts, daily forecasts, Meteo-France alerts)
- Climate state structures (temperature, mode, preset, fan, swing)
- Light configuration schemas (brightness, color values, group memberships)
- Game state persistence formats stored in NVS memory
- Schema versioning strategies, backward compatibility considerations, and migration procedures
- Examples of valid payloads and common error conditions for each schema type

The goal is to provide a clear, authoritative reference for developers integrating with or extending Tab5’s data contracts.

## Project Structure
Key files defining or consuming these schemas:
- API contract and service handlers: tab5-api-logic.yaml
- Global runtime state variables: tab5-globals.yaml
- C++ types and parsing/rendering logic: tab5_custom.h, tab5_custom.cpp
- Home Assistant alert dismissal and cleanup: tab5_alerts.yaml
- Demo payload builders and examples: scenarios.py

```mermaid
graph TB
HA["Home Assistant"] --> SVC["ESPHome Services<br/>tab5_maj_*"]
SVC --> PARSER["C++ Parsers<br/>parse_and_update_*"]
PARSER --> STATE["Global State<br/>globals"]
PARSER --> UI["LVGL UI Updates<br/>refresh_* / update_*"]
UI --> SCREEN["Tab5 Display"]
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5-globals.yaml:14-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L148)

**Section sources**
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5_custom.h:16-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L94)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)

## Core Components
- Weather hourly forecast bulk payload: parsed into HourForecastData and rendered via refresh_hourly_forecast.
- Weather daily forecast bulk payload: parsed into DayForecastData and rendered via refresh_daily_forecast.
- Meteo-France alert payload: pipe-delimited fields processed to update vigilance banners and alert slots.
- Climate state: target/current temperatures plus HVAC mode, preset, fan, swing; persisted in globals and reflected in UI.
- Light configuration: brightness (0–255), on/off state, selected light index; UI reflects brightness percentage and selection.
- Game state persistence: per-game NVS keys store settings and board positions; writes are throttled to reduce flash wear.

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

## Architecture Overview
End-to-end flow for weather and alerts:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Services"
participant CPP as "C++ Parsers"
participant G as "Globals"
participant LV as "LVGL UI"
HA->>ESP : tab5_maj_previsions_heures_bulk(payload)
ESP->>CPP : parse_and_update_heures_bulk(payload)
CPP->>G : cal_heures_data[15]
ESP->>LV : refresh_hourly_forecast(...)
HA->>ESP : tab5_maj_previsions_jours_bulk(payload)
ESP->>CPP : parse_and_update_jours_bulk(payload)
CPP->>G : cal_jours_data[15]
ESP->>LV : refresh_daily_forecast(...)
HA->>ESP : tab5_maj_alerte_meteo_france(payload)
ESP->>CPP : split fields, set has_alerts
ESP->>LV : update rain phrase, alert slots, date color
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)

## Detailed Component Analysis

### Weather Hourly Forecast Payload
- Service: tab5_maj_previsions_heures_bulk
- Payload format: semicolon-separated records; each record uses pipe-delimited fields:
  - idx: integer 0–14
  - heure_texte: string "HH:MM"
  - condition: string (weather icon key)
  - temp: float temperature
  - pluvio: float precipitation amount
- Parsing: parse_and_update_heures_bulk stores into HourForecastData array and triggers refresh_hourly_forecast.
- Validation rules:
  - Total payload length must be ≤ 2048 bytes; otherwise rejected to avoid OOM.
  - Each record must have at least 5 fields; extra fields are ignored.
  - idx must be within 0–14; out-of-range entries are skipped.
- Example references:
  - Record construction and size checks: scenarios.py
  - Parser implementation: tab5_custom.cpp

```mermaid
flowchart TD
Start(["Receive heures bulk"]) --> CheckLen{"Length <= 2048?"}
CheckLen --> |No| Reject["Reject payload (too long)"]
CheckLen --> |Yes| Split["Split by ';'"]
Split --> ForEach["For each record"]
ForEach --> Parse["Split by '|' -> [idx, time, cond, temp, pluvio]"]
Parse --> Validate{"idx 0..14 and >=5 fields?"}
Validate --> |No| Skip["Skip record"]
Validate --> |Yes| Store["Store in HourForecastData[idx]"]
Store --> Next["Next record"]
Next --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [scenarios.py:131-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L136)

**Section sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [scenarios.py:109-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L109-L136)

### Weather Daily Forecast Payload
- Service: tab5_maj_previsions_jours_bulk
- Payload format: semicolon-separated records; each record uses pipe-delimited fields:
  - idx: integer 0–14
  - nom_jour: string day label
  - condition: string (weather icon key)
  - tmin: float minimum temperature
  - tmax: float maximum temperature
  - est_repos: "0"/"1"
  - est_dimanche: "0"/"1"
  - est_passe: "0"/"1"
  - heures_ouverture: string work hours range
- Parsing: parse_and_update_jours_bulk stores into DayForecastData array and triggers refresh_daily_forecast.
- Validation rules:
  - Total payload length must be ≤ 2048 bytes; otherwise rejected to avoid OOM.
  - Each record must have at least 9 fields; extra fields are ignored.
  - idx must be within 0–14; out-of-range entries are skipped.
- Example references:
  - Record construction and size checks: scenarios.py
  - Parser implementation: tab5_custom.cpp

```mermaid
flowchart TD
Start(["Receive jours bulk"]) --> CheckLen{"Length <= 2048?"}
CheckLen --> |No| Reject["Reject payload (too long)"]
CheckLen --> |Yes| Split["Split by ';'"]
Split --> ForEach["For each record"]
ForEach --> Parse["Split by '|' -> 9 fields"]
Parse --> Validate{"idx 0..14 and >=9 fields?"}
Validate --> |No| Skip["Skip record"]
Validate --> |Yes| Store["Store in DayForecastData[idx]"]
Store --> Next["Next record"]
Next --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [scenarios.py:139-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L139-L152)

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.h:16-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L25)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [scenarios.py:118-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L118-L152)

### Meteo-France Alerts Payload
- Service: tab5_maj_alerte_meteo_france
- Payload format: pipe-delimited fields (exactly 11):
  - phrase_pluie: string
  - globale: "Vert"/"Jaune"/"Orange"/"Rouge"
  - vent: level
  - inondation: level
  - orages: level
  - pluie_inondation: level
  - neige_verglas: level
  - grand_froid: level
  - vagues_submersion: level
  - canicule: level
  - avalanches: level
- Behavior:
  - Sets global has_alerts based on active levels.
  - Colors the date according to globale.
  - Populates up to 4 alert slots with icons and colors.
  - Updates rain phrase display.
- Validation rules:
  - Buffer size is 1024 bytes; payloads exceeding this are truncated safely.
  - Missing fields default to "Vert" except phrase_pluie which defaults to empty.
- Example references:
  - Field list and buffer size: scenarios.py
  - Handler implementation: tab5-api-logic.yaml

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant SVC as "ESPHome Service"
participant UI as "UI Update"
HA->>SVC : tab5_maj_alerte_meteo_france(payload)
SVC->>SVC : split fields by '|'
SVC->>UI : update_rain_phrase_ui(phrase_pluie)
SVC->>UI : set date color by globale
SVC->>UI : populate up to 4 alert slots with icons/colors
SVC->>SVC : set has_alerts flag
```

**Diagram sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [scenarios.py:78-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L78-L95)

**Section sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [scenarios.py:78-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L78-L95)

### Climate State Structure
- Fields:
  - target: string representing target temperature
  - current: string representing current temperature
  - mode: string HVAC mode
  - preset: string preset mode
  - fan: string fan mode
  - swing: string swing mode
- Persistence:
  - Stored in globals clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode.
- UI updates:
  - Values are converted/updated in the service handler and then re-colored via a centralized script.
- Validation rules:
  - Temperature strings are parsed as floats; invalid values will not update UI.
  - Mode/preset/fan/swing are treated as opaque strings; only known values produce expected UI states.

```mermaid
classDiagram
class ClimateState {
+string target
+string current
+string mode
+string preset
+string fan
+string swing
}
class Globals {
+float clim_target_temp
+string clim_hvac_mode
+string clim_preset_mode
+string clim_fan_mode
+string clim_swing_mode
}
ClimateState --> Globals : "updates"
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

### Light Configuration Schema
- Brightness:
  - Range 0–255; represented as percentage in UI.
  - NaN indicates off; UI sets arc to 0 and hides percentage when off.
- Color:
  - Not part of the core schema here; color presets are handled by UI components and scripts.
- Group membership:
  - Current light entity tracked in current_light_entity; popup shows one of three lights (index 0–2).
- UI synchronization:
  - sync_light_popup_brightness updates arc and percentage label.
  - show_light_popup_ui selects the active light and updates power icon and selection border.

```mermaid
flowchart TD
Start(["Light state update"]) --> CheckOn{"Is light on?"}
CheckOn --> |No| SetZero["Set arc=0, hide % if needed"]
CheckOn --> |Yes| ReadB["Read brightness (0..255)"]
ReadB --> Clamp["Clamp to 0..255"]
Clamp --> UpdateArc["Update arc and % label"]
SetZero --> End(["Done"])
UpdateArc --> End
```

**Diagram sources**
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

**Section sources**
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

### Game State Persistence (NVS)
- Storage model:
  - Per-game NVS keys store both settings and current position/board state.
  - Writes are throttled to minimize flash wear; changes are staged in RAM and flushed periodically or on force.
- Key elements:
  - Settings include game size, mode, human/AI parameters, handicap.
  - Position includes board state, move number, captures, side to move, ko state.
- Persistence functions:
  - persist_load() restores from NVS.
  - persist_save() writes to NVS with throttling.
  - stash_settings()/stash_position() stage changes in RAM before flush.

```mermaid
sequenceDiagram
participant UI as "Game UI"
participant RAM as "RAM staging"
participant NVS as "NVS storage"
UI->>RAM : stash_settings() / stash_position()
Note over RAM : g_dirty = true
loop Throttled flush
RAM->>NVS : persist_save() if (now - last) >= min_ms
end
UI->>NVS : persist_load() on boot
```

**Diagram sources**
- [go_game.cpp:356-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L356-L397)

**Section sources**
- [go_game.cpp:356-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L356-L397)

## Dependency Analysis
- tab5-api-logic.yaml defines services that call C++ parsers and UI refresh functions.
- tab5_custom.cpp implements parsers and UI updates using global arrays and helpers.
- tab5-globals.yaml holds shared state consumed by multiple handlers and UI components.
- Home Assistant packages manage alert dismissal and cleanup, feeding back into Tab5 via events and services.

```mermaid
graph LR
A["tab5-api-logic.yaml"] --> B["tab5_custom.cpp"]
B --> C["tab5-globals.yaml"]
D["tab5_alerts.yaml"] --> A
E["scenarios.py"] --> A
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [scenarios.py:131-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L152)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [scenarios.py:131-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L152)

## Performance Considerations
- Bulk payloads are limited to 2048 bytes to prevent out-of-memory conditions during parsing.
- In-place tokenization with strtok_r avoids heap allocations in hot paths.
- NVS writes are throttled to reduce flash wear and improve responsiveness.
- UI updates are optimized to avoid redundant repaints (e.g., icon roll suppression when unchanged).

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Payload too long:
  - Heures/jours bulk payloads > 2048 bytes are rejected; split into smaller batches.
- Truncated alert payload:
  - Alert payload buffer is 1024 bytes; ensure payloads fit within this limit.
- Invalid climate values:
  - Non-numeric temperature strings will not update UI; validate inputs before sending.
- Light brightness NaN:
  - When light is off, brightness may be NaN; UI treats it as 0 and hides percentage.
- Dismissed alerts not clearing:
  - Ensure Home Assistant scripts update dismissed lists and trigger refresh automation.

**Section sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_api_logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

## Conclusion
Tab5’s data schemas are defined through a combination of ESPHome services, C++ parsers, and global state. Weather payloads use compact, delimited formats for efficient transmission and parsing. Climate and light states are synchronized between Home Assistant and the device UI via well-defined fields. Game state persistence leverages NVS with throttled writes to balance durability and performance. Adhering to payload size limits, field order, and validation rules ensures reliable operation across updates and integrations.

[No sources needed since this section summarizes without analyzing specific files]