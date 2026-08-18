# Probability Updates Service

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
- [demo_pusher.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py)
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
This document provides comprehensive API documentation for the tab5_maj_probabilites weather probability service used by the Tab5 device. It explains how Home Assistant pushes UV index, frost probability, and snow probability values to the device, how these values influence the UI (including the predictive rain icon and hourly forecast), and how related services coordinate to keep the interface consistent. It also includes example service calls, data validation notes, and guidance on visual representation of probabilities.

## Project Structure
The probability update flow spans three layers:
- Home Assistant automation builds payloads from weather entities and calls ESPHome services.
- ESPHome service handlers parse payloads and update LVGL widgets via C++ logic.
- UI components render the updated state on screen.

```mermaid
graph TB
HA["Home Assistant Automation"] --> |Calls| ESPService["ESPHome Service Handler<br/>tab5_maj_probabilites"]
ESPService --> |Updates| Globals["Device Globals<br/>global_neige, global_humidite"]
ESPService --> |Updates| Icon["Predictive Rain Icon<br/>icon_rain_predict"]
HA --> |Also updates| CurrentWeather["Current Weather Service<br/>tab5_maj_meteo_actuelle"]
CurrentWeather --> |Updates| Humidity["Humidity Global<br/>global_humidite"]
HA --> |Pushes| HourlyBulk["Hourly Forecasts Bulk<br/>tab5_maj_previsions_heures_bulk"]
HourlyBulk --> |Refreshes| HourlyUI["Hourly Forecast Cards<br/>refresh_hourly_forecast()"]
```

**Diagram sources**
- [automations_examples.yaml.example:55-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L84)
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

**Section sources**
- [automations_examples.yaml.example:55-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L84)
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

## Core Components
- Service: tab5_maj_probabilites
  - Purpose: Update device globals and switch the predictive rain icon to a snowflake when snow probability is significant; otherwise color it based on humidity.
  - Payload fields:
    - uv: string (UV index value)
    - gel: string (frost probability percentage)
    - neige: string (snow probability percentage)
  - Behavior:
    - Stores snow probability in a device global.
    - If snow probability >= 5, sets the predictive rain icon to a snowflake and colors it with a warning tone.
    - Otherwise, keeps or re-applies a humidity-based color to the same icon.

- Related service: tab5_maj_meteo_actuelle
  - Purpose: Push current condition, temperature, and humidity to the device.
  - Interaction: When snow probability is below the threshold, the predictive rain icon color is derived from humidity using a dedicated function.

- Hourly forecast integration:
  - The hourly forecast cards display precipitation amounts per hour. While not directly driven by tab5_maj_probabilites, they are part of the broader weather UI that shares context (e.g., has_rain flag).

**Section sources**
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)
- [tab5-api-logic.yaml:305-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L319)
- [README.md:71-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L89)

## Architecture Overview
The end-to-end flow for probability updates:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant UI as "LVGL UI"
HA->>ESP : Call esphome.tab5_ha_hmi_tab5_maj_probabilites(uv, gel, neige)
ESP->>ESP : Parse strings to integers
ESP->>ESP : Store neige in global_neige
alt neige >= 5
ESP->>UI : Set icon_rain_predict to snowflake icon
ESP->>UI : Color icon with warning color
else neige < 5
ESP->>UI : Keep or set icon based on humidity
end
Note over HA,ESP : tab5_maj_meteo_actuelle may run before/after to set humidity
HA->>ESP : Call esphome.tab5_ha_hmi_tab5_maj_meteo_actuelle(condition, temperature, humidite)
ESP->>ESP : Store humidite in global_humidite
ESP->>UI : Apply humidity-based color to icon if neige < 5
```

**Diagram sources**
- [automations_examples.yaml.example:55-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L84)
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)

## Detailed Component Analysis

### Service: tab5_maj_probabilites
- Input payload:
  - uv: string representing UV index
  - gel: string representing frost probability percentage
  - neige: string representing snow probability percentage
- Processing:
  - Converts string inputs to integers.
  - Persists snow probability into a device global.
  - Switches the predictive rain icon to a snowflake and applies a warning color when snow probability meets or exceeds a threshold.
  - Otherwise, ensures the icon reflects humidity-based coloring.
- Output:
  - No direct return value; updates device state and UI elements.

Validation and ranges:
- The service expects integer-like strings for all fields.
- Snow probability threshold triggers icon change at a specific value.
- Frost and UV fields are accepted but do not alter UI behavior in this service; they are part of the payload contract.

Example service call (from automation):
- Fields passed include uv, gel, neige sourced from Home Assistant sensors.

**Section sources**
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)
- [automations_examples.yaml.example:64-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L64-L70)

### Service: tab5_maj_meteo_actuelle
- Input payload:
  - condition: string
  - temperature: string
  - humidite: string
- Processing:
  - Stores humidity in a device global.
  - Applies humidity-based color to the predictive rain icon when snow probability is below the threshold.
- Interaction:
  - Works together with tab5_maj_probabilites to ensure the icon reflects either snow conditions or humidity-driven color.

**Section sources**
- [tab5-api-logic.yaml:305-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L319)

### Hourly Forecast Integration
- The hourly forecast cards show time slots with temperature and precipitation amount.
- Precipitation amount is displayed when present; otherwise a placeholder is shown.
- The presence of any non-empty bar updates a global flag indicating rain activity.

Visual representation:
- Each card displays time, temperature, and precipitation info.
- Colors follow theme tokens for consistency.

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

### Data Flow and UI Rendering
```mermaid
flowchart TD
Start(["Automation Trigger"]) --> BuildPayload["Build payload<br/>uv, gel, neige"]
BuildPayload --> CallService["Call tab5_maj_probabilites"]
CallService --> ParseValues["Parse strings to integers"]
ParseValues --> CheckSnow{"neige >= threshold?"}
CheckSnow --> |Yes| SetSnowIcon["Set snowflake icon<br/>Apply warning color"]
CheckSnow --> |No| UseHumidityColor["Apply humidity-based color"]
UseHumidityColor --> End(["UI Updated"])
SetSnowIcon --> End
```

**Diagram sources**
- [automations_examples.yaml.example:64-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L64-L70)
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)

## Dependency Analysis
- Home Assistant automation depends on weather entities and template sensors to build payloads.
- ESPHome service handlers depend on LVGL widget IDs and C++ functions to update UI.
- UI components define the structure and IDs referenced by service handlers.

```mermaid
graph LR
HA_Auto["Home Assistant Automation"] --> |payload| ESP_Service["ESPHome Service Handler"]
ESP_Service --> LVGL["LVGL Widgets"]
LVGL --> UI_Cards["Forecast Cards"]
HA_Auto --> |also updates| Current_Weather["Current Weather Service"]
Current_Weather --> LVGL
```

**Diagram sources**
- [automations_examples.yaml.example:55-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L84)
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [automations_examples.yaml.example:55-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L84)
- [tab5-api-logic.yaml:281-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L319)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

## Performance Considerations
- Pacing: Automations include delays between blocks to avoid saturating the device’s TCP socket, especially when audio streams are active.
- Batch updates: Hourly forecasts are pushed in chunks to reduce load.
- Minimal UI changes: Services update only necessary widgets and rely on shared functions for consistent styling.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing or mismatched service arguments:
  - Ensure all required fields (uv, gel, neige) are provided as strings.
  - Verify service names match exactly between Home Assistant and ESPHome configuration.
- Incorrect thresholds:
  - Snow probability threshold determines icon behavior; confirm expected values.
- Inconsistent colors:
  - Humidity-based coloring applies when snow probability is below threshold; ensure current weather humidity is updated.
- Demo tooling:
  - Use the demo pusher to validate payloads and pacing without a full Home Assistant setup.

**Section sources**
- [demo_pusher.py:41-51](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L41-L51)
- [demo_pusher.py:89-147](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L89-L147)
- [scenarios.py:197-209](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L197-L209)

## Conclusion
The tab5_maj_probabilites service integrates weather probabilities into the Tab5 UI by updating device globals and switching the predictive rain icon based on snow probability. It works in concert with current weather and hourly forecast services to provide a cohesive weather experience. Proper payload formatting, adherence to thresholds, and correct service invocation ensure reliable real-time updates.

[No sources needed since this section summarizes without analyzing specific files]