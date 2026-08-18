# API Service Handlers and Logic

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the ESPHome API service handlers and business logic that drive real-time updates on the Tab5 device from Home Assistant. It focuses on:
- The ESPHome services defined in tab5-api-logic.yaml and their lambda handlers
- The C++ implementation in tab5_custom.{h,cpp} that performs data transformation, state management, and LVGL UI updates
- The push-based communication pattern (no polling) using ESPHome api: services
- Error handling, validation, and event-driven architecture enabling instant UI refreshes

The system is designed so that YAML defines the contract (service names and payloads), while C++ encapsulates all LVGL interactions to keep the UI layer consistent and maintainable.

## Project Structure
At a high level:
- tab5-api-logic.yaml declares ESPHome API services with variables and lambdas that parse payloads and call C++ helpers to update the UI
- tab5-globals.yaml holds shared state variables used across services and scripts
- tab5_custom.h declares functions and structures for parsing, rendering, animations, and color constants
- tab5_custom.cpp implements parsing, state synchronization, LVGL updates, and animation helpers

```mermaid
graph TB
HA["Home Assistant"] --> |api: services| ESP["ESPHome Device"]
ESP --> |lambda| SVC["Service Handler<br/>tab5-api-logic.yaml"]
SVC --> |C++ calls| CORE["Business Logic<br/>tab5_custom.cpp"]
CORE --> |LVGL updates| UI["LVGL UI"]
CORE <- --> G["Shared State<br/>tab5-globals.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:14-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L14-L95)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Core Components
- ESPHome API Services: Each service receives a payload or typed variables, validates input, transforms data, and invokes C++ functions to update UI elements and global state.
- Data Transformation Layer: C++ functions parse bulk payloads efficiently using stack buffers and strtok_r to avoid heap fragmentation. They populate DayForecastData/HourForecastData arrays and trigger UI refresh.
- State Management: Shared globals track UI state (current panels, flags like has_alerts/has_rain/has_info, climate modes, calendar view state).
- UI Rendering: All LVGL updates are centralized through helper functions to ensure consistent behavior, safe null checks, and optimized animations.

Key responsibilities by file:
- tab5-api-logic.yaml: Service definitions, variable mapping, lambda orchestration, script execution triggers
- tab5_custom.h: Public API for parsing, rendering, animations, central panel context, and semantic colors
- tab5_custom.cpp: Parsing, state sync, LVGL updates, animations, and utility functions
- tab5-globals.yaml: Global variables for cross-service state sharing

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.h:14-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L14-L95)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Architecture Overview
The system uses an event-driven, push-only model:
- Home Assistant pushes updates via ESPHome api: services
- Lambdas validate and transform payloads into structured data
- C++ functions update shared state and LVGL widgets
- Central panel rotator and forecast pages react to state changes without polling

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Lambda"
participant Cpp as "C++ Business Logic"
participant UI as "LVGL UI"
participant G as "Globals"
HA->>ESP : Call service with payload
ESP->>ESP : Validate variables/payload
ESP->>Cpp : parse_and_update_*() / refresh_*()
Cpp->>G : Update shared state
Cpp->>UI : Apply LVGL updates/animations
Note over Cpp,UI : All LVGL calls go through helpers
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Detailed Component Analysis

### Weather Forecast Bulk Updates
- Services:
  - tab5_maj_previsions_heures_bulk: Parses hourly forecast payload, updates g_hour_slots, refreshes hourly forecast tiles, and updates page title
  - tab5_maj_previsions_jours_bulk: Parses daily forecast payload, updates g_day_slots, refreshes daily forecast tiles, invalidates alarm planning, and rebuilds planning banner locally
- C++ Implementation:
  - parse_and_update_heures_bulk: In-place parsing with stack buffer, populates HourForecastData
  - parse_and_update_jours_bulk: In-place parsing, populates DayForecastData and cal_heures
  - refresh_hourly_forecast/refresh_daily_forecast: Render data to LVGL slots with icons, temperatures, probabilities, and animations

```mermaid
flowchart TD
Start(["Receive Payload"]) --> Parse["Parse with strtok_r<br/>into structs"]
Parse --> Valid{"Payload valid?"}
Valid --> |No| LogErr["Log error & exit"]
Valid --> |Yes| UpdateState["Update g_day_slots/g_hour_slots"]
UpdateState --> RefreshUI["Refresh forecast tiles"]
RefreshUI --> Title["Update page title if visible"]
Title --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Shutter Status and Voice Wake Word Control
- Service: tab5_maj_volet_etat
  - Variables: etat_physique
  - Behavior: Updates shutter icon and state labels based on movement/open/closed states; enables/disables micro_wake_word.stop model when moving
- C++ Integration: Uses UIColor constants and LVGL label/icon setters via direct LVGL calls within lambda (permitted here due to simple state mapping)

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "Lambda"
participant LV as "LVGL"
participant VWW as "micro_wake_word"
HA->>ESP : tab5_maj_volet_etat(etat_physique)
ESP->>LV : Update icon/text/color
alt Moving
ESP->>VWW : enable_model(stop)
else Not Moving
ESP->>VWW : disable_model(stop)
end
```

**Diagram sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)

**Section sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)

### Climate Control Updates
- Service: tab5_maj_clim
  - Variables: target, current, mode, preset, fan, swing
  - Behavior: Converts strings to floats, updates target/current labels and arc, sets climate mode globals, then executes tab5_clim_recolor script to recolor UI consistently
- C++ Integration: Relies on globals clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "Lambda"
participant G as "Globals"
participant Script as "tab5_clim_recolor"
HA->>ESP : tab5_maj_clim(target,current,mode,preset,fan,swing)
ESP->>G : Set clim_target_temp, modes
ESP->>ESP : Update labels/arc
ESP->>Script : Execute recolor script
```

**Diagram sources**
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-globals.yaml:18-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L48)

**Section sources**
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-globals.yaml:18-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L48)

### Weather Alerts and Probabilities
- Services:
  - tab5_maj_alerte_meteo_france: Parses pipe-delimited vigilance fields, updates rain phrase UI, date color, and up to 4 alert slots with appropriate icons/colors
  - tab5_maj_probabilites: Sets global_neige and updates rain prediction icon based on snow probability
  - tab5_maj_meteo_actuelle: Updates humidity and adjusts rain prediction icon color
- C++ Integration: Uses UIColor constants, MeteoIcon glyphs, and LVGL label/icon setters

```mermaid
flowchart TD
A["Alert Payload"] --> B["Split fields by '|'"]
B --> C{"Any active alerts?"}
C --> |Yes| D["Set has_alerts=true"]
D --> E["Render up to 4 alert slots with icons/colors"]
C --> |No| F["Hide alert slots"]
E --> G["Update date color by vigilance level"]
F --> H["Done"]
G --> H
```

**Diagram sources**
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_custom.h:409-422](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L409-L422)

**Section sources**
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_custom.h:409-422](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L409-L422)

### Rain Intensity Visualization
- Service: tab5_maj_pluie_1h
  - Variables: index_5mn, intensite
  - Behavior: Maps intensity levels to colors and heights for 9 time slots; updates has_rain flag based on any non-empty slot
- C++ Integration: Uses UIColor RAIN_* constants and LVGL bar height/color setters

```mermaid
flowchart TD
Start(["index,intensite"]) --> Map["Map intensity to color/height"]
Map --> Slot{"Slot exists?"}
Slot --> |Yes| Update["Set bar color & height"]
Slot --> |No| Skip["Ignore"]
Update --> Check["Scan all 9 slots"]
Check --> HasRain{"Any bar > 0?"}
HasRain --> |Yes| SetFlag["Set has_rain=true"]
HasRain --> |No| ClearFlag["Set has_rain=false"]
SetFlag --> End(["Done"])
ClearFlag --> End
Skip --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:323-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L371)

**Section sources**
- [tab5-api-logic.yaml:323-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L371)

### Central Info Text and Vocal Responses
- Services:
  - tab5_maj_info_texte: Updates central info panel text, color, and dismiss ID; delegates to update_info_text_ui
  - tab5_maj_reponse_vocale: Executes tab5_show_vocal_response script with text
  - tab5_assist_reponse: Renders rich assistant response (Markdown + optional image), opens popup automatically
- C++ Integration: update_info_text_ui handles UTF-8 normalization, multi-line text, font selection, and central panel transitions

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "Lambda"
participant Cpp as "update_info_text_ui"
participant UI as "Central Panel"
HA->>ESP : tab5_maj_info_texte(texte,couleur,meteo_id)
ESP->>Cpp : Normalize text, set font, apply color
Cpp->>UI : Show/hide panels, transition if needed
```

**Diagram sources**
- [tab5-api-logic.yaml:375-386](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L386)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

**Section sources**
- [tab5-api-logic.yaml:375-386](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L386)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

### Home Assistant Alerts Bulk
- Service: tab5_maj_alertes_ha_bulk
  - Variable: payload (pipe-delimited alert entries)
  - Behavior: Parses up to 4 alerts, updates has_ha flags, synchronizes central panel visibility, animates new alert entry
- C++ Integration: parse_and_update_ha_alerts_bulk handles dismissal tracking, UTF-8 normalization, and central panel rotation

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "Lambda"
participant Cpp as "parse_and_update_ha_alerts_bulk"
participant UI as "Central Panel"
HA->>ESP : tab5_maj_alertes_ha_bulk(payload)
ESP->>Cpp : Parse alerts, update flags
Cpp->>UI : Sync visibility, animate new alert
```

**Diagram sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

**Section sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

### Planning Banner and Alarm Invalidation
- Service: tab5_maj_planning (legacy compatibility)
  - Variables: ligne1, ligne2
  - Behavior: Updates planning text via update_planning_text_ui
- Derived Planning: After tab5_maj_previsions_jours_bulk, build_planning_lines_from_jours generates planning lines locally from parsed day data
- C++ Integration: build_planning_lines_from_jours computes next two workdays with early shift highlighting and formatting

```mermaid
flowchart TD
A["Days Parsed"] --> B["build_planning_lines_from_jours"]
B --> C{"Next workday found?"}
C --> |Yes| D["Format line with name/time"]
C --> |No| E["Show 'No work planned'"]
D --> F["Update planning banner"]
E --> F
```

**Diagram sources**
- [tab5-api-logic.yaml:453-464](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L464)
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)

**Section sources**
- [tab5-api-logic.yaml:453-464](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L464)
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)

### Calendar Popup and Day Details
- Services:
  - tab5_maj_calendrier_mois: Stores month data (codes, hours, details) and re-renders if popup is open for that month
  - tab5_maj_calendrier_jour: Renders day detail lines if popup is open and date matches
- C++ Integration: cal_store_month_data, cal_render_month, cal_render_day_detail manage caching, rendering, and detail display

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "Lambda"
participant Cpp as "Calendar Functions"
participant UI as "Calendar Popup"
HA->>ESP : tab5_maj_calendrier_mois(annee,mois,codes,heures,details)
ESP->>Cpp : Store month data
ESP->>ESP : Check if popup open for month
alt Open
ESP->>Cpp : cal_render_month()
else Closed
ESP->>ESP : Cache only
end
```

**Diagram sources**
- [tab5-api-logic.yaml:481-506](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L506)
- [tab5-custom.h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)

**Section sources**
- [tab5-api-logic.yaml:481-506](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L506)
- [tab5_custom.h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)

### Upcoming Appointments and Alarm Scheduling
- Service: tab5_maj_rdv_prochains
  - Variable: payload (epoch|title pairs)
  - Behavior: Stores appointments and updates next appointment sensor
- C++ Integration: rdv_store manages appointment list and deduplication to prevent repeated announcements

```mermaid
flowchart TD
Start(["Payload epoch|title~..."]) --> Store["rdv_store(payload)"]
Store --> Update["Update tab5_rdv_next_sensor"]
Update --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:465-480](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L480)

**Section sources**
- [tab5-api-logic.yaml:465-480](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L480)

## Dependency Analysis
The system exhibits clear separation between configuration (YAML) and implementation (C++):
- tab5-api-logic.yaml depends on C++ functions declared in tab5_custom.h
- tab5_custom.cpp implements parsing, state management, and LVGL updates
- tab5-globals.yaml provides shared state accessible from both YAML lambdas and C++ code
- External dependencies include ESPHome LVGL framework, micro_wake_word component, and online_image component

```mermaid
graph LR
YAML["tab5-api-logic.yaml"] --> H["tab5_custom.h"]
H --> CPP["tab5_custom.cpp"]
YAML --> G["tab5-globals.yaml"]
CPP --> LVGL["LVGL Framework"]
YAML --> MW["micro_wake_word"]
YAML --> OI["online_image"]
```

**Diagram sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5_custom.h:14-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L14-L95)
- [tab5_custom.cpp:19-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L19-L26)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5_custom.h:14-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L14-L95)
- [tab5_custom.cpp:19-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L19-L26)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Performance Considerations
- Memory Efficiency: Bulk parsers use stack buffers (char buf[2049]) instead of heap allocations to avoid SRAM fragmentation
- Validation: Payload length checks prevent out-of-memory conditions (e.g., >2048 bytes rejected)
- Animation Optimization: Short durations and reduced amplitudes minimize repaint costs on embedded displays
- Lazy Rendering: Calendar data cached with TTL and eviction policy reduces redundant processing
- Null Safety: All LVGL operations guarded by nullptr checks to handle uninitialized UI state during boot

## Troubleshooting Guide
Common issues and their handling:
- Payload Too Long: Services log errors and reject oversized payloads to prevent memory exhaustion
- Invalid UTF-8: Text normalization converts Latin-1 mojibake to proper UTF-8 before display
- Null Widget References: All LVGL calls check for nullptr to handle cases where UI not yet initialized
- Alert Dismissal: Local dismissal tracking prevents re-displaying dismissed alerts until they're refreshed
- Central Panel Conflicts: Visibility synchronization ensures only one panel is shown at a time

Error handling patterns:
- Early returns on null pointers or invalid state
- Logging with ESP_LOGE/ESP_LOGI for debugging
- Graceful degradation when data is incomplete (e.g., SNTP not synchronized)

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

## Conclusion
The Tab5 API service handlers implement a robust, event-driven architecture that enables real-time updates without polling. The separation between YAML service definitions and C++ business logic ensures maintainability and performance. Key strengths include:
- Efficient bulk data processing with memory-conscious parsing
- Centralized LVGL interaction through helper functions
- Comprehensive error handling and validation
- Flexible state management through shared globals
- Optimized animations and lazy rendering for embedded constraints

This design enables reliable push-based communication between Home Assistant and the Tab5 device while maintaining responsive UI performance on resource-constrained hardware.