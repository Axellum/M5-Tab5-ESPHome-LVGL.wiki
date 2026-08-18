# Weather Data Schemas

<cite>
**Referenced Files in This Document**
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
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
10. Appendices

## Introduction
This document specifies the weather data schemas used by the Tab5 system, focusing on:
- Hourly forecast payload format (temperature, humidity proxy via precipitation probability, wind speed where applicable, and precipitation probability).
- Daily forecast structure covering up to 15 days with condition codes, temperature ranges, and related flags.
- Meteo-France alert schema including vigilance levels and hazard types.
- Rain intensity levels and their visual mapping.
- Validation rules, error handling for malformed data, and backward compatibility considerations.

The goal is to provide a clear contract between Home Assistant (HA) and the Tab5 firmware so that updates remain robust and compatible over time.

## Project Structure
Weather data flows from HA templates and automations into ESPHome services, which parse compact payloads and update LVGL UI widgets. Key components:
- HA prepares serialized payloads for hourly/daily forecasts and alerts.
- ESPHome parses these payloads into internal structures and refreshes forecast tiles and panels.
- Rain intensity and alert visuals are updated based on parsed values.

```mermaid
graph TB
HA["Home Assistant<br/>Templates & Automations"] --> |Bulk payloads| FW["ESPHome Firmware<br/>Parsing & UI Update"]
FW --> LVGL["LVGL Widgets<br/>Forecast Tiles & Panels"]
FW --> Alerts["Meteo-France Alerts<br/>Vigilance Levels"]
FW --> Rain["Rain Intensity Bars<br/>1h Forecast"]
```

**Diagram sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-379](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L379)

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-379](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L379)

## Core Components
- Hourly forecast data model:
  - Fields: index (0–14), hour text, condition code, temperature (float), precipitation amount/probability (float).
  - Stored in an array of 15 slots; UI renders 5 visible at a time across pages.
- Daily forecast data model:
  - Fields: day label, condition code, min/max temperature, flags (rest day, Sunday, past), optional opening hours string.
  - Stored in an array of 15 slots; UI renders 5 visible at a time across pages.
- Meteo-France alert payload:
  - Pipe-delimited fields: rain phrase, global vigilance level, and per-hazard vigilance levels (wind, flood, thunderstorms, rain-flood, snow/ice, cold wave, waves-submersion, heatwave, avalanches).
- Rain intensity levels:
  - Four levels mapped to colors and bar heights for a 1-hour short-term graph.

**Section sources**
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)

## Architecture Overview
The end-to-end flow:
1. HA templates build compact payloads for hourly and daily forecasts, plus alerts and rain intensity.
2. ESPHome receives bulk payloads and parses them into internal arrays.
3. UI refresh functions render forecast tiles and panels using parsed data.
4. Alert and rain panels update icons, colors, and bar heights based on vigilance levels and intensities.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant FW as "ESPHome Firmware"
participant UI as "LVGL UI"
HA->>FW : Push hourly bulk payload
FW->>FW : Parse hourly records (index|hour|condition|temp|precip)
FW->>UI : Refresh hourly forecast tiles
HA->>FW : Push daily bulk payload
FW->>FW : Parse daily records (day|condition|tmin|tmax|flags|hours)
FW->>UI : Refresh daily forecast tiles
HA->>FW : Push Meteo-France alerts (pipe-delimited)
FW->>FW : Map vigilance levels to colors/icons
FW->>UI : Update alert panel
HA->>FW : Push 1h rain intensity (index_5mn, intensity)
FW->>FW : Map intensity to color/height
FW->>UI : Update rain bars
```

**Diagram sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-379](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L379)

## Detailed Component Analysis

### Hourly Forecast Schema
- Payload format:
  - Delimiter: semicolon separates records; pipe separates fields within a record.
  - Record fields:
    - idx: integer 0–14
    - heure_texte: string like "HH:00"
    - condition: string code (e.g., sunny, cloudy, rainy, pouring)
    - temp: float temperature
    - pluvio: float precipitation amount or probability indicator
- Internal model:
  - Array of 15 entries with fields: hour text, condition, temperature, precipitation.
- UI rendering:
  - Five tiles shown per page; left-to-right order is reverse of index.
  - Temperature colored by gradient; precipitation displayed when > 0.

Validation rules:
- Max payload length enforced to avoid memory issues.
- Only indices within 0–14 are accepted; extra fields ignored.
- Missing or malformed numeric fields default safely via parsing.

Example construction (conceptual):
- Three chunks of five records each to keep payloads under the limit.
- Each chunk pushed separately to ESPHome.

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L382)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_hour_card.yaml:1-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L37)

### Daily Forecast Schema
- Payload format:
  - Delimiter: semicolon separates records; pipe separates fields within a record.
  - Record fields:
    - jour: integer 0–14
    - nom_jour: string day label
    - condition: string code
    - tmin: float minimum temperature
    - tmax: float maximum temperature
    - est_repos: boolean flag ("1"/"0")
    - est_dimanche: boolean flag ("1"/"0")
    - est_passe: boolean flag ("1"/"0")
    - heures_ouverture: optional string "HH:MM-HH:MM"
- Internal model:
  - Array of 15 entries with fields: day label, condition, min/max temps, flags, opening hours.
- UI rendering:
  - Five tiles shown per page; displays day label, min/max temperatures, and weather icon.
  - Past days show placeholders instead of temperatures.

Validation rules:
- Max payload length enforced to avoid memory issues.
- Indices within 0–14 accepted; extra fields ignored.
- Flags parsed as single-character booleans.

**Section sources**
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.h:16-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L25)

### Meteo-France Alert Schema
- Payload format:
  - Pipe-delimited fields:
    - phrase_pluie: human-readable next-rain phrase
    - globale: overall vigilance level ("Vert", "Jaune", "Orange", "Rouge")
    - vent: wind vigilance level
    - inondation: flood vigilance level
    - orages: thunderstorm vigilance level
    - pluie_inondation: rain-flood vigilance level
    - neige_verglas: snow/ice vigilance level
    - grand_froid: cold wave vigilance level
    - vagues_submersion: waves/submersion vigilance level
    - canicule: heatwave vigilance level
    - avalanches: avalanche vigilance level
- UI behavior:
  - Date color changes based on global vigilance level.
  - Up to four active hazards displayed with icons and severity-based colors.
  - "Vert" or empty/unknown levels are treated as inactive.

Validation rules:
- Buffer size increased to accommodate longer phrases and full payloads.
- Missing fields default to empty strings; invalid levels ignored.

**Section sources**
- [automations_examples.yaml.example:325-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L325-L331)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### Rain Intensity Levels and Visual Mapping
- Supported levels:
  - Pluie faible (light rain)
  - Pluie modérée (moderate rain)
  - Pluie forte (heavy rain)
  - Pluie très forte / Pluie trés forte (extreme rain; both spellings supported)
- Visual mapping:
  - Each level maps to a specific color and bar height.
  - Empty state uses inactive color and zero height.
- Input:
  - index_5mn: integer 0–8 representing 5-minute intervals within a 1-hour window.
  - intensite: one of the above levels.

Validation rules:
- Index must be within 0–8; otherwise no bar is updated.
- Unknown intensity leaves the bar inactive.

**Section sources**
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [template_sensors_examples.yaml:26-56](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L26-L56)

### Data Flow and Processing Logic
- Parsing:
  - In-place tokenization avoids heap fragmentation and respects SRAM constraints.
  - Strict field counts ensure robustness against malformed payloads.
- Rendering:
  - UI refresh functions update labels, icons, and colors based on parsed data.
  - Icon roll animations only trigger when conditions change.

```mermaid
flowchart TD
Start(["Receive Payload"]) --> ValidateLen{"Payload Length OK?"}
ValidateLen --> |No| Reject["Reject to avoid OOM"]
ValidateLen --> |Yes| SplitRecords["Split by ';'"]
SplitRecords --> ForEachRecord["For each record"]
ForEachRecord --> SplitFields["Split by '|'"]
SplitFields --> ValidateFields{"Fields >= Required?"}
ValidateFields --> |No| Skip["Skip record"]
ValidateFields --> |Yes| MapFields["Map to internal model"]
MapFields --> UpdateUI["Refresh UI elements"]
UpdateUI --> End(["Done"])
Reject --> End
Skip --> End
```

**Diagram sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Dependency Analysis
Key dependencies and relationships:
- HA templates construct payloads consumed by ESPHome services.
- ESPHome parsing functions depend on strict delimiter conventions and field ordering.
- UI components rely on consistent field names and value formats.
- Colors and icons are centralized to maintain consistency across modules.

```mermaid
graph LR
HA_Templates["HA Templates"] --> HA_Auto["HA Automations"]
HA_Auto --> FW_Parse["ESPHome Parsing"]
FW_Parse --> FW_Models["Internal Models"]
FW_Models --> FW_UI["LVGL UI Updates"]
FW_UI --> Colors["Color Constants"]
FW_UI --> Icons["Meteo Icons"]
```

**Diagram sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.h:594-642](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L642)

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.h:594-642](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L642)

## Performance Considerations
- Payload size limits prevent out-of-memory errors on constrained devices.
- In-place parsing reduces heap usage and fragmentation.
- UI updates are optimized to avoid redundant repaints (e.g., icon roll suppression when unchanged).
- Chunked hourly payloads reduce latency and risk of large transfers.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Malformed payload:
  - Symptom: No update or partial display.
  - Cause: Incorrect delimiters, missing fields, or excessive length.
  - Resolution: Ensure correct field order and count; keep payloads under the enforced limit.
- Invalid indices:
  - Symptom: Some tiles not updating.
  - Cause: Index outside 0–14 (hourly) or 0–14 (daily).
  - Resolution: Validate indices before sending.
- Unknown vigilance levels:
  - Symptom: Alerts not shown or miscolored.
  - Cause: Non-standard level strings.
  - Resolution: Use standard levels ("Vert", "Jaune", "Orange", "Rouge"); ignore unknowns.
- Rain intensity mismatches:
  - Symptom: Bars not reflecting expected intensity.
  - Cause: Unsupported spelling or index out of range.
  - Resolution: Use supported levels and indices 0–8; accept both "très" and "trés" variants.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-379](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L379)

## Conclusion
The Tab5 weather data schemas define a compact, robust contract between HA and the firmware. By adhering to the specified payload formats, validation rules, and visual mappings, integrators can ensure reliable display of hourly and daily forecasts, Meteo-France alerts, and rain intensity. Backward compatibility is maintained through graceful handling of missing or unexpected fields and support for known variations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Field Constraints Summary
- Hourly record fields:
  - idx: integer 0–14
  - heure_texte: string "HH:00"
  - condition: string code
  - temp: float
  - pluvio: float
- Daily record fields:
  - jour: integer 0–14
  - nom_jour: string
  - condition: string code
  - tmin: float
  - tmax: float
  - est_repos: "1"/"0"
  - est_dimanche: "1"/"0"
  - est_passe: "1"/"0"
  - heures_ouverture: optional "HH:MM-HH:MM"
- Alert payload fields:
  - phrase_pluie: string
  - globale: "Vert"/"Jaune"/"Orange"/"Rouge"
  - Hazard levels: same set of vigilance levels per type
- Rain intensity:
  - Levels: "Pluie faible", "Pluie modérée", "Pluie forte", "Pluie très forte"/"Pluie trés forte"
  - Index: integer 0–8

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-379](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L379)

### Example Payloads (Conceptual)
- Hourly chunk example (three fields per record omitted for brevity):
  - "0|14:00|rainy|13.0|3.5;1|15:00|cloudy|12.5|2.0;"
- Daily chunk example:
  - "0|Auj.|rainy|10.0|15.0|0|0|0|09:00-18:00;1|Dem.|cloudy|8.0|14.0|0|0|0|"
- Alert payload example:
  - "Pluie dans 10 mn|Orange|Jaune|Vert|Jaune|Vert|Vert|Vert|Vert|Vert|Vert"

Note: These are illustrative; actual payloads must conform to the documented field order and delimiters.

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### Backward Compatibility Considerations
- Tolerate missing fields by defaulting to safe values.
- Accept known variations (e.g., "très" vs "trés").
- Ignore unknown vigilance levels rather than failing.
- Maintain payload size limits to avoid breaking older firmware versions.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-api-logic.yaml:200-379](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L379)