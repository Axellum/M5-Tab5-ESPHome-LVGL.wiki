# Weather Integration

<cite>
**Referenced Files in This Document**
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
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

## Introduction
This document explains how Home Assistant integrates with the Tab5 device to display Météo-France weather data. It covers:
- How HA template sensors prepare compact payloads for the device
- The forecast structure pushed to the device (daily, hourly, short-term rain, current conditions)
- Push automations that monitor weather entities and send compressed updates via ESPHome services
- Weather alert handling, vigilance levels, and temperature/humidity synchronization
- Troubleshooting accuracy, API rate limits, and fallback behavior when services are unavailable
- The mapping between weather entities and device UI components for optimal display formatting

## Project Structure
The integration spans two sides:
- Home Assistant side: templates, automations, and packages that read Météo-France data and push optimized payloads
- Tab5 firmware side: ESPHome services that parse payloads and update LVGL widgets on screen

```mermaid
graph TB
subgraph "Home Assistant"
A["Template Sensors<br/>e.g., Next Rain Phrase"]
B["Automations<br/>Push Weather Updates"]
C["Packages<br/>Alerts & Dismissals"]
end
subgraph "ESPHome Device"
D["API Services<br/>tab5_maj_*"]
E["C++ Logic<br/>tab5_custom.cpp"]
F["UI Components<br/>forecast_daily / forecast_hourly"]
end
A --> B
B --> D
C --> B
D --> E
E --> F
```

**Diagram sources**
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [tab5-alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

**Section sources**
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

## Core Components
- Template sensors: Preprocess Météo-France data into compact strings suitable for the device’s limited payload size and avoid heavy parsing on the device.
- Push automations: Watch weather entity changes and call ESPHome services with semicolon-delimited payloads.
- ESPHome API services: Receive payloads and trigger C++ functions to refresh UI widgets.
- Firmware logic: Parse payloads, manage state, and animate icons efficiently.
- UI components: Forecast cards for daily and hourly views; central rotation panel for alerts, rain, planning, and info.

Key responsibilities:
- HA templates compute readable phrases and compact arrays for forecasts and alerts
- Automations serialize these into single service calls per dataset
- Firmware parses once and updates all related widgets atomically

**Section sources**
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:400-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L400-L452)

## Architecture Overview
End-to-end flow from Météo-France data to Tab5 display:

```mermaid
sequenceDiagram
participant MF as "Météo-France Data"
participant HA as "Home Assistant"
participant TPL as "Template Sensors"
participant AUT as "Push Automations"
participant ESP as "ESPHome Services"
participant FW as "Firmware Logic"
participant UI as "Forecast UI"
MF-->>HA : Weather entities updated
HA->>TPL : Evaluate templates (compact strings)
TPL-->>AUT : Prepared payloads
AUT->>ESP : tab5_maj_previsions_heures_bulk / jours_bulk / pluie_1h / alerte_meteo_france
ESP->>FW : Lambda handlers parse payloads
FW->>UI : Refresh daily/hourly/rain/alerts/info
```

**Diagram sources**
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Detailed Component Analysis

### Daily Forecasts (15 days)
- Source: HA pushes a bulk payload containing up to 15 days of data
- Payload fields include day name, condition, min/max temperatures, work/rest flags, and opening hours
- Firmware stores this in an array and renders 5-day windows (page index 0–2)
- UI mapping:
  - Each card shows day label, icon layers, max/min temps, and optional action buttons
  - Title and temperature tabs are factorized across cards

```mermaid
flowchart TD
Start(["Receive 'jours_bulk'"]) --> Parse["Parse ';' delimited tokens"]
Parse --> Validate{"Valid day index?"}
Validate --> |No| Skip["Skip entry"]
Validate --> |Yes| Store["Store in cal_jours_data[]"]
Store --> Render["refresh_daily_forecast()"]
Render --> UpdateIcons["update_meteo_icon() per card"]
UpdateIcons --> ApplyColors["Color temps and labels"]
ApplyColors --> End(["UI Updated"])
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:400-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L400-L452)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:400-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L400-L452)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)

### Hourly Forecasts (15 slots)
- Source: HA pushes a bulk payload with 15 hourly slots
- Each slot includes time, condition, temperature, and precipitation amount
- Firmware renders 5-slot windows (page index 0–1), ordered right-to-left visually but left-to-right in data
- UI mapping:
  - Cards show time, two-layer weather icon, color-coded temperature, and precipitation value or dash

```mermaid
flowchart TD
Start(["Receive 'heures_bulk'"]) --> Parse["Parse ';' delimited tokens"]
Parse --> Store["Store in cal_heures_data[]"]
Store --> Render["refresh_hourly_forecast()"]
Render --> UpdateIcons["update_meteo_icon() per card"]
UpdateIcons --> ApplyTemp["Color temperature by scale"]
ApplyTemp --> ShowPrecip["Show mm or '-' if dry"]
ShowPrecip --> End(["UI Updated"])
```

**Diagram sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

**Section sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

### Short-Term Rain Chart (9 bars)
- Purpose: Show next 1 hour of expected rain intensity with 9 points (every 5 minutes for first 30 min, then every 10 minutes)
- Source: HA pushes via a dedicated service; device toggles visibility based on a flag
- UI: Central rotation panel includes rain chart only when active

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
participant UI as "Central Panel"
HA->>ESP : tab5_maj_pluie_1h(payload)
ESP->>FW : Update rain buffer + set has_rain
FW->>UI : Toggle rain panel visibility
FW->>UI : Draw 9-bar chart from buffer
```

**Diagram sources**
- [screens.md:35-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L35-L49)
- [tab5-api-logic.yaml:296-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L296-L310)
- [tab5-globals.yaml:79-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L87)

**Section sources**
- [screens.md:35-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L35-L49)
- [tab5-api-logic.yaml:296-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L296-L310)
- [tab5-globals.yaml:79-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L87)

### Current Conditions
- Source: HA pushes current temperature, humidity, and related metrics via a service
- Firmware updates home area widgets and climate-related displays
- Temperature/humidity synchronization ensures consistent coloring and values across UI

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
participant UI as "Home Area Widgets"
HA->>ESP : tab5_maj_meteo_actuelle(temp, humidity, ...)
ESP->>FW : Update globals and labels
FW->>UI : Refresh temp/humidity labels and colors
```

**Diagram sources**
- [tab5-api-logic.yaml:278-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L278-L295)
- [tab5-globals.yaml:43-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L43-L48)

**Section sources**
- [tab5-api-logic.yaml:278-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L278-L295)
- [tab5-globals.yaml:43-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L43-L48)

### Weather Alerts and Vigilance Levels
- Source: HA sends Météo-France alert payload including overall vigilance level and per-type severities
- Firmware:
  - Colors the date text based on overall vigilance
  - Displays up to 4 active alert icons with severity-based colors
  - Supports local dismissal and rotation panel integration

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
participant UI as "Alert Panel + Date"
HA->>ESP : tab5_maj_alerte_meteo_france(payload)
ESP->>FW : Parse alert fields
FW->>UI : Color date by overall vigilance
FW->>UI : Show active alert icons with severity colors
UI-->>FW : Tap dismiss -> store dismissed id
```

**Diagram sources**
- [automations_examples.yaml.example:313-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L313-L326)
- [tab5-api-logic.yaml:190-275](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L190-L275)
- [tab5_custom.cpp:842-879](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L842-L879)

**Section sources**
- [automations_examples.yaml.example:313-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L313-L326)
- [tab5-api-logic.yaml:190-275](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L190-L275)
- [tab5_custom.cpp:842-879](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L842-L879)

### Push Automation Flow
- Triggered by weather entity changes or scheduled updates
- Serializes multi-value datasets into single payloads using semicolons and pipes
- Calls ESPHome services to update device UI efficiently

```mermaid
sequenceDiagram
participant TRIG as "Weather Entity Change"
participant AUT as "Automation"
participant TPL as "Template"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
TRIG->>AUT : Event received
AUT->>TPL : Build compact payload
TPL-->>AUT : Serialized string
AUT->>ESP : tab5_maj_previsions_heures_bulk / jours_bulk / alerte_meteo_france
ESP->>FW : Parse and refresh UI
```

**Diagram sources**
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)

**Section sources**
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)

### Alert Dismissal and Info Panel
- Local dismissal stored in input_text to hide repeated alerts until new content arrives
- Info panel supports multi-line calendar recap or single-line alert banner
- Tapping dismisses immediately and persists locally

```mermaid
flowchart TD
Start(["User taps dismiss"]) --> Store["Update dismissed list"]
Store --> Hide["Hide panel/slot immediately"]
Hide --> Persist["Persist id in input_text"]
Persist --> End(["Next push with same id stays hidden"])
```

**Diagram sources**
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [tab5-custom.cpp:842-879](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L842-L879)

**Section sources**
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [tab5_custom.cpp:842-879](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L842-L879)

## Dependency Analysis
- HA templates depend on Météo-France entities and produce compact strings
- Automations depend on templates and call ESPHome services
- ESPHome services depend on firmware lambdas to parse and render
- Firmware depends on global flags and UI component IDs to update widgets

```mermaid
graph LR
TPL["Templates"] --> AUT["Automations"]
AUT --> SVC["ESPHome Services"]
SVC --> FW["Firmware Lambdas"]
FW --> UI["LVGL Widgets"]
```

**Diagram sources**
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)
- [automations_examples.yaml.example:262-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L262-L326)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Performance Considerations
- Payload compression: Use semicolon-delimited strings to minimize network calls and reduce socket pressure
- Parsing efficiency: Firmware uses fixed-size buffers and tokenization to avoid heap churn
- Icon rendering optimization: Cache previous condition per tile to avoid unnecessary redraws and animations
- Rotation panel: Only show rain panel when active; keep planning always visible
- Reboot timeout: Prevent zombie states while allowing useful offline behavior

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Weather data accuracy:
  - Verify template sensor outputs match expected Météo-France fields
  - Ensure next-rain phrase uses correct reference time and forecast window
- API rate limiting:
  - Consolidate pushes into bulk services to reduce calls
  - Avoid redundant re-evaluations by relying on entity triggers
- Fallback mechanisms:
  - If Météo-France is unavailable, templates should return safe defaults (e.g., “Dry”, “No data”)
  - Device retains last known state; central rotation continues with planning
  - Dismissed alerts persist until new content arrives

**Section sources**
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)
- [0003-data-packing-delimited-strings.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L1-L18)
- [tab5_alerts.yaml:135-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L135-L172)

## Conclusion
The Tab5 weather integration leverages HA templates to compress Météo-France data into efficient payloads, which are pushed via ESPHome services to update the device UI. Daily and hourly forecasts, short-term rain charts, and current conditions are rendered through well-defined UI components. Alerts and vigilance levels are handled with severity-aware visuals and local dismissal. By consolidating updates and optimizing parsing and rendering, the system maintains responsiveness even under constraints.

[No sources needed since this section summarizes without analyzing specific files]