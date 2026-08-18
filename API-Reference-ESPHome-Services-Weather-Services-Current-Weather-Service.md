# Current Weather Service

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [README.md (Tab5)](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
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
This document provides detailed API documentation for the current weather service used by the Tab5 HMI, specifically the `tab5_maj_meteo_actuelle` ESPHome service. It explains the payload structure, how it integrates with Home Assistant to push real-time conditions, and how the UI displays current weather alongside forecast data. It also covers refresh intervals, caching strategies, and validation considerations to ensure accurate sensor data on the device.

## Project Structure
The current weather flow spans three layers:
- Home Assistant automations that read local or online weather entities and push updates via ESPHome services.
- ESPHome API logic that receives the service call and updates internal state and UI elements.
- LVGL-based UI components that render current conditions and forecasts.

```mermaid
graph TB
HA["Home Assistant<br/>Automations"] --> |Pushes| ESP_API["ESPHome API<br/>tab5-api-logic.yaml"]
ESP_API --> |Updates| FW_STATE["Firmware State<br/>tab5_custom.cpp/.h"]
FW_STATE --> |Renders| UI_LVGL["LVGL UI<br/>forecast_daily/hourly"]
```

**Diagram sources**
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [tab5_custom.cpp:290-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L327)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [automations_examples.yaml.example:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L46)
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)

## Core Components
- ESPHome service definition for current weather:
  - Service name: `tab5_maj_meteo_actuelle`
  - Payload variables:
    - condition: string
    - temperature: string
    - humidite: string
  - Behavior: stores humidity into global state and colors the predictive rain icon based on humidity when snow probability is low.

- Home Assistant automation example pushing current weather:
  - Reads from a weather entity’s state and attributes (condition, temperature, humidity).
  - Calls the ESPHome service with those values.

- UI integration:
  - The firmware uses color functions to map humidity ranges to visual cues.
  - Forecast daily and hourly components are refreshed separately; current weather complements them.

**Section sources**
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)
- [tab5_custom.cpp:290-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L327)
- [README.md (Tab5):71-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L82)

## Architecture Overview
The end-to-end flow for current weather updates:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API<br/>tab5_maj_meteo_actuelle"
participant FW as "Firmware State<br/>tab5_custom.cpp"
participant UI as "LVGL UI"
HA->>HA : Read weather entity state & attributes
HA->>ESP : Call service with {condition, temperature, humidite}
ESP->>FW : Store humidity, compute icon color
FW->>UI : Update predictive rain icon color
Note over FW,UI : Forecast tiles remain separate; current weather augments UI context
```

**Diagram sources**
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [tab5_custom.cpp:290-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L327)

## Detailed Component Analysis

### ESPHome Service: tab5_maj_meteo_actuelle
- Purpose: Push current weather conditions to the device to update the predictive rain icon and humidity display context.
- Input payload:
  - condition: string (weather condition code from Home Assistant)
  - temperature: string (current temperature)
  - humidite: string (current humidity percentage)
- Processing:
  - Converts humidity to float and stores it globally.
  - If snow probability is below threshold, sets the predictive rain icon color based on humidity using a dedicated color function.
- Output: Updates UI elements without returning data to Home Assistant.

```mermaid
flowchart TD
Start(["Service Entry"]) --> Parse["Parse payload:<br/>condition, temperature, humidite"]
Parse --> StoreHumidity["Store humidity in global state"]
StoreHumidity --> CheckSnow{"Snow prob < 5?"}
CheckSnow --> |Yes| ColorIcon["Compute humidity-based color<br/>and set predictive rain icon"]
CheckSnow --> |No| SkipColor["Skip color change (snow overrides)"]
ColorIcon --> End(["UI Updated"])
SkipColor --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [tab5_custom.cpp:290-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L327)

**Section sources**
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [tab5_custom.cpp:290-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L327)

### Home Assistant Automation: Pushing Current Weather
- Triggers include state changes of weather entities, time patterns, and connection events.
- For current weather:
  - Reads the weather entity’s state and attributes (condition, temperature, humidity).
  - Calls the ESPHome service with these values.
- Robustness:
  - Uses continue_on_error to prevent failures from blocking subsequent updates.
  - Includes delays between pushes to avoid saturating the ESP TCP socket during audio streams.

```mermaid
sequenceDiagram
participant Trigger as "Automation Trigger"
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
Trigger->>HA : Event fires
HA->>HA : Evaluate templates for condition/temp/humidity
HA->>ESP : esphome.tab5_ha_hmi_tab5_maj_meteo_actuelle
ESP-->>HA : Acknowledge (no payload response)
```

**Diagram sources**
- [automations_examples.yaml.example:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L46)
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)

**Section sources**
- [automations_examples.yaml.example:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L46)
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)

### UI Components: Displaying Current Conditions with Forecasts
- Current weather influences the predictive rain icon color based on humidity.
- Forecast components (daily and hourly) are updated via bulk services and refresh independently.
- The UI layer renders icons and text through LVGL; current weather complements but does not replace forecast data.

```mermaid
classDiagram
class ForecastDaily {
+id : layer_forecast_daily
+widgets : 5 cards
+refresh()
}
class ForecastHourly {
+id : layer_forecast_hourly
+widgets : 5 cards
+refresh()
}
class FirmwareState {
+global_humidite : float
+global_neige : int
+has_rain : bool
}
ForecastDaily --> FirmwareState : "reads state"
ForecastHourly --> FirmwareState : "reads state"
```

**Diagram sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [tab5_custom.h:63-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L63-L97)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [tab5_custom.h:63-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L63-L97)

## Dependency Analysis
- Home Assistant depends on weather entities and sensors to provide condition, temperature, and humidity.
- ESPHome service depends on firmware state variables to render UI correctly.
- UI components depend on firmware refresh functions to update visuals.

```mermaid
graph LR
HA_Weather["HA Weather Entity"] --> HA_Auto["HA Automation"]
HA_Auto --> ESP_Service["ESPHome Service"]
ESP_Service --> FW_State["Firmware State"]
FW_State --> UI_Daily["Forecast Daily UI"]
FW_State --> UI_Hourly["Forecast Hourly UI"]
```

**Diagram sources**
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)

## Performance Considerations
- Refresh intervals:
  - The main automation triggers every 10 minutes via a time pattern, plus event-driven triggers for weather and calendar changes.
  - Delays between service calls protect the ESP32-P4 TCP socket while audio streams may be active.
- Caching strategies:
  - Firmware caches previous weather condition per tile to avoid unnecessary icon redraws and animations.
  - Calendar data is cached and re-rendered only when needed.
- Network optimization:
  - Bulk payloads reduce the number of service calls for forecasts.
  - Shorter “alerts push” automation minimizes network usage for non-critical updates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing or invalid payload fields:
  - Ensure condition, temperature, and humidite are provided as strings; defaults should be applied if unavailable.
- Sensor accuracy:
  - Validate that the weather entity exposes expected attributes; use safe defaults in templates to avoid empty values.
- Connection issues:
  - Use continue_on_error to prevent automation halts; check ESPHome connectivity and reboot timeout settings.
- UI not updating:
  - Verify humidity storage and snow probability thresholds; confirm that the predictive rain icon color logic runs.

**Section sources**
- [automations_examples.yaml.example:55-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L55-L62)
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)
- [tab5_custom.cpp:290-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L327)

## Conclusion
The `tab5_maj_meteo_actuelle` service provides a lightweight mechanism to push current weather conditions into the Tab5 HMI, complementing forecast data with real-time humidity and condition context. Home Assistant automations handle data acquisition and robust pushing, while the firmware efficiently updates UI elements with minimal network overhead. Proper payload formatting, validation, and adherence to refresh intervals ensure reliable operation and optimal performance.