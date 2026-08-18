# Rain Intensity Visualization Service

<cite>
**Referenced Files in This Document**
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
- [scenarios.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py)
- [demo_pusher.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py)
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
This document describes the tab5_maj_pluie_1h rain intensity visualization service used by the Tab5 ESPHome dashboard to render a short-term (1-hour) rain forecast as a 9-bar chart. The service receives one bar at a time from Home Assistant automations, maps textual precipitation levels to colors and heights, and updates a rotating central panel that shows current weather, planning, alerts, and the rain chart. It integrates with broader weather forecasting data and supports frequent updates while preserving device performance.

## Project Structure
The rain visualization spans three layers:
- Home Assistant automation builds the 9-slot payload from Météo-France’s next-rain hourly forecast and pushes each slot via the tab5_maj_pluie_1h service.
- ESPHome API logic interprets the payload, sets bar color and height, and toggles a has_rain flag.
- LVGL UI renders 9 bars (rb_0_in … rb_8_in) inside a container; the central card rotates among panels including the rain chart when rain is present.

```mermaid
graph TB
HA["Home Assistant Automation"] --> |Pushes index_5mn + intensite| API["ESPHome API Service<br/>tab5_maj_pluie_1h"]
API --> |Updates LVGL objects| UI["LVGL Rain Bars<br/>rb_0_in … rb_8_in"]
API --> |Sets global| G["Global has_rain"]
UI --> |Visible when has_rain=true| Panel["Central Rotator Panel"]
```

**Diagram sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

**Section sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

## Core Components
- Home Assistant automation: Iterates 9 slots (0–8), reads the 1-hour forecast keys for minutes 0, 5, 10, 15, 20, 25, 35, 45, 55, and calls the service per slot with a 50 ms delay between calls.
- ESPHome service handler: Maps textual intensity values to colors and bar heights, updates the corresponding LVGL object, and recomputes has_rain based on whether any bar has non-zero height.
- LVGL layout: Defines 9 bars with fixed maximum height 50 px; each bar’s inner object (rb_N_in) grows from 0 to a level representing intensity.

Key payload fields:
- index_5mn: string “0”..“8”, mapping to time slots 0, 5, 10, 15, 20, 25, 35, 45, 55 minutes.
- intensite: string representing precipitation level for that slot.

Supported intensite values and their visual mapping:
- Empty or unknown: no bar (height 0, inactive color).
- Pluie faible: light blue, height ~13 px (~1/4).
- Pluie modérée: medium blue, height ~25 px (~1/2).
- Pluie forte: darker blue, height ~38 px (~3/4).
- Pluie très forte / Pluie trés forte: deepest blue, height 50 px (full).

Color tokens used:
- RAIN_LIGHT, RAIN_MODERATE, RAIN_HEAVY, RAIN_EXTREME defined in C++ constants.
- Inactive track color used for empty bars.

**Section sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [tab5-styles.yaml:529-546](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L529-L546)
- [tab5-lvgl.yaml:417-438](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L417-L438)

## Architecture Overview
The end-to-end flow:
1. Home Assistant triggers on weather or sensor changes and constructs the 9-slot rain payload from the next_rain entity’s 1_hour_forecast attribute.
2. For each slot, it calls esphome.tab5_ha_hmi_tab5_maj_pluie_1h with index_5mn and intensite.
3. The ESPHome service handler selects the target LVGL object by index, applies color and height, then scans all 9 bars to set has_rain.
4. The central panel rotator includes the rain panel only when has_rain is true; otherwise it cycles through other panels.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API<br/>tab5_maj_pluie_1h"
participant LV as "LVGL UI"
participant G as "Globals<br/>has_rain"
loop 9 times (0..8)
HA->>API : index_5mn, intensite
API->>LV : Set bg_color and height on rb_N_in
API->>G : Recompute has_rain from bar heights
end
Note over HA,LV : Each call separated by ~50ms to avoid TCP saturation
```

**Diagram sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)

## Detailed Component Analysis

### Home Assistant Payload Construction
- Source: Next-rain entity’s 1_hour_forecast attribute provides minute-level keys.
- Keys used: “0 min”, “5 min”, “10 min”, “15 min”, “20 min”, “25 min”, “35 min”, “45 min”, “55 min”.
- Loop: repeat count 9, calling the service per index with a small delay to protect the ESPHome TCP socket.
- Fallback: If forecast data is missing, “Inconnu” is sent, which results in an empty bar.

Example references:
- Automation snippet building and pushing the 9 slots.
- Demo scenarios defining sample rainfall sequences for testing.

**Section sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [scenarios.py:201-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L201-L279)
- [demo_pusher.py:49-114](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L49-L114)

### ESPService Handler Logic
- Input variables: index_5mn (string), intensite (string).
- Mapping:
  - Unknown/empty → inactive color, height 0.
  - Pluie faible → RAIN_LIGHT, height 13.
  - Pluie modérée → RAIN_MODERATE, height 25.
  - Pluie forte → RAIN_HEAVY, height 38.
  - Pluie très forte / Pluie trés forte → RAIN_EXTREME, height 50.
- Target selection: switch on index to pick rb_0_in … rb_8_in.
- Global update: after setting the bar, scan all 9 bars; if any has height > 0, set has_rain = true.

```mermaid
flowchart TD
Start(["Receive index_5mn, intensite"]) --> Map{"Map intensite"}
Map --> |Unknown/Empty| Empty["Set inactive color<br/>Height 0"]
Map --> |Faible| Light["Set RAIN_LIGHT<br/>Height 13"]
Map --> |Modérée| Moderate["Set RAIN_MODERATE<br/>Height 25"]
Map --> |Forte| Heavy["Set RAIN_HEAVY<br/>Height 38"]
Map --> |Très forte| Extreme["Set RAIN_EXTREME<br/>Height 50"]
Empty --> UpdateBar["Update LVGL object"]
Light --> UpdateBar
Moderate --> UpdateBar
Heavy --> UpdateBar
Extreme --> UpdateBar
UpdateBar --> Scan["Scan all 9 bars"]
Scan --> AnyRain{"Any height > 0?"}
AnyRain --> |Yes| SetTrue["Set has_rain = true"]
AnyRain --> |No| SetFalse["Set has_rain = false"]
SetTrue --> End(["Done"])
SetFalse --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)

**Section sources**
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)

### LVGL Visualization
- Container: rain_bar_container holds 9 bars aligned bottom-up.
- Bar structure: Outer wrapper (rb_N) with fixed max height 50; inner object (rb_N_in) grows from 0 to mapped height.
- Colors: Inactive background uses a slate tone; active bars use rain color tokens.
- Visibility: The rain panel is hidden unless has_rain is true; when true, it participates in the central panel rotation.

```mermaid
classDiagram
class RainPanel {
+id : rain_wrapper
+hidden : bool
+widgets : [icon_rain_predict, rain_bar_container]
}
class BarContainer {
+id : rain_bar_container
+layout : ROW
+widgets : [rb_0 .. rb_8]
}
class Bar {
+id : rb_N
+width : 25 or 55
+height : 50
+inner : rb_N_in
}
class InnerBar {
+id : rb_N_in
+height : 0..50
+bg_color : inactive or rain token
}
RainPanel --> BarContainer : "contains"
BarContainer --> Bar : "contains x9"
Bar --> InnerBar : "grows"
```

**Diagram sources**
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

**Section sources**
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

### Integration With Forecasting System
- Data source: Météo-France next_rain 1_hour_forecast attribute provides minute-level precipitation categories.
- Hourly forecast cards: Separate bulk services push 15 hourly tiles; the rain chart complements these with high-resolution short-term intensity.
- Central panel rotation: When has_rain is true, the rain panel becomes part of the rotating central card sequence alongside planning, alerts, and info panels.

**Section sources**
- [automations_examples.yaml.example:253-294](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L253-L294)
- [README.md:71-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L89)

## Dependency Analysis
- Home Assistant depends on weather entities and next_rain attributes to build payloads.
- ESPHome API service depends on LVGL IDs (rb_0_in … rb_8_in) and global has_rain.
- LVGL layout defines the visual elements consumed by the service handler.
- Demo tools simulate payloads and push them to validate behavior without live sensors.

```mermaid
graph LR
HA["HA Automation"] --> |index_5mn, intensite| API["tab5_maj_pluie_1h"]
API --> |lv_obj_set_style_*| LV["LVGL rb_N_in"]
API --> |id(has_rain)| G["Global has_rain"]
LV --> |visible when has_rain=true| Panel["Central Panel"]
```

**Diagram sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

**Section sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

## Performance Considerations
- Push pacing: Automations include a 50 ms delay between each of the 9 calls to avoid saturating the ESPHome TCP socket while I2S audio may be active.
- Bulk alternatives: Other forecasts use bulk payloads to reduce network overhead; the rain chart uses per-slot calls due to its incremental nature but remains lightweight.
- UI updates: Only the targeted bar is updated per call; has_rain recomputation scans 9 objects, which is negligible.
- Rotation behavior: The central panel rotation pauses when not on default forecast windows; rain visibility is gated by has_rain to minimize unnecessary redraws.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and checks:
- Missing forecast data: If the 1_hour_forecast attribute is unavailable, “Inconnu” is pushed, resulting in empty bars. Verify the next_rain entity and its attributes.
- Incorrect intensite values: Ensure the automation maps forecast keys to supported strings (“Pluie faible”, “Pluie modérée”, “Pluie forte”, “Pluie très forte”). Unknown values produce empty bars.
- No rain panel visible: Confirm has_rain is set to true when any bar has height > 0. Check that the rain panel is included in the central rotator and not hidden by other conditions.
- Network errors: If ESPHome API calls fail, ensure delays are present and the device is connected. Use continue_on_error in automations to prevent blocking.

**Section sources**
- [automations_examples.yaml.example:72-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L72-L86)
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)
- [tab5-lvgl.yaml:397-457](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L457)

## Conclusion
The tab5_maj_pluie_1h service provides a concise, real-time view of rain intensity over the next hour using a 9-bar chart. It translates textual precipitation levels into intuitive colors and heights, integrates seamlessly with Home Assistant weather data, and updates efficiently with minimal network and CPU impact. When rain is detected, the chart appears in the rotating central panel, complementing broader forecasting features and alerting users to short-term precipitation changes.