# Hourly Forecast Service

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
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
This document specifies the API for the tab5_maj_previsions_heures_bulk service that pushes hourly weather forecasts to the Tab5 device. It defines the payload format, field semantics, validation rules, and the end-to-end flow from Home Assistant automation through ESPHome to the LVGL UI. It also documents how the 15-slot horizontal forecast is rendered and updated in real time.

## Project Structure
The hourly forecast feature spans several components:
- ESPHome API service definition and wiring to C++ logic
- C++ parsing and rendering functions
- LVGL UI components for the hourly forecast cards
- Home Assistant automation examples that build and push payloads
- Demo utilities that model the payload structure

```mermaid
graph TB
HA["Home Assistant Automation"] --> |Calls service| ESPhomeAPI["ESPHome API (tab5_maj_previsions_heures_bulk)"]
ESPhomeAPI --> Parse["C++ Parser<br/>parse_and_update_heures_bulk()"]
Parse --> Store["In-memory slots<br/>cal_heures_data[]"]
Store --> Render["UI Refresh<br/>refresh_hourly_forecast()"]
Render --> LVGL["LVGL Cards<br/>forecast_hourly.yaml + forecast_hour_card.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:483-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L532)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

## Core Components
- ESPHome service: tab5_maj_previsions_heures_bulk accepts a single string payload and triggers C++ parsing and UI refresh.
- C++ parser: parse_and_update_heures_bulk() validates length, splits records by semicolon, then fields by pipe, and updates slot data.
- UI renderer: refresh_hourly_forecast() maps parsed data to LVGL widgets on the hourly page.
- Home Assistant automation: builds chunked payloads (5 slots per call) to respect firmware limits and calls the ESPHome service.

Key responsibilities:
- Payload construction in Home Assistant templates
- Robust parsing with bounds checking in C++
- Efficient UI updates without redundant redraws

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:483-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L532)
- [automations_examples.yaml.example:260-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L295)

## Architecture Overview
The hourly forecast update follows a push-only pattern:
1. Home Assistant automation gathers weather forecast data and constructs a pipe-delimited string for each 5-slot chunk.
2. The automation calls the ESPHome service tab5_maj_previsions_heures_bulk three times to cover all 15 slots.
3. ESPHome invokes the C++ parser to validate and store data into g_hour_slots (internal array).
4. The UI refresh function renders the current page’s five visible cards based on the active page index.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant CPP as "C++ Logic"
participant UI as "LVGL UI"
HA->>API : Call tab5_maj_previsions_heures_bulk(payload)
API->>CPP : parse_and_update_heures_bulk(payload)
CPP-->>CPP : Validate length, split by ';' and '|'
CPP-->>CPP : Update cal_heures_data[idx]
API->>CPP : refresh_hourly_forecast(...)
CPP-->>UI : Update labels/icons/colors
UI-->>HA : Next chunk after delay
```

**Diagram sources**
- [automations_examples.yaml.example:260-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L295)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:483-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L532)

## Detailed Component Analysis

### API Service Definition
- Service name: tab5_maj_previsions_heures_bulk
- Input variable: payload (string)
- Behavior:
  - Calls parse_and_update_heures_bulk(payload)
  - Computes the hourly page index based on forecast_page_index
  - Invokes refresh_hourly_forecast() to render the visible 5-card window

Notes:
- Encryption key is configured at the API layer.
- Reboot timeout is set to avoid zombie states when HA is unreachable.

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

### Payload Format and Validation Rules
- Record separator: semicolon (;)
- Field separator within each record: pipe (|)
- Each hourly record contains 5 fields:
  1) idx: integer index 0..14
  2) heure_texte: time label string (e.g., "HH:00")
  3) condition: weather condition code string used by the icon renderer
  4) temp: numeric temperature value (°C)
  5) pluvio: numeric precipitation amount (mm)
- Total payload size must not exceed 2048 bytes; larger payloads are rejected silently by the firmware to prevent memory issues.
- Parsing uses strtok_r for robust tokenization and bounds checks ensure only valid indices update slots.

Validation behavior:
- Empty payload: ignored
- Over-length payload: logged and rejected
- Malformed record (fewer than 5 fields): skipped
- Out-of-range index: ignored

Data binding:
- Parsed values are stored in an internal array (g_hour_slots / cal_heures_data[])
- UI refresh reads this array to update LVGL widgets

Example payload construction patterns:
- Home Assistant template builds chunks of 5 records separated by semicolons and ends with a trailing semicolon
- Demo utility models the same structure and enforces the 2048-byte limit

**Section sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [automations_examples.yaml.example:260-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L295)
- [scenarios.py:131-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L131-L136)

### UI Rendering of the 15-Slot Horizontal Interface
- The hourly forecast container displays 5 cards at a time, paged across 3 pages to show 15 slots total.
- Page navigation is driven by forecast_page_index; the hourly page is shown when the index is less than 2.
- Each card is defined by a reusable template (forecast_hour_card.yaml) and positioned horizontally via x_pos variables.
- Visual order is left-to-right but corresponds to decreasing data indices so that the rightmost card shows the earliest hour in the window.

Rendering details:
- Time label, temperature, and precipitation indicators are bound to widget IDs like hN_time, hN_temp, hN_prob
- Temperature color is computed dynamically based on value ranges
- Precipitation is shown as a numeric value or a dash when zero
- Weather icons are updated using condition codes and animated on change

Real-time updates:
- After each payload, refresh_hourly_forecast() re-renders the current page’s 5 cards
- Title and context elements are refreshed to reflect the visible range

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:483-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L532)

### Home Assistant Automation Example
- The automation retrieves hourly forecast data and builds three payloads, each containing 5 records.
- Each call includes a small delay to pace updates and avoid overwhelming the device.
- Fields mapped include time, condition, temperature, and precipitation.
- continue_on_error ensures partial updates do not abort the sequence.

Typical flow:
- Gather forecast list
- Loop over 3 chunks
- Build pipe-delimited records joined by semicolons
- Call esphome.tab5_ha_hmi_tab5_maj_previsions_heures_bulk with payload

**Section sources**
- [automations_examples.yaml.example:260-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L295)

### Data Binding Patterns and Real-Time Updates
- Data binding is indirect: Home Assistant sends serialized strings; ESPHome parses them into structured arrays; LVGL reads those arrays during refresh.
- Real-time updates occur immediately upon receiving a payload; there is no polling from the device.
- The system avoids redundant UI work by caching previous icon conditions and animating only when they change.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

## Dependency Analysis
The hourly forecast pipeline depends on coordinated layers:
- Home Assistant automations construct payloads and invoke the ESPHome service
- ESPHome service wires to C++ functions for parsing and rendering
- C++ functions depend on global state and LVGL resources
- LVGL components define the visual layout and widget IDs

```mermaid
graph LR
HA_automation["Home Assistant Automation"] --> |payload| ESPhome_service["ESPHome Service"]
ESPhome_service --> Cpp_parser["C++ Parser"]
Cpp_parser --> Slots["g_hour_slots / cal_heures_data[]"]
Slots --> Renderer["refresh_hourly_forecast()"]
Renderer --> LVGL_cards["LVGL Cards"]
```

**Diagram sources**
- [automations_examples.yaml.example:260-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L295)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:483-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L532)

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)

## Performance Considerations
- Chunked payloads: Sending 5 slots per call keeps payloads under the 2048-byte limit and reduces memory pressure.
- In-place parsing: Uses strtok_r and stack buffers to avoid heap fragmentation.
- Conditional animations: Icon roll animations trigger only when the condition changes, minimizing unnecessary redraws.
- Efficient UI mapping: Only the currently visible page is refreshed, reducing LVGL workload.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Payload too long: If the payload exceeds 2048 bytes, it is rejected. Split into multiple calls of 5 slots each.
- Malformed records: Records missing fields or with invalid indices are ignored. Ensure each record has exactly 5 fields and idx in 0..14.
- No UI update: Verify that forecast_page_index places the hourly page in view and that the service lambda executes without early return due to null UI references.
- Stale data: Confirm that automations run in sequence with delays between chunks and that errors do not abort processing.

Error handling specifics:
- Length check: Logs an error and returns early if payload > 2048 bytes
- Tokenization: Safely handles missing separators and short records
- Index bounds: Only updates slots within 0..14

**Section sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [automations_examples.yaml.example:260-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L295)

## Conclusion
The tab5_maj_previsions_heures_bulk service provides a robust, efficient mechanism to push hourly weather forecasts to the Tab5 device. By using a compact pipe-and-semicolon payload, chunking to respect firmware limits, and leveraging in-place parsing and targeted UI refresh, the system delivers real-time updates with minimal overhead. Home Assistant automations should follow the documented payload structure and pacing to ensure reliable rendering of the 15-slot horizontal forecast interface.

[No sources needed since this section summarizes without analyzing specific files]