# Plant Monitoring System

<cite>
**Referenced Files in This Document**
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [pot_detail_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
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
This document explains the plant monitoring system implemented on the Tab5 device, focusing on BLE soil moisture sensors and their visualization. The system displays up to five BLE plant sensors on a dashboard card with dynamic sorting by moisture level and color-coded indicators (red for dry, green for optimal, blue for too wet). A long-press opens a detail popup with five fixed glass cards per sensor showing moisture percentage, watering status, fertility (EC µS/cm), light levels (lx), temperature, and battery status. Data flows from Home Assistant into the device via a push-only architecture; the firmware reacts to updates and refreshes UI elements without polling.

## Project Structure
The plant monitoring feature spans UI components, ESPHome sensor wiring, and C++ logic:
- UI components define the layout for the moisture card and the detail popup.
- ESPHome YAML wires BLE-derived entities to LVGL labels through lambdas.
- C++ implements sorting, color mapping, and metric formatting.

```mermaid
graph TB
subgraph "UI"
MS["moisture_sensors.yaml"]
PP["pots_popup.yaml"]
PDC["pot_detail_card.yaml"]
end
subgraph "ESPHome Sensors"
SD["tab5-sensors-domotique.yaml"]
end
subgraph "Firmware Logic"
TC["tab5_custom.cpp"]
end
MS --> TC
PP --> PDC
SD --> TC
SD --> MS
SD --> PP
```

**Diagram sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

**Section sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

## Core Components
- Moisture dashboard card: four slots dynamically filled by sensor rank (driest, second driest, median-ranked sensor labeled “Moy:”, wettest). Icons and values are updated whenever any moisture entity changes.
- Detail popup: five fixed glass cards (one per sensor) opened by long press, each showing moisture %, watering status, EC, lux, temperature, and battery.
- Sensor wiring: ESPHome platform: homeassistant entries for moisture_1..5 and per-metric entities (ec, lux, temp, bat) trigger lambdas that call C++ update functions.
- Color and thresholds: humidity color gradient maps dry/optimal/wet ranges; watering status thresholds align with the same red zone used for alerts.

Key responsibilities:
- Dynamic sorting and slot assignment: sort_and_update_moisture_slots()
- Popup moisture/status update: update_pots_popup_moisture_ui()
- Metric formatting and coloring: update_pot_metric_ui(), get_humidity_color(), get_temperature_color(), get_battery_color()

**Section sources**
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)

## Architecture Overview
The system uses a push-only data flow: Home Assistant detects state changes and pushes them to the device via ESPHome services. The firmware is reactive and updates LVGL widgets directly.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome (tab5-sensors-domotique.yaml)"
participant FW as "C++ (tab5_custom.cpp)"
participant UI as "LVGL UI"
HA->>ESP : State change on moisture_N or pot_N_*
ESP->>FW : Lambda calls sort_and_update_moisture_slots / update_pot_metric_ui
FW->>UI : Update icons, labels, colors (dashboard slots + popup cards)
Note over HA,UI : No polling from device; one-directional push
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

## Detailed Component Analysis

### Dashboard Moisture Card
- Displays four slots filled by ranking available sensors by moisture value.
- Slot mapping:
  - Slot 0: driest sensor
  - Slot 1: second driest
  - Slot 2: median-ranked sensor (labeled “Moy:”)
  - Slot 3: wettest sensor
- Each slot shows the sensor’s icon and its physical pot number (or “Moy:” for median). Colors reflect moisture level using get_humidity_color().

```mermaid
flowchart TD
Start(["Any moisture_N update"]) --> Collect["Collect values[5] from moisture_1..5"]
Collect --> Filter{"Valid values?"}
Filter --> |Yes| Sort["Sort ascending (bubble sort)"]
Sort --> Select["Select indices: 0, 1, n/2, n-1<br/>avoid duplicates"]
Select --> UpdateSlots["Update 4 LVGL slots:<br/>icon, label, color"]
Filter --> |No| Empty["Clear slots / inactive style"]
UpdateSlots --> End(["Done"])
Empty --> End
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

**Section sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

### Detail Popup (Long Press)
- Triggered by long press on the moisture card area.
- Shows five fixed glass cards (card N corresponds to sensor moisture_N), each displaying:
  - Pot name and plant icon colored by moisture level
  - Soil moisture % and watering status: OK (green), Bientôt sec (≤20%, amber), À arroser ! (≤14%, red), Hors ligne (unavailable)
  - Four metrics: Fertility (EC µS/cm), Light (lx), Temperature (°C), Battery (%)
- Values are pushed continuously via lambdas calling update_pots_popup_moisture_ui() and update_pot_metric_ui().

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL"
participant ESP as "ESPHome"
participant FW as "C++"
User->>UI : Long press moisture card
UI-->>User : Show pots_detail_popup (5 fixed cards)
loop On each sensor update
ESP->>FW : update_pots_popup_moisture_ui(values[5], cards[5])
FW->>UI : Set icon color, moisture %, status text/color
ESP->>FW : update_pot_metric_ui(label, value, metric)
FW->>UI : Format and color EC/lux/temp/battery
end
```

**Diagram sources**
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5-sensors-domotique.yaml:303-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L303-L410)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

**Section sources**
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5-sensors-domotique.yaml:303-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L303-L410)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

### Color Coding and Thresholds
- Humidity color gradient:
  - ≤14%: ALERT_RED (dry)
  - 14–22%: yellow-green transition
  - 22–30%: cyan-blue transition
  - ≥30%: blue range toward wet
  - ≥80%: HUMIDITY_WET (too wet)
- Watering status thresholds aligned with humidity color:
  - ≤14%: “À arroser !” (red)
  - ≤20%: “Bientôt sec” (amber)
  - >20%: “OK” (green)
- Temperature and battery use dedicated color helpers for visual cues.

```mermaid
flowchart TD
V["Moisture value v"] --> CheckDry{"v <= 14?"}
CheckDry --> |Yes| Red["ALERT_RED"]
CheckDry --> |No| CheckWet{"v >= 80?"}
CheckWet --> |Yes| Wet["HUMIDITY_WET"]
CheckWet --> |No| Mid["Gradient between 14..30 and 30..80"]
Mid --> Blue["Blue tones (optimal -> wet)"]
```

**Diagram sources**
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5_custom.cpp:1825-1835](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1825-L1835)

**Section sources**
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5_custom.cpp:1825-1835](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1825-L1835)

### Data Refresh Mechanisms
- Every time any moisture_N entity updates, a shared lambda collects all five moisture values, sorts them, and updates both the dashboard slots and the popup cards.
- Per-metric entities (ec, lux, temp, bat) call update_pot_metric_ui() to format and color individual labels.
- The device never polls; it reacts to pushes from Home Assistant.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome"
participant FW as "C++"
participant UI as "LVGL"
HA->>ESP : moisture_N state change
ESP->>FW : sort_and_update_moisture_slots(vals, icons, slots)
FW->>UI : Update dashboard slots (icons, labels, colors)
FW->>UI : Update popup cards (moisture %, status)
HA->>ESP : pot_N_ec/lux/temp/bat state change
ESP->>FW : update_pot_metric_ui(label, value, metric)
FW->>UI : Format and color metric label
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5-sensors-domotique.yaml:303-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L303-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

**Section sources**
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5-sensors-domotique.yaml:303-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L303-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

### Entity Mapping and Template Sensors
- Entities:
  - moisture_1..5 map to ${entity_plante_N}
  - pot_N_ec, pot_N_lux, pot_N_temp, pot_N_bat map to derived or raw BLE-backed entities for each sensor
- Template sensors:
  - Example template usage demonstrates pre-processing on the Home Assistant side to keep firmware simple and within constraints (e.g., short strings, avoiding large payloads).
  - While this example focuses on weather, the same pattern applies to plant-related templates if needed.

**Section sources**
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)

### Alerting and Health Monitoring
- Low battery:
  - Battery values are formatted and colored via get_battery_color(); low thresholds highlight warnings/errors.
- Abnormal readings:
  - Unavailable or NaN values display “--” and inactive styling; popup status shows “Hors ligne”.
- Alerts pipeline:
  - Home Assistant maintains an alert queue and dismissal mechanism; the device can request dismissal events and update UI accordingly.
  - Unavailable count template helps surface broader connectivity issues.

**Section sources**
- [tab5_custom.cpp:1797-1803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1797-L1803)
- [tab5_custom.cpp:1841-1845](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1841-L1845)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_alerts.yaml:100-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L100-L118)

## Dependency Analysis
The plant monitoring feature depends on coordinated layers:
- UI definitions (YAML) declare widget IDs and layout.
- ESPHome sensor definitions bind Home Assistant entities to lambdas that invoke C++ functions.
- C++ provides deterministic sorting, formatting, and color logic.

```mermaid
graph LR
UI_MS["moisture_sensors.yaml"] --> FW_TC["tab5_custom.cpp"]
UI_PP["pots_popup.yaml"] --> UI_PDC["pot_detail_card.yaml"]
ESP_SD["tab5-sensors-domotique.yaml"] --> FW_TC
ESP_SD --> UI_MS
ESP_SD --> UI_PP
FW_TC --> UI_MS
FW_TC --> UI_PP
```

**Diagram sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

**Section sources**
- [tab5-sensors-domotique.yaml:250-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L250-L410)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

## Performance Considerations
- Sorting algorithm: bubble sort over at most five elements is negligible in CPU cost.
- Push-only architecture avoids polling, minimizing Wi-Fi radio wake-ups and CPU usage when nothing changes.
- Formatting and color calculations are lightweight operations executed only on state changes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing or stale data:
  - If moisture values show “--” or popup status reads “Hors ligne,” check Home Assistant entity availability and push automations.
- Incorrect sorting or duplicate slots:
  - Ensure all five moisture entities exist and report numeric values; invalid/NaN values are filtered out during sorting.
- Battery warnings:
  - Low battery thresholds are visually indicated; verify sensor battery entity updates and consider replacing batteries.
- Alert dismissal:
  - Use the provided scripts to dismiss alerts and re-trigger the screen update automation.

**Section sources**
- [tab5_custom.cpp:1841-1845](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1841-L1845)
- [tab5_custom.cpp:1825-1835](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1825-L1835)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)

## Conclusion
The plant monitoring system integrates BLE-derived moisture and environmental data into a clear, responsive UI. Dynamic sorting highlights the driest and wettest plants, while the detail popup provides comprehensive per-sensor insights. The push-only architecture ensures efficient operation, and robust color coding and thresholds aid quick interpretation. For reliable communication in embedded environments, ensure consistent Home Assistant pushes, handle unavailable states gracefully, and leverage template processing to keep firmware lightweight.

[No sources needed since this section summarizes without analyzing specific files]