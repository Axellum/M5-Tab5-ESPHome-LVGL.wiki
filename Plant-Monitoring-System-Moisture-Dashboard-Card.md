# Moisture Dashboard Card

<cite>
**Referenced Files in This Document**
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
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
This document explains the moisture dashboard card that displays up to 5 BLE plant sensors in a compact, responsive layout. The card uses a dynamic 4-slot system so users always see the most critical plants first:
- Slot 0: driest sensor
- Slot 1: second driest sensor
- Slot 2: median-ranked sensor (labeled “Moy:”)
- Slot 3: wettest sensor

The sorting and UI updates are performed by `sort_and_update_moisture_slots()` whenever any of the five moisture sensors update. Visual indicators include plant icons, color-coded moisture levels, and text labels for pot identity or median status.

## Project Structure
The moisture dashboard is composed of:
- A YAML-defined LVGL card with four fixed slots (icons + value labels).
- A C++ function that sorts current sensor values and assigns them to slots.
- Sensor bindings that trigger the sort/update on each moisture reading.
- Color mapping functions that encode dry/optimal/wet states visually.

```mermaid
graph TB
HA["Home Assistant Sensors<br/>moisture_1..moisture_5"] --> Bind["YAML on_value anchor<br/>&moisture_on_value"]
Bind --> Sort["sort_and_update_moisture_slots()<br/>tab5_custom.cpp"]
Sort --> Slots["LVGL Slot Widgets<br/>icon_pot_sN / val_pot_sN"]
Sort --> Colors["get_humidity_color()<br/>dry=red, optimal=green, wet=blue"]
Slots --> Card["Moisture Card<br/>350x80px, 4 slots"]
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:261-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L281)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)

**Section sources**
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)
- [tab5-sensors-domotique.yaml:261-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L301)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

## Core Components
- Dynamic 4-slot card: defined in YAML as a row of four 90x80px widgets, each containing an icon label and a value label.
- Sorting logic: `sort_and_update_moisture_slots()` filters valid readings, sorts them ascending, selects representative indices (driest, second driest, median, wettest), and updates slot icons and labels.
- Color coding: `get_humidity_color()` maps moisture percentage to semantic colors: red for dry, green for optimal, blue for too wet; NaN returns inactive gray.
- Integration: Each moisture sensor triggers the same lambda via `&moisture_on_value`, which calls the sorting function and also refreshes the detail popup.

Key responsibilities:
- YAML defines static UI structure and binds sensor events.
- C++ performs data-driven decisions (sorting, selection, coloring).
- LVGL renders icons and labels based on updated properties.

**Section sources**
- [tab5_custom.h:424-433](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L433)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5-sensors-domotique.yaml:261-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L281)
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)

## Architecture Overview
The moisture dashboard follows a clear separation between configuration (YAML), logic (C++), and rendering (LVGL):

```mermaid
sequenceDiagram
participant S as "Sensor Entity"
participant Y as "YAML on_value"
participant F as "sort_and_update_moisture_slots()"
participant C as "get_humidity_color()"
participant L as "LVGL Labels"
S-->>Y : new moisture value
Y->>F : vals[5], icons[5], slots[4]
F->>F : filter valid, sort ascending
F->>F : select indices (driest, 2nd driest, median, wettest)
loop for each slot
F->>C : color = get_humidity_color(value)
C-->>F : color
F->>L : set icon text (plant icon)
F->>L : set label text ("Pot N" or "Moy : ")
F->>L : apply color to icon and dim color to label
end
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:261-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L281)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)

## Detailed Component Analysis

### 4-Slot Layout System
The card is a horizontal flex container with four equal-width slots. Each slot contains:
- An icon label showing a plant icon from a predefined set.
- A value label showing either “Pot N” (for specific pots) or “Moy:” (median slot).

Slot semantics:
- Slot 0: driest sensor
- Slot 1: second driest sensor
- Slot 2: median-ranked sensor labeled “Moy:”
- Slot 3: wettest sensor

The YAML defines these slots statically; their content is dynamically assigned by C++.

**Section sources**
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)

### Sorting and Assignment Logic
`sort_and_update_moisture_slots()`:
- Filters out invalid (NaN) values.
- Sorts valid values in ascending order (driest to wettest).
- Selects indices for display:
  - Driest: index 0
  - Second driest: index 1
  - Median: middle index with safeguards against duplicates
  - Wettest: last index
- Updates each slot’s icon and label accordingly.

Edge cases:
- Fewer than 4 valid sensors: empty slots are cleared and styled inactive.
- Duplicate indices avoided for median when necessary.

```mermaid
flowchart TD
Start(["Function Entry"]) --> Filter["Filter valid values (ignore NaN)"]
Filter --> Sort["Sort ascending (driest to wettest)"]
Sort --> Select{"Number of valid sensors"}
Select --> |>=4| Pick4["Pick indices: 0, 1, n/2, n-1<br/>Avoid duplicate median"]
Select --> |==3| Pick3["Pick indices: 0, 1, 1, 2"]
Select --> |==2| Pick2["Pick indices: 0, 0, 1, 1"]
Select --> |==1| Pick1["Pick indices: 0, 0, 0, 0"]
Pick4 --> UpdateSlots["Update icons and labels per slot"]
Pick3 --> UpdateSlots
Pick2 --> UpdateSlots
Pick1 --> UpdateSlots
UpdateSlots --> End(["Function Exit"])
```

**Diagram sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

**Section sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

### Visual Indicators
- Icons: Plant icons are chosen from a fixed array and assigned to slots based on the underlying sensor identity.
- Color coding:
  - Red: dry (low moisture)
  - Green: optimal range
  - Blue: too wet (high moisture)
  - Gray/inactive: unavailable (NaN)
- Text formatting:
  - Pot slots show “Pot N” where N is the sensor number.
  - Median slot shows “Moy:”.
  - Values are not shown directly in the dashboard slots; only identity and status are presented.

Color thresholds are implemented in `get_humidity_color()`.

**Section sources**
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5_custom.cpp:1773-1790](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1773-L1790)

### Responsive Design and Integration
- Card dimensions: 350x80px, optimized for compact dashboards.
- Layout: Flex row with even spacing ensures consistent slot sizing.
- Integration points:
  - Triggered by any moisture sensor update via YAML anchor.
  - Also updates the detail popup for comprehensive sensor metrics.

The design prioritizes clarity and quick scanning: critical plants appear first, with visual cues indicating urgency.

**Section sources**
- [moisture_sensors.yaml:14-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L27)
- [tab5-sensors-domotique.yaml:261-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L281)

## Dependency Analysis
The moisture dashboard depends on:
- YAML sensor definitions binding events to logic.
- C++ functions for sorting, color mapping, and LVGL updates.
- LVGL widget IDs for icons and labels.

```mermaid
graph LR
YAML["YAML Sensors & Events"] --> Lambda["Lambda on_value"]
Lambda --> SortFunc["sort_and_update_moisture_slots()"]
SortFunc --> ColorFunc["get_humidity_color()"]
SortFunc --> LVGL["LVGL Slot Widgets"]
ColorFunc --> LVGL
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:261-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L281)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)

**Section sources**
- [tab5-sensors-domotique.yaml:261-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L301)
- [tab5_custom.h:424-433](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L433)

## Performance Considerations
- Sorting algorithm: Bubble sort over at most 5 elements is efficient and simple.
- Memory usage: Avoids heavy allocations; uses small buffers and stack-based parsing patterns elsewhere in the codebase.
- UI updates: Only relevant slots are refreshed, minimizing redraw overhead.
- Color computation: Direct mapping without complex calculations.

These choices ensure responsiveness on constrained hardware while maintaining clarity.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty slots: Occurs when fewer than 4 valid sensors are available; handled by clearing labels and styling inactive.
- Incorrect colors: Verify moisture values are within expected ranges; NaN results in inactive gray.
- Icon mismatch: Ensure icons array aligns with sensor order in the lambda.
- No updates: Confirm YAML anchor is bound to all five sensors and triggers the sorting function.

Validation steps:
- Check sensor states in Home Assistant.
- Inspect LVGL widget IDs match those passed to the sorting function.
- Validate color thresholds in `get_humidity_color()`.

**Section sources**
- [tab5_custom.cpp:1719-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1719-L1791)
- [tab5-sensors-domotique.yaml:261-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L261-L281)

## Conclusion
The moisture dashboard card provides a concise, dynamic view of up to 5 BLE plant sensors, prioritizing critical plants through intelligent sorting and clear visual indicators. Its design balances simplicity and functionality, ensuring users can quickly assess plant health and take appropriate action. The separation of concerns between YAML configuration, C++ logic, and LVGL rendering promotes maintainability and scalability.

[No sources needed since this section summarizes without analyzing specific files]