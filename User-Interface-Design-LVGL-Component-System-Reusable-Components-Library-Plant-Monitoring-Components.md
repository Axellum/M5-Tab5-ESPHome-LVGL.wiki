# Plant Monitoring Components

<cite>
**Referenced Files in This Document**
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [pot_detail_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the plant monitoring components that visualize up to five BLE soil moisture sensors on the Tab5 device. It covers:
- The dashboard’s dynamic moisture slots (most dry, second driest, median, most wet).
- The plant details popup with fixed cards per sensor showing moisture, watering status, and metrics like fertility (EC), light (lux), temperature, and battery.
- How Home Assistant entities drive updates via ESPHome lambdas into C++ helpers that update LVGL widgets.
- Color-coded indicators and thresholds for moisture levels and battery.
- Configuration points for entity IDs and metric updates.

Note: BLE scanning configuration is not defined in this repository; the device consumes state from Home Assistant entities.

## Project Structure
The plant UI is composed of three YAML components plus a central logic file:
- Dashboard slot card: displays four dynamically sorted moisture slots.
- Detail card template: renders one pot’s name/icon, moisture %, status, and four metrics.
- Popup container: opens a near-fullscreen modal with five fixed detail cards.
- Sensor integration: maps Home Assistant entities to LVGL updates through lambdas calling C++ functions.

```mermaid
graph TB
subgraph "UI Components"
MS["moisture_sensors.yaml"]
PDC["pot_detail_card.yaml"]
PP["pots_popup.yaml"]
end
subgraph "Integration"
SD["tab5-sensors-domotique.yaml"]
TC["tab5_custom.cpp/.h"]
end
MS --> TC
PP --> PDC
SD --> TC
SD --> MS
SD --> PP
```

**Diagram sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [tab5-sensors-domotique.yaml:258-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L410)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)

**Section sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [tab5-sensors-domotique.yaml:258-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L410)

## Core Components
- Moisture slots (dashboard): Four slots are filled by sorting all available moisture values and mapping them to positions: driest, second driest, median, wettest. The mapping is rank-based, so which physical pot appears where changes as moisture evolves.
- Pot detail card: A reusable template that shows pot name/icon, large moisture value, watering status, and four metric rows (fertility EC, light lux, temperature °C, battery %).
- Pots popup: A modal with five fixed cards, one per sensor index (card N corresponds to moisture_N). Values are pushed continuously; no re-sorting inside the popup.

Key behaviors:
- Dynamic sorting only applies to the dashboard slots.
- The popup uses fixed ordering by sensor index.
- All visual updates go through C++ helpers to keep LVGL calls centralized.

**Section sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)

## Architecture Overview
Data flow is push-only from Home Assistant to the device:
- Each moisture sensor entity triggers an on_value lambda that:
  - Reads all five moisture states.
  - Sorts and updates the four dashboard slots.
  - Updates the five fixed detail cards’ moisture and status.
- Additional metric entities (EC, lux, temp, bat) call a unified helper to format and colorize each metric row.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ES as "ESPHome Sensors"
participant Y as "YAML Lambdas"
participant C as "C++ Helpers"
participant LV as "LVGL Widgets"
HA->>ES : State change (moisture_N)
ES-->>Y : on_value callback
Y->>C : sort_and_update_moisture_slots(values, icons, slots)
C-->>LV : Update 4 dashboard slots
Y->>C : update_pots_popup_moisture_ui(values, cards)
C-->>LV : Update 5 popup cards (moisture + status)
HA->>ES : Metric update (potN_ec/lux/temp/bat)
ES-->>Y : on_value callback
Y->>C : update_pot_metric_ui(label, x, metric)
C-->>LV : Format + colorize metric label
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:258-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L281)
- [tab5-sensors-domotique.yaml:306-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L306-L410)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

## Detailed Component Analysis

### Moisture Slots (Dashboard)
- Purpose: Show a quick overview of the five sensors using four ranked slots.
- Sorting: Filters out NaN values, sorts ascending, then selects indices for driest, second driest, median, and wettest. Median selection avoids overlap with adjacent slots when possible.
- Display: Each slot gets the sensor’s icon and a label “Pot N” or “Moy:” for the median slot. Colors come from the humidity color function.

```mermaid
flowchart TD
Start(["on_value for any moisture_N"]) --> Gather["Read all 5 moisture values"]
Gather --> Filter{"Valid values?"}
Filter --> |No| ClearSlots["Clear slots / set inactive"]
Filter --> |Yes| Sort["Sort valid values ascending"]
Sort --> Select["Select indices: min, 2nd min, median, max"]
Select --> Update["Update icon + label + color per slot"]
Update --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

**Section sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)

### Pot Detail Card Template
- Purpose: Reusable card for one sensor, used five times in the popup.
- Fields:
  - Name and icon (icon colored by moisture level).
  - Large moisture percentage and status text.
  - Metrics: Fertility (EC µS/cm), Light (lx), Temperature (°C), Battery (%).
- Updates:
  - Moisture and status updated via the shared moisture handler.
  - Each metric updated via its own entity’s on_value calling a unified formatter.

**Section sources**
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:306-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L306-L410)

### Pots Popup
- Purpose: Near-fullscreen modal with five fixed cards, one per sensor index.
- Behavior:
  - Fixed order: card N = sensor moisture_N.
  - Continuous updates: moisture/status and metrics are pushed without reopening the popup.
  - Triggered by long press on the moisture area.

**Section sources**
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [screens.md:107-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L119)

### Data Flow and Thresholds
- Moisture thresholds and statuses:
  - ≤ 14%: “À arroser !” (red).
  - ≤ 20%: “Bientôt sec” (amber).
  - > 20%: “OK” (green).
  - NaN: “Hors ligne” (inactive).
- Color coding:
  - Moisture colors derived from a gradient function; red zone aligns with ≤ 14%.
  - Temperature uses a gradient helper.
  - Battery uses a threshold-based color helper.

```mermaid
flowchart TD
M["Moisture value"] --> Check{"Is NaN?"}
Check --> |Yes| Offline["Status: Hors ligne<br/>Color: inactive"]
Check --> |No| Color["Compute color from humidity scale"]
Color --> Thresh{"Value <= 14%?"}
Thresh --> |Yes| Water["Status: À arroser !<br/>Color: error"]
Thresh --> |No| T20{"Value <= 20%?"}
T20 --> |Yes| Soon["Status: Bientôt sec<br/>Color: warning"]
T20 --> |No| Ok["Status: OK<br/>Color: success"]
```

**Diagram sources**
- [tab5_custom.cpp:1805-1837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1837)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)

**Section sources**
- [tab5_custom.cpp:1805-1837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1837)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)

### Metric Formatting and Coloring
- Conductivity (EC): formatted with unit µS/cm.
- Illuminance (lux): formatted with unit lx.
- Temperature: formatted with °C and colored by temperature gradient.
- Battery: formatted with % and colored by battery helper.

**Section sources**
- [tab5_custom.cpp:1839-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1839-L1866)
- [tab5_custom.h:435-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L435-L454)

## Dependency Analysis
- YAML sensor definitions bind Home Assistant entities to lambdas that call C++ helpers.
- C++ helpers encapsulate LVGL updates, ensuring a single source of truth for formatting, coloring, and thresholds.
- The header defines structures and function signatures used across components.

```mermaid
graph LR
E1["moisture_1..5 entities"] --> L1["on_value lambdas"]
L1 --> H1["sort_and_update_moisture_slots()"]
L1 --> H2["update_pots_popup_moisture_ui()"]
M1["pot*_ec/lux/temp/bat entities"] --> L2["on_value lambdas"]
L2 --> H3["update_pot_metric_ui()"]
H1 --> LV["LVGL labels/icons"]
H2 --> LV
H3 --> LV
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:258-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L410)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

**Section sources**
- [tab5-sensors-domotique.yaml:258-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L410)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

## Performance Considerations
- Push-only architecture: The device never polls; it reacts to state changes from Home Assistant, minimizing CPU and network usage.
- Efficient sorting: Bubble sort over at most five elements is negligible.
- Centralized LVGL updates: Reduces duplication and risk of inconsistent UI state.
- Safe guards: Null checks prevent crashes if LVGL is not yet initialized.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No data shown:
  - Verify Home Assistant entities exist and are publishing values.
  - Ensure the on_value lambdas are wired to the correct entity IDs.
- Incorrect sorting or missing slots:
  - Confirm all five moisture entities have valid numeric states; NaN values are filtered out.
- Wrong status or colors:
  - Check thresholds: ≤ 14% triggers “À arroser !”, ≤ 20% triggers “Bientôt sec”.
  - Temperature and battery use dedicated color helpers; ensure values are within expected ranges.
- Popup not updating:
  - The popup uses fixed cards; confirm that metric entities for each pot are pushing updates.

**Section sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)
- [tab5-sensors-domotique.yaml:258-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L258-L410)

## Conclusion
The plant monitoring system integrates BLE-derived moisture data via Home Assistant entities into a responsive, color-coded UI. The dashboard highlights the most critical plants through dynamic ranking, while the popup provides detailed per-sensor insights including moisture, status, and key environmental metrics. All presentation logic is centralized in C++ helpers, ensuring consistency, performance, and maintainability.

[No sources needed since this section summarizes without analyzing specific files]