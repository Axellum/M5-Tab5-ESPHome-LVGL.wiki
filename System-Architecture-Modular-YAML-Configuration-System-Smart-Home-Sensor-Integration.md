# Smart Home Sensor Integration

<cite>
**Referenced Files in This Document**
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains the smart home sensor integration centered on tab5-sensors-domotique.yaml. It covers:
- BLE plant sensor discovery and management via Home Assistant entities
- Temperature and humidity sensor integration for rooms and plants
- Dynamic entity registration through YAML substitutions
- Sensor data processing, filtering algorithms, and real-time update mechanisms
- Calibration considerations, data validation, and fallback strategies when sensors are unavailable

The system is designed so that YAML event handlers call centralized C++ helpers to update LVGL UI elements, keeping presentation logic out of YAML and ensuring consistent behavior across all sensors.

## Project Structure
The integration spans several files:
- tab5-sensors-domotique.yaml defines ESPHome sensors bound to Home Assistant entities and wires their on_value handlers to C++ helpers
- user_entities.yaml maps logical names (like entity_plante_1) to concrete Home Assistant entity IDs
- tab5_custom.cpp/h implement the helper functions invoked by on_value lambdas (sorting moisture slots, coloring temperature/humidity/battery, updating pot detail cards)
- ui_components/moisture_sensors.yaml defines the fixed UI slots that receive dynamically sorted plant sensor values
- docs/screens.md documents the plant card behavior and thresholds

```mermaid
graph TB
HA["Home Assistant Entities"] --> ESPhome["ESPHome Sensors<br/>tab5-sensors-domotique.yaml"]
ESPhome --> Helpers["C++ Helpers<br/>tab5_custom.cpp/h"]
Helpers --> LVGL["LVGL UI Updates"]
ESPhome --> |Substitutions| UserEntities["user_entities.yaml"]
LVGL --> PlantSlots["Plant Slots UI<br/>moisture_sensors.yaml"]
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:156-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L409)
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [moisture_sensors.yaml:30-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L30-L64)

**Section sources**
- [tab5-sensors-domotique.yaml:156-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L409)
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [moisture_sensors.yaml:30-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L30-L64)

## Core Components
- Plant moisture sensors (BLE): Five moisture sensors mapped to Home Assistant entities; each triggers a shared handler that sorts and updates four dashboard slots and five detail cards.
- Room temperature and humidity: Sensors for salon and chambre update colored indicators using centralized color functions.
- Light brightness sync: Brightness attributes from lights synchronize a popup arc and percentage label.
- Pot metrics: For each plant, EC (conductivity), illuminance, temperature, and battery are updated with formatted text and semantic colors.

Key responsibilities:
- YAML binds external entities to internal ids and calls C++ helpers on value changes
- C++ helpers perform formatting, color mapping, sorting, and LVGL updates
- UI components define fixed slots/cards that receive dynamic content

**Section sources**
- [tab5-sensors-domotique.yaml:156-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L409)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)

## Architecture Overview
The data flow is event-driven:
- Home Assistant pushes state changes to ESPHome sensors
- Each sensor’s on_value invokes a lambda calling a C++ helper
- The helper formats values, applies thresholds/colors, and updates LVGL widgets
- For plant sensors, all five values are read and re-sorted into four dashboard slots and five detail cards

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ES as "ESPHome Sensor"
participant Y as "YAML on_value"
participant H as "C++ Helper"
participant UI as "LVGL Widgets"
HA->>ES : State change (e.g., moisture_N)
ES-->>Y : on_value(value)
Y->>H : sort_and_update_moisture_slots(values[], icons[], slots[])
H->>UI : Update 4 dashboard slots + 5 detail cards
Note over H,UI : Color mapping uses get_humidity_color() and thresholds
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)

## Detailed Component Analysis

### BLE Plant Sensor Discovery and Management
- Discovery and availability are managed by Home Assistant; ESPHome subscribes to HA entities representing BLE plant sensors (moisture, EC, lux, temp, battery).
- Each plant has multiple entities exposed by HA; the firmware references them via substitutions defined in user_entities.yaml.
- When any moisture sensor updates, the shared handler reads all five moisture values and updates both the dashboard slots and the detail popup cards.

```mermaid
flowchart TD
Start(["Moisture N update"]) --> ReadAll["Read all 5 moisture values"]
ReadAll --> Sort["Sort by moisture level"]
Sort --> Dashboard["Update 4 dashboard slots<br/>(driest, 2nd driest, median, wettest)"]
Sort --> Details["Update 5 detail cards<br/>(icon, %, status)"]
Details --> Metrics["Format EC/lux/temp/battery per card"]
Dashboard --> End(["Done"])
Metrics --> End
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)

**Section sources**
- [user_entities.yaml:35-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L35-L62)
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [screens.md:107-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L119)

### Temperature and Humidity Sensor Integration
- Temperature sensors for greenhouse, salon, and chambre map to dedicated ESPHome sensors that call update_temp_ui to apply gradient coloring and display values.
- Humidity sensors for salon and chambre update icon colors using get_humidity_color, with NaN handling to avoid invalid states.

```mermaid
sequenceDiagram
participant HA as "HA Temp/Hum"
participant ES as "ESPHome Sensor"
participant Y as "on_value"
participant H as "C++ Helper"
participant UI as "LVGL Label/Icon"
HA->>ES : New temp/hum value
ES-->>Y : on_value(x)
alt Temperature
Y->>H : update_temp_ui(label, x)
H->>UI : Set text + gradient color
else Humidity
Y->>H : get_humidity_color(x)
H-->>Y : color
Y->>UI : Set icon color
end
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:204-248](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L204-L248)
- [tab5_custom.h:371-373](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L371-L373)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)

**Section sources**
- [tab5-sensors-domotique.yaml:204-248](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L204-L248)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.h:371-373](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L371-L373)

### Dynamic Entity Registration System
- Logical entity names (e.g., entity_plante_1, entity_temp_salon) are substituted at compile time from user_entities.yaml into the YAML definitions.
- This allows flexible mapping to different HA entities without changing core configuration files.

```mermaid
graph LR
UE["user_entities.yaml"] --> SUB["YAML Substitutions"]
SUB --> CFG["tab5-sensors-domotique.yaml"]
CFG --> ES["ESPHome Sensors"]
```

**Diagram sources**
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)
- [tab5-sensors-domotique.yaml:204-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L204-L301)

**Section sources**
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)
- [tab5-sensors-domotique.yaml:204-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L204-L301)

### Sensor Data Processing and Filtering Algorithms
- Moisture slot sorting: On any moisture update, all five values are collected and sorted to fill four dashboard slots: driest, second driest, median-ranked sensor (labeled “Moy”), and wettest. This ensures the most relevant pots are always visible.
- Threshold-based status: Plant detail cards show watering status based on thresholds aligned with humidity color zones:
  - ≤ 14%: “À arroser !” (red)
  - ≤ 20%: “Bientôt sec” (amber)
  - > 20%: “OK” (green)
- Color mapping:
  - Humidity: get_humidity_color returns semantic colors based on ranges, including special handling for NaN and extreme wet conditions.
  - Temperature: get_temperature_color provides a continuous gradient with cold-to-hot mapping and NaN handling.
  - Battery: get_battery_color maps levels to success/info/warning/error.

```mermaid
flowchart TD
V["Value x"] --> CheckNaN{"Is NaN?"}
CheckNaN --> |Yes| NAN["Return INACTIVE / TEMP_NAN / MOISTURE_NAN"]
CheckNaN --> |No| Type{"Type"}
Type --> |Humidity| HColor["get_humidity_color(x)"]
Type --> |Temperature| TColor["get_temperature_color(x)"]
Type --> |Battery| BColor["get_battery_color(x)"]
HColor --> Apply["Apply to LVGL widget"]
TColor --> Apply
BColor --> Apply
```

**Diagram sources**
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)

**Section sources**
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [screens.md:107-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L119)

### Real-Time Update Mechanisms
- Event-driven updates: Each sensor’s on_value triggers immediate UI refreshes via C++ helpers.
- Shared handlers: All five moisture sensors share a single handler block to minimize duplication and ensure consistent sorting and updates.
- Popup synchronization: Light brightness attribute updates synchronize a popup arc and percentage label only when the current light entity matches, avoiding unnecessary redraws.

```mermaid
sequenceDiagram
participant S as "Sensor"
participant Y as "on_value"
participant H as "Helper"
participant U as "UI"
S-->>Y : Value change
Y->>H : Call helper (e.g., update_temp_ui, update_pot_metric_ui)
H->>U : Update labels/icons/colors
Note over Y,H : Avoids std : : string hot-path; uses char buffers
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)

**Section sources**
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)

### Calibration, Data Validation, and Fallback Strategies
- Calibration: No explicit calibration routines are present in this file; values are consumed directly from HA entities. If calibration is needed, it should be applied upstream in Home Assistant or device firmware.
- Data validation:
  - NaN checks prevent invalid rendering (e.g., humidity icons remain inactive when value is NaN).
  - Bounds checks exist in bulk parsing elsewhere; for sensors, validity relies on HA-provided states.
- Fallback strategies:
  - Unavailable sensors result in NaN states; UI shows inactive placeholders (“--”) and status “Hors ligne” for plant details.
  - Light brightness sync is inert if the popup is closed or during user interaction, preventing conflicts.

```mermaid
flowchart TD
In["Sensor Value"] --> Valid{"Valid number?"}
Valid --> |No| Fallback["Show inactive / offline state"]
Valid --> |Yes| Process["Format + Color + Status"]
Process --> UI["Update LVGL"]
```

**Diagram sources**
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [tab5-sensors-domotique.yaml:233-248](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L233-L248)

**Section sources**
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [tab5-sensors-domotique.yaml:233-248](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L233-L248)

## Dependency Analysis
- YAML to C++ coupling:
  - tab5-sensors-domotique.yaml depends on helpers declared in tab5_custom.h and implemented in tab5_custom.cpp.
  - user_entities.yaml provides substitutions used throughout the sensor definitions.
- UI dependencies:
  - moisture_sensors.yaml defines fixed slots that receive dynamic content from sort_and_update_moisture_slots.
- External dependencies:
  - Home Assistant entities provide the actual sensor data; BLE discovery and availability are handled outside this firmware layer.

```mermaid
graph TB
YAML["tab5-sensors-domotique.yaml"] --> H["tab5_custom.h"]
YAML --> UE["user_entities.yaml"]
H --> CPP["tab5_custom.cpp"]
YAML --> UI["moisture_sensors.yaml"]
UE --> HA["Home Assistant Entities"]
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [moisture_sensors.yaml:30-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L30-L64)

**Section sources**
- [tab5-sensors-domotique.yaml:258-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L301)
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [moisture_sensors.yaml:30-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L30-L64)

## Performance Considerations
- Avoiding heavy operations in hot paths:
  - YAML comments explicitly discourage std::string usage in on_value lambdas; helpers use char buffers to reduce heap allocations.
- Efficient updates:
  - Shared handler for moisture sensors minimizes duplication and ensures consistent sorting.
  - Conditional updates (e.g., brightness sync only when current light matches) reduce unnecessary redraws.
- Memory constraints:
  - Bulk parsing functions demonstrate careful buffer sizing and stack usage to avoid OOM; similar patterns are followed in sensor updates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Symptom: Plant detail shows “Hors ligne”
  - Cause: Sensor value is NaN (unavailable)
  - Action: Verify HA entity availability; check BLE connectivity and battery of plant sensors
- Symptom: Temperature/humidity icon not updating
  - Cause: NaN or null value; helper guards against invalid inputs
  - Action: Confirm HA entity state; ensure on_value is triggered
- Symptom: Light brightness popup not reflecting changes
  - Cause: Popup closed or user dragging; sync is inert in these cases
  - Action: Open popup and ensure current_light_entity matches the source

**Section sources**
- [tab5_custom.cpp:1794-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1794-L1850)
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)

## Conclusion
The smart home sensor integration leverages Home Assistant for BLE plant sensor discovery and exposes rich environmental data to the Tab5 interface. YAML event handlers delegate to centralized C++ helpers for robust formatting, threshold-based status, and semantic color mapping. The dynamic entity registration system enables flexible mapping to HA entities, while fallback strategies ensure graceful handling of unavailable sensors. This architecture balances performance, maintainability, and user experience across temperature, humidity, and plant monitoring features.

[No sources needed since this section summarizes without analyzing specific files]