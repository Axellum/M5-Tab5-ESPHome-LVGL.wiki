# Data Packing and Parsing Strategy

<cite>
**Referenced Files in This Document**
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [scenarios.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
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
This document explains the Tab5 system’s efficient data packing and parsing strategy for weather forecasts and Météo-France vigilance alerts. The core idea is to serialize multi-valued payloads into compact, delimited strings on the Home Assistant side and parse them in C++ with strtok_r in a single pass for O(n) performance. This avoids dozens of individual network calls per update and reduces pressure on the ESPHome native API connections.

The strategy covers:
- Bulk daily forecast payload format (semicolon-delimited records, pipe-delimited fields)
- Bulk hourly forecast payload format (same conventions)
- Météo-France vigilance payload (pipe-delimited fields)
- In-CPU parsing functions parse_and_update_jours_bulk() and parse_and_update_heures_bulk()
- Atomic LVGL label updates without intermediate redraws
- Error handling for malformed or oversized payloads
- Performance benefits over individual service calls

## Project Structure
The data flow spans three layers:
- Home Assistant configuration and scripts that build and send packed payloads
- ESPHome logic that receives payloads and parses them in firmware
- LVGL UI components that render weather cards and alert banners

```mermaid
graph TB
HA["Home Assistant<br/>Packed Payload Builder"] --> API["ESPHome Native API"]
API --> PARSER["C++ Parser<br/>strtok_r in tab5_custom.cpp"]
PARSER --> DATA["In-memory Forecast Data<br/>cal_jours_data[], cal_heures_data[]"]
DATA --> LVGL["LVGL UI Rendering<br/>forecast_daily.yaml / forecast_hourly.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

## Core Components
- Home Assistant payload builders construct compact strings using semicolons between records and pipes between fields. They enforce size limits to avoid firmware rejection.
- Firmware parsers use strtok_r to split payloads in a single pass, updating arrays in memory without heap churn.
- LVGL rendering reads from parsed data structures and updates labels atomically, avoiding redundant redraws when icons do not change.

Key responsibilities:
- Build and validate payloads on the Home Assistant side
- Parse and store bulk data efficiently in firmware
- Render UI elements based on parsed data

**Section sources**
- [scenarios.py:70-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L70-L152)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)

## Architecture Overview
The architecture uses a push-only model where Home Assistant sends one packed string per dataset type. The firmware parses it once and updates multiple widgets in a single pass.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant FW as "Firmware Parser"
participant LV as "LVGL UI"
HA->>API : "Send packed payload"
API->>FW : "Invoke parser function"
FW->>FW : "Split by ';' then by '|'<br/>Update arrays"
FW->>LV : "Refresh labels/icons"
LV-->>HA : "UI updated"
```

**Diagram sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Detailed Component Analysis

### Bulk Daily Forecast Format
Daily forecasts are serialized as a sequence of records separated by semicolons. Each record contains nine pipe-delimited fields:
- Index (0–14)
- Day name (e.g., “Auj 15”, “Mer 16”)
- Weather condition code
- Minimum temperature
- Maximum temperature
- Rest day flag (“1” if rest day)
- Sunday flag (“1” if Sunday)
- Past day flag (“1” if past)
- Opening hours text

Example payload structure:
- Record 1: “0|Auj 15|sunny|16.0|28.0|0|0|0|09h00 - 17h30;”
- Record 2: “1|Mer 16|cloudy|14.0|24.0|0|0|0|09h00 - 17h30;”
- Additional records follow the same pattern

Parsing behavior:
- The firmware copies the payload into a fixed-size stack buffer to avoid heap allocation
- strtok_r splits records by semicolon
- Each record is further split by pipe into parts
- Fields are validated and stored into cal_jours_data[] at the specified index
- Opening hours are also mirrored into cal_heures[] for temporary display logic

**Section sources**
- [scenarios.py:139-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L139-L152)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)

### Bulk Hourly Forecast Format
Hourly forecasts follow the same convention: semicolon-delimited records with pipe-separated fields. Each record contains five fields:
- Index (0–14)
- Time text (e.g., “14:00”)
- Weather condition code
- Temperature
- Precipitation intensity

Example payload structure:
- Record 1: “0|14:00|sunny|26.0|0.0;”
- Record 2: “1|15:00|partlycloudy|25.5|0.5;”
- Additional records follow the same pattern

Parsing behavior:
- Similar to daily parsing: copy to stack buffer, split by semicolon, then by pipe
- Validate index range and store into cal_heures_data[]
- Supports up to 15 hourly slots

**Section sources**
- [scenarios.py:131-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L136)
- [tab5_custom.cpp:338-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L382)

### Météo-France Vigilance Payload
Vigilance alerts use a pipe-delimited payload with eleven fields:
- Rain phrase
- Global alert level
- Wind alert level
- Flood alert level
- Storm alert level
- Rain/flood combined alert level
- Snow/ice alert level
- Cold wave alert level
- Waves/submersion alert level
- Heatwave alert level
- Avalanche alert level

Example payload structure:
- “Pas de pluie prévue|Vert|Vert|Vert|Jaune|Vert|Vert|Vert|Vert|Vert|Vert”

Parsing behavior:
- Firmware copies payload into a 1024-byte buffer
- strtok_r splits by pipe to extract each field
- Default values are applied for missing fields
- Alert levels determine UI colors and visibility of alert slots
- Rain phrase is displayed in the UI

**Section sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [scenarios.py:78-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L78-L95)

### Parsing Functions: parse_and_update_jours_bulk() and parse_and_update_heures_bulk()
Both functions implement the same parsing pattern:
1. Validate payload length (reject >2048 bytes to prevent OOM)
2. Copy payload to stack buffer
3. Use strtok_r to iterate through records
4. Split each record by pipe into parts
5. Validate field count and index range
6. Update corresponding data structures
7. Mirror opening hours for temporary display

Performance characteristics:
- Single-pass parsing with strtok_r
- No dynamic memory allocation during parsing
- Fixed-size buffers prevent heap fragmentation
- O(n) time complexity relative to payload size

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

### LVGL Integration and Atomic Updates
The UI components consume parsed data without intermediate redraws:
- forecast_daily.yaml defines 5 daily forecast cards with icon layers and tabs
- forecast_hourly.yaml defines 5 hourly forecast cards with reversed visual order
- Icon changes are cached to avoid unnecessary animations and redraws
- Temperature and humidity colors are computed dynamically based on values

Rendering optimization:
- Icon condition caching prevents redundant roll animations
- Labels are updated only when data actually changes
- Color computations are centralized for consistency

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)

## Dependency Analysis
The data flow creates clear dependencies between components:

```mermaid
graph LR
SCENARIOS["scenarios.py<br/>Payload Builders"] --> API_LOGIC["tab5-api-logic.yaml<br/>Service Handlers"]
API_LOGIC --> CUSTOM_CPP["tab5_custom.cpp<br/>Parsing Functions"]
CUSTOM_CPP --> DAILY_UI["forecast_daily.yaml<br/>Daily Cards"]
CUSTOM_CPP --> HOURLY_UI["forecast_hourly.yaml<br/>Hourly Cards"]
```

**Diagram sources**
- [scenarios.py:131-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L152)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [scenarios.py:131-152](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L152)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Performance Considerations
The packed payload strategy provides significant performance benefits:

Network efficiency:
- One API call instead of N calls per dataset
- Reduces TCP connection pressure on the ESPHome native API
- Avoids socket exhaustion issues mentioned in troubleshooting documentation

Memory efficiency:
- Stack-based parsing avoids heap allocation
- Fixed-size buffers prevent memory fragmentation
- No dynamic string concatenation in hot paths

Processing efficiency:
- strtok_r provides O(n) parsing performance
- Single-pass processing minimizes CPU cycles
- Field validation prevents invalid data from corrupting state

UI efficiency:
- Conditional icon updates prevent unnecessary animations
- Batched label updates reduce LVGL invalidation overhead
- Cached icon states prevent redundant redraws

**Section sources**
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)

## Troubleshooting Guide
Common issues and their handling:

Oversized payloads:
- Payloads exceeding 2048 bytes are rejected with error logging
- Prevents out-of-memory conditions on the device
- Home Assistant should pace large datasets across multiple calls

Malformed data:
- Missing fields result in silent failures due to strtok_r behavior
- Empty fields can shift subsequent field positions
- Default values are applied where possible for robustness

Buffer limitations:
- Vigilance alerts use 1024-byte buffers
- Long rain phrases may require careful field management
- Payload builders enforce size constraints before transmission

Error detection strategies:
- Check payload length before sending from Home Assistant
- Monitor ESPHome logs for rejection messages
- Validate field counts match expected formats
- Test with minimal payloads before full datasets

**Section sources**
- [tab5_custom.cpp:338-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L382)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [scenarios.py:78-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L78-L95)

## Conclusion
The Tab5 system’s data packing and parsing strategy represents an efficient solution for handling complex weather data on resource-constrained devices. By serializing multi-valued payloads into compact strings and parsing them with strtok_r in a single pass, the system achieves O(n) performance while minimizing network overhead and memory usage.

Key benefits include:
- Reduced network calls through payload consolidation
- Efficient memory usage with stack-based parsing
- Robust error handling for malformed or oversized data
- Optimized UI rendering with conditional updates
- Clear separation between data preparation and consumption

This approach demonstrates how thoughtful data serialization and parsing can significantly improve performance in embedded systems while maintaining reliability and maintainability.

[No sources needed since this section summarizes without analyzing specific files]