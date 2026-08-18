# Plant Monitoring Integration

<cite>
**Referenced Files in This Document**
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [pot_detail_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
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
This document explains how plant monitoring is implemented using BLE soil moisture sensors integrated with Home Assistant and displayed on the Tab5 device. It covers sensor discovery and pairing via Home Assistant, data collection from BLE probes, automatic updates to the device interface, sorting and visualization of moisture levels, threshold-based watering alerts, and detailed pot cards with additional metrics (EC conductivity, illuminance, temperature, battery). It also includes guidance for sensor placement, calibration considerations, maintenance schedules, troubleshooting connectivity and accuracy issues, and optimizing battery life for wireless sensors.

## Project Structure
The plant monitoring feature spans UI components, ESPHome entity definitions, C++ logic, and Home Assistant configuration:
- UI components define the dashboard slots and detail popups for plants.
- ESPHome entities subscribe to Home Assistant states and trigger UI updates.
- C++ functions implement sorting, color mapping, thresholds, and metric rendering.
- Home Assistant maps BLE sensor entities to stable names used by the firmware.

```mermaid
graph TB
subgraph "Home Assistant"
HA["BLE Moisture Sensors<br/>+ EC / Lux / Temp / Battery"]
Entities["Entity Mapping<br/>(user_entities.yaml)"]
end
subgraph "ESPHome Device"
Sensors["tab5-sensors-domotique.yaml<br/>on_value handlers"]
Logic["tab5_custom.cpp/.h<br/>sort_and_update_moisture_slots()<br/>update_pots_popup_moisture_ui()<br/>update_pot_metric_ui()"]
UI["LVGL UI<br/>moisture_sensors.yaml<br/>pots_popup.yaml<br/>pot_detail_card.yaml"]
end
HA --> Entities --> Sensors --> Logic --> UI
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)

**Section sources**
- [architecture.md:66-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L66-L95)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

## Core Components
- Dashboard moisture card: four dynamic slots that show the driest, second-driest, median-ranked, and wettest sensors at any time. The mapping changes as values change.
- Plant details popup: five fixed cards (one per sensor), each showing moisture percentage, status, and secondary metrics (EC, lux, temperature, battery).
- Data pipeline: Home Assistant pushes state changes to ESPHome; on_value handlers call C++ functions to update LVGL widgets.

Key responsibilities:
- Sorting and slot assignment: implemented in C++ and invoked on every moisture update.
- Thresholds and status: “OK”, “Bientôt sec” (soon dry), “À arroser !” (water now), or “Hors ligne” (offline).
- Color coding: humidity-driven colors for icons and values; temperature and battery use dedicated scales.

**Section sources**
- [screens.md:107-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L123)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.cpp:1805-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1850)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)

## Architecture Overview
The system follows a push-only architecture: the device never polls; Home Assistant detects changes and pushes them to the device via ESPHome API services. On the device, YAML on_value handlers invoke C++ functions that update LVGL widgets safely.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome on_device"
participant Y as "YAML on_value"
participant C as "C++ UI helpers"
participant LV as "LVGL UI"
HA->>ESP : Push state change (moisture_1..5, pot*_ec/lux/temp/bat)
ESP->>Y : Trigger on_value handler
Y->>C : sort_and_update_moisture_slots() / update_pots_popup_moisture_ui() / update_pot_metric_ui()
C->>LV : Update labels, icons, colors, status text
LV-->>User : Dashboard slots + detail popup updated
```

**Diagram sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)

## Detailed Component Analysis

### Sensor Discovery, Pairing, and Entity Mapping
- BLE sensors are managed by Home Assistant. The device only consumes stable entity IDs mapped in user configuration.
- Each plant has moisture plus optional EC, illuminance, temperature, and battery entities. These are referenced by the firmware through variables resolved at compile time.

Operational notes:
- Ensure BLE devices are paired and reporting in Home Assistant before enabling the Tab5 integration.
- If a sensor becomes unavailable, its value will be NaN; the UI shows offline status and dimmed indicators.

**Section sources**
- [user_entities.yaml:35-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L35-L62)
- [tab5-sensors-domotique.yaml:283-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L283-L409)
- [tab5_custom.cpp:1839-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1839-L1850)

### Dashboard: Dynamic Slot Sorting
- Four slots display a ranked subset of up to five sensors: driest, second-driest, median-ranked (labeled “Moy:”), and wettest.
- The function collects current values, sorts them, and assigns icons/values to the four LVGL targets.

Behavior highlights:
- No fixed mapping between physical sensor and slot; which pot appears where changes over time.
- Median slot shows one sensor’s raw reading, not an arithmetic average.

**Section sources**
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.h:424-433](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L433)
- [screens.md:107-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L111)

### Detail Popup: Fixed Cards and Metrics
- A long press opens a near-fullscreen modal with five fixed cards (card N corresponds to sensor moisture_N).
- Each card shows:
  - Pot name and icon colored by moisture level
  - Large moisture percentage and status: OK, Bientôt sec, À arroser!, or Hors ligne
  - Secondary metrics: Fertility (EC µS/cm), Light (lx), Temperature (°C), Battery (%)

Data flow:
- Moisture and status are updated together via the shared on_value anchor.
- Secondary metrics are pushed independently and rendered via a single helper that formats units and applies color scales.

**Section sources**
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5-sensors-domotique.yaml:303-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L303-L409)
- [tab5_custom.cpp:1805-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1850)

### Moisture Visualization and Thresholds
- Colors reflect moisture level: red for very dry, gradient green to light for moderate, blue for too wet.
- Status thresholds align with color mapping:
  - ≤ 14%: “À arroser!” (red)
  - ≤ 20%: “Bientôt sec” (amber)
  - > 20%: “OK” (green)
  - NaN: “Hors ligne” (dim/inactive)

```mermaid
flowchart TD
Start(["Moisture value received"]) --> CheckNaN{"Is value NaN?"}
CheckNaN --> |Yes| Offline["Show '--' and 'Hors ligne'<br/>Use inactive color"]
CheckNaN --> |No| Color["Compute color from get_humidity_color()"]
Color --> Threshold{"Value <= 14%?"}
Threshold --> |Yes| WaterNow["Status: 'À arroser!' (red)"]
Threshold --> |No| Next{"Value <= 20%?"}
Next --> |Yes| SoonDry["Status: 'Bientôt sec' (amber)"]
Next --> |No| Ok["Status: 'OK' (green)"]
Offline --> End(["UI updated"])
WaterNow --> End
SoonDry --> End
Ok --> End
```

**Diagram sources**
- [tab5_custom.cpp:1805-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1850)
- [screens.md:229-249](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L229-L249)

**Section sources**
- [tab5_custom.cpp:1805-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1850)
- [screens.md:229-249](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L229-L249)

### Secondary Metrics Rendering
- Conductivity (µS/cm), illuminance (lx), temperature (°C), and battery (%) are formatted and colored by dedicated helpers.
- Temperature uses a continuous gradient; battery uses discrete bands; other metrics use neutral or semantic colors.

**Section sources**
- [pot_detail_card.yaml:27-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L27-L82)
- [tab5-sensors-domotique.yaml:303-409](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L303-L409)
- [tab5_custom.cpp:1797-1850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1797-L1850)

### Historical Data Tracking
- The device displays current and recent values pushed by Home Assistant. Persistent historical tracking is handled by Home Assistant; the device does not store history locally.
- To analyze trends, configure Home Assistant to record these entities and use its built-in graphs or integrations.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- Home Assistant owns BLE discovery/pairing and exposes stable entity IDs.
- ESPHome subscribes to those entities and triggers UI updates without polling.
- C++ functions centralize all LVGL updates, ensuring consistent behavior and safe access to UI objects.

```mermaid
graph LR
BLE["BLE Soil Moisture Probes"] --> HA["Home Assistant"]
HA --> U["user_entities.yaml<br/>entity mapping"]
U --> E["ESPHome entities<br/>tab5-sensors-domotique.yaml"]
E --> L["C++ helpers<br/>tab5_custom.cpp/.h"]
L --> V["LVGL UI<br/>moisture_sensors.yaml<br/>pots_popup.yaml<br/>pot_detail_card.yaml"]
```

**Diagram sources**
- [user_entities.yaml:35-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L35-L62)
- [tab5-sensors-domotique.yaml:262-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L262-L281)
- [tab5_custom.h:424-454](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L424-L454)
- [moisture_sensors.yaml:14-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L64)
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)

**Section sources**
- [architecture.md:66-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L66-L95)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

## Performance Considerations
- Zero polling: the device remains idle until Home Assistant pushes updates, minimizing CPU and network usage.
- Centralized LVGL updates: all UI changes go through C++ helpers, reducing redundant code and risk of inconsistent states.
- Efficient formatting: numeric strings are built into small buffers to avoid heap allocations in hot paths.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- BLE connectivity problems:
  - Verify sensors are online and reporting in Home Assistant.
  - Check Wi-Fi stability and ESPHome API connection; health automations alert when the API is disconnected.
- Stale screen:
  - Because the device is push-only, if pushes stop, the screen freezes silently. Use the console “MAJ Écran” action to re-arm pushes and re-trigger the automation.
- Sensor accuracy verification:
  - Compare readings with known references (e.g., weigh pots before/after watering).
  - Ensure probes are placed consistently and not touching air or pot walls.
- Battery life optimization:
  - Prefer longer sleep intervals and less frequent reporting on the BLE side.
  - Reduce update frequency in Home Assistant if real-time is not required.
  - Monitor battery entities; low battery may indicate range or power issues.

Health and diagnostics:
- Health package monitors primary instance status, unexpected reboots, and ESPHome API disconnections, sending notifications when issues persist.

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [screens.md:193-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L193-L203)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

## Conclusion
Plant monitoring on the Tab5 integrates BLE soil moisture sensors via Home Assistant and presents a clear, actionable view on the device. The dashboard ranks sensors to highlight urgent needs, while the detail popup provides comprehensive metrics per pot. The push-only design ensures efficiency and reliability, with robust health monitoring to keep the system visible and maintainable. Proper sensor placement, periodic calibration checks, and conservative reporting intervals help ensure accurate readings and extended battery life.

## Appendices

### Sensor Placement Strategies
- Insert probes into the root zone at a consistent depth and distance from the pot wall.
- Avoid direct contact with air gaps or pot surfaces; ensure good soil contact.
- For multi-pot setups, standardize probe orientation and depth across all pots.

[No sources needed since this section provides general guidance]

### Calibration Procedures
- Perform baseline readings after watering to establish “wet” reference points.
- Cross-check with manual measurements (e.g., weighing pots) to validate percentages.
- Re-calibrate when changing soil mix, pot size, or probe model.

[No sources needed since this section provides general guidance]

### Maintenance Schedules
- Weekly: verify sensors report values and battery levels in Home Assistant.
- Monthly: clean probe contacts and check for corrosion or debris.
- Quarterly: review thresholds and adjust if plant needs or soil composition changed.

[No sources needed since this section provides general guidance]