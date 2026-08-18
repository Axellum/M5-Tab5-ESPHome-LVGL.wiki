# Plant Monitoring Popup

<cite>
**Referenced Files in This Document**
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [pot_detail_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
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
10. [Appendices](#appendices)

## Introduction
This document explains the plant monitoring popup system that visualizes up to five BLE soil moisture sensors. It covers:
- Dynamic dashboard sorting by moisture level across four slots (driest, second driest, median-ranked sensor labeled “Moy:”, wettest).
- Color-coded moisture indicators and watering status thresholds.
- The detailed popup showing per-sensor metrics: battery, soil moisture, fertility (EC), light (lux), temperature, and offline state.
- Data refresh mechanisms driven by Home Assistant push events.
- Guidance on sensor placement, calibration considerations, and troubleshooting BLE connectivity issues.

The system is designed so that the device never polls; it reacts to data pushed from Home Assistant via ESPHome services.

**Section sources**
- [screens.md:107-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L119)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

## Project Structure
The plant monitoring UI is composed of:
- A compact dashboard card with four dynamic slots for quick overview.
- A full-screen popup with five fixed cards, one per sensor, showing detailed metrics.
- C++ logic that sorts, colors, and updates widgets based on incoming values.
- YAML wiring that binds Home Assistant entities to UI update functions.

```mermaid
graph TB
subgraph "UI"
MS["moisture_sensors.yaml<br/>4 dynamic slots"]
PP["pots_popup.yaml<br/>5 fixed cards"]
PDC["pot_detail_card.yaml<br/>per-sensor metrics"]
end
subgraph "Logic"
TCH["tab5_custom.cpp<br/>sort_and_update_moisture_slots()<br/>update_pots_popup_moisture_ui()<br/>update_pot_metric_ui()"]
TCM["tab5_custom.h<br/>MoistureSlotUI / PotDetailUI<br/>PotMetric enum"]
end
subgraph "Data"
HA["Home Assistant<br/>push via ESPHome services"]
YML["tab5-sensors-domotique.yaml<br/>on_value -> update_*"]
end
HA --> YML
YML --> TCH
TCH --> MS
TCH --> PP
PP --> PDC
```

**Diagram sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pots_popup.yaml:1-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L1-L46)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)

**Section sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pots_popup.yaml:1-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L1-L46)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)

## Core Components
- Dashboard moisture card: displays a dynamic subset of up to five sensors sorted by moisture level into four slots.
- Detail popup: shows all five sensors with consistent mapping (card N = sensor N), including moisture %, status, EC, lux, temperature, and battery.
- Sorting and coloring: implemented in C++ to ensure consistent UX and performance.
- Data binding: YAML triggers call C++ update functions whenever any sensor value changes.

Key responsibilities:
- sort_and_update_moisture_slots(): selects and paints the driest, second driest, median-ranked, and wettest sensors into the four dashboard slots.
- update_pots_popup_moisture_ui(): updates each popup card’s icon color, moisture %, and watering status.
- update_pot_metric_ui(): formats and colors secondary metrics (EC, lux, temperature, battery).

**Section sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [screens.md:107-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L119)

## Architecture Overview
The system follows a push-only architecture: Home Assistant detects sensor changes and pushes updates to the device via ESPHome services. The device then calls C++ helpers to update LVGL widgets.

```mermaid
sequenceDiagram
participant S as "BLE Sensor"
participant HA as "Home Assistant"
participant E as "ESPHome Device"
participant L as "LVGL UI"
S-->>HA : Moisture/EC/Lux/Temp/Battery
HA->>E : api service call (on_value)
E->>E : sort_and_update_moisture_slots()
E->>L : Update 4 dashboard slots
E->>E : update_pots_popup_moisture_ui()
E->>L : Update popup cards (icon, %, status)
E->>E : update_pot_metric_ui()
E->>L : Update EC/lux/temp/battery labels
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

**Section sources**
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

## Detailed Component Analysis

### Dashboard: Dynamic Moisture Slots
- Four slots are filled dynamically from up to five sensors:
  - Slot 0: driest
  - Slot 1: second driest
  - Slot 2: median-ranked sensor (labeled “Moy:”)
  - Slot 3: wettest
- Mapping is by rank, not by fixed sensor identity; which physical pot appears where changes over time as moisture levels shift.
- Each slot shows the sensor’s icon and a moisture-level color derived from get_humidity_color().

```mermaid
flowchart TD
Start(["Values[5] received"]) --> Valid["Collect non-NaN entries"]
Valid --> Sort["Sort ascending by moisture"]
Sort --> Select{"n_valid >= 4?"}
Select --> |Yes| Pick["Pick indices: 0, 1, n/2, n-1<br/>avoid duplicates"]
Select --> |No| Fallback["Use minimal selection rules"]
Pick --> Paint["Paint icons + labels<br/>color by humidity"]
Fallback --> Paint
Paint --> End(["Slots updated"])
```

**Diagram sources**
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)

**Section sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [tab5_custom.cpp:1709-1791](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1791)
- [screens.md:107-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L119)

### Popup: Fixed Per-Sensor Cards
- Five fixed cards map directly to sensors moisture_1..moisture_5.
- Each card shows:
  - Icon colored by moisture level
  - Large moisture % label
  - Watering status: OK, Bientôt sec (≤ 20%), À arroser ! (≤ 14%), or Hors ligne (unavailable)
  - Secondary metrics: EC (µS/cm), lux (lx), temperature (°C), battery (%)
- Values are pushed continuously via update_pot_metric_ui for non-moisture metrics and update_pots_popup_moisture_ui for moisture/status.

```mermaid
classDiagram
class PotDetailUI {
+lv_obj_t* icon_lbl
+lv_obj_t* moist_lbl
+lv_obj_t* status_lbl
}
class PotMetric {
<<enum>>
CONDUCTIVITY
ILLUMINANCE
TEMPERATURE
BATTERY
}
class tab5_custom_cpp {
+update_pots_popup_moisture_ui(values, cards)
+update_pot_metric_ui(label, x, metric)
}
tab5_custom_cpp --> PotDetailUI : "updates"
tab5_custom_cpp --> PotMetric : "formats"
```

**Diagram sources**
- [tab5_custom.h:439-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L439-L454)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

**Section sources**
- [pots_popup.yaml:1-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L1-L46)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

### Color Coding and Thresholds
- Moisture color scale:
  - ≤ 14%: alert red
  - ≥ 80%: wet blue
  - Intermediate ranges use gradients
- Status thresholds aligned with color scale:
  - ≤ 14%: “À arroser !” (red)
  - ≤ 20%: “Bientôt sec” (amber)
  - > 20%: “OK” (green)
- Temperature uses a gradient function; battery uses a tiered color scale.

```mermaid
flowchart TD
V["Moisture %"] --> Check{"<= 14%?"}
Check --> |Yes| Red["Alert red<br/>Status: À arroser !"]
Check --> |No| Check2{"<= 20%?"}
Check2 --> |Yes| Amber["Amber<br/>Status: Bientôt sec"]
Check2 --> |No| Green["Green<br/>Status: OK"]
```

**Diagram sources**
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5_custom.cpp:1805-1837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1837)

**Section sources**
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [tab5_custom.cpp:1805-1837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1837)

### Data Refresh and Binding
- Any change in moisture_1..moisture_5 triggers:
  - sort_and_update_moisture_slots() for dashboard slots
  - update_pots_popup_moisture_ui() for popup cards
- Secondary metrics (EC, lux, temp, battery) trigger update_pot_metric_ui() independently.
- All bindings are defined in YAML and call C++ helpers; no direct LVGL calls in YAML.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Y as "YAML on_value"
participant C as "C++ Logic"
participant U as "LVGL UI"
HA-->>Y : moisture_N value
Y->>C : sort_and_update_moisture_slots()
C->>U : Update 4 dashboard slots
Y->>C : update_pots_popup_moisture_ui()
C->>U : Update popup icons, %, status
HA-->>Y : EC/lux/temp/bat value
Y->>C : update_pot_metric_ui()
C->>U : Update metric labels
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

**Section sources**
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

## Dependency Analysis
- UI components depend on C++ helpers for all widget updates.
- YAML event handlers bind Home Assistant entities to C++ functions.
- Color and threshold logic is centralized in C++ to ensure consistency across dashboard and popup.

```mermaid
graph LR
YML["tab5-sensors-domotique.yaml"] --> CPP["tab5_custom.cpp"]
CPP --> UI1["moisture_sensors.yaml"]
CPP --> UI2["pots_popup.yaml"]
UI2 --> UI3["pot_detail_card.yaml"]
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pots_popup.yaml:1-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L1-L46)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)

**Section sources**
- [tab5-sensors-domotique.yaml:321-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L321-L409)
- [tab5_custom.cpp:1709-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1709-L1866)

## Performance Considerations
- Sorting algorithm: bubble sort on at most five elements; negligible cost.
- Avoids heavy allocations in hot paths; uses small stack buffers for formatting.
- Push-only design minimizes CPU/network usage when nothing changes.
- Color computations are simple branching and arithmetic.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions related to BLE sensors and display behavior:

- Missing or stale plant data while device is online:
  - Cause: push automations gated by a shared helper flag may be disabled.
  - Fix: re-enable the helper and guard automation; manually trigger the push once.

- Black screen after software reboot:
  - Cause: display reset timing through an I2C expander requires a settle delay.
  - Fix: ensure boot delay before display reset sequence; do not remove documented delays.

- OTA causing black screen and network absence:
  - Cause: Wi-Fi co-processor link not restored after software reboot.
  - Fix: perform a full power cycle (power off and unplug USB-C for ~15 seconds).

- Touch not responding:
  - Cause: Home Assistant rejecting service calls.
  - Fix: enable “Allow service calls” in the ESPHome integration options.

- Frequent reboots when Home Assistant is unreachable:
  - Cause: API reboot timeout too short relative to HA startup time.
  - Fix: increase reboot timeout to avoid cycles during outages.

- BLE connectivity specifics:
  - Ensure sensors are powered and within range.
  - Verify Home Assistant has discovered and integrated the BLE sensors.
  - Confirm push automations are firing and reaching the device.

**Section sources**
- [troubleshooting.md:13-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L19)
- [troubleshooting.md:23-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L29)
- [troubleshooting.md:43-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L49)
- [troubleshooting.md:83-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L89)
- [troubleshooting.md:93-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L109)

## Conclusion
The plant monitoring popup system provides a clear, responsive view of up to five BLE soil moisture sensors. The dashboard highlights the most critical plants using dynamic sorting, while the popup offers detailed per-sensor insights including battery, EC, light, temperature, and moisture status. The push-only architecture ensures efficient operation, and centralized color/threshold logic maintains consistency across views. Proper sensor placement and calibration, along with attention to Home Assistant push flows and known device behaviors, will keep the system reliable.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Sensor Placement and Calibration Guidance
- Place sensors in soil near root zones but avoid direct contact with fertilizer or water streams to reduce noise.
- For accurate readings, ensure good soil contact and avoid air gaps around the probe.
- If readings drift, recalibrate by comparing against manual measurements and adjusting sensor offsets in Home Assistant if supported by your integration.
- Keep sensors away from metal objects and strong electromagnetic interference.

[No sources needed since this section provides general guidance]

### Historical Data Trends
- The current implementation focuses on real-time visualization and does not store historical trends locally.
- Use Home Assistant’s history and long-term storage to track trends over time.
- Configure appropriate retention policies and recording filters for sensor entities to manage storage efficiently.

[No sources needed since this section provides general guidance]