# Entity Mapping and Configuration

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [installation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md)
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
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

## Introduction
This document explains how the Tab5 smart home integration maps Home Assistant entities to the device UI and behavior. The central configuration file is user_entities.yaml, which defines named placeholders for entity IDs used across ESPHome packages. These placeholders are included as substitutions at build time so that all references resolve to your actual Home Assistant entities without editing multiple files.

The mapping covers:
- Device presence and media (PC tracker, TV media player/remote)
- Lights and light groups
- Climate control
- Plant sensors (moisture, conductivity, illuminance, temperature, battery)
- System flags and automations (primary active flag, push automation)
- Weather layout parameters

It also documents how these mappings integrate with ESPHome’s Home Assistant sensor platform, how entity IDs are resolved and validated at runtime, and how to troubleshoot common issues such as missing entities, connection problems, and validation errors.

## Project Structure
At a high level:
- tab5-ha-hmi.yaml is the main ESPHome entry point. It includes user_entities.yaml via substitutions and then includes multiple packages that consume those substitutions.
- user_entities.example.yaml provides a template of all supported placeholders. Copy it to user_entities.yaml and fill in your real entity IDs.
- tab5-sensors-domotique.yaml consumes the mapped entities using ESPHome’s homeassistant sensor/binary_sensor/text_sensor platforms. Each entity_id uses a substitution like ${entity_light_chambre}.
- tab5-api-logic.yaml defines ESPHome API services that receive data from Home Assistant automations and update the UI.
- HomeAssistant_Config/packages/tab5_calendar.yaml shows how Home Assistant scripts call ESPHome services to push calendar data to the device.

```mermaid
graph TB
subgraph "ESPHome Firmware"
A["tab5-ha-hmi.yaml"]
B["user_entities.yaml"]
C["tab5-sensors-domotique.yaml"]
D["tab5-api-logic.yaml"]
end
subgraph "Home Assistant"
E["tab5_calendar.yaml"]
end
A --> B
A --> C
A --> D
E --> D
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-sensors-domotique.yaml:78-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L83)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-calendar.yaml:120-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L133)

**Section sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [user_entities.example.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L12)
- [installation.md:42-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L42-L65)

## Core Components
- Substitution-based entity mapping: user_entities.yaml defines keys like entity_light_salon, entity_climate_salon, entity_plante_1, etc. These keys become substitutions available throughout the firmware YAML.
- Entity consumption: tab5-sensors-domotique.yaml declares ESPHome entities with entity_id: ${entity_xxx}, binding them to your Home Assistant entities.
- API contract: tab5-api-logic.yaml exposes services that Home Assistant calls to push updates (weather, climate, calendar, alerts).
- Calendar integration: Home Assistant scripts aggregate calendar events and push them to the device via ESPHome services.

Key responsibilities:
- user_entities.yaml: single source of truth for entity IDs per installation.
- tab5-sensors-domotique.yaml: reads states and attributes from mapped entities and updates UI via helper functions.
- tab5-api-logic.yaml: receives payloads and refreshes UI components.
- tab5_calendar.yaml: builds calendar payloads and invokes ESPHome services.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)
- [tab5-api-logic.yaml:39-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L39-L529)
- [tab5-calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)

## Architecture Overview
The Tab5 firmware uses a substitution-driven architecture to decouple entity IDs from logic. During ESPHome compilation, substitutions from user_entities.yaml replace placeholders in all packages. At runtime, ESPHome monitors Home Assistant entities and pushes/pulls data through the API.

```mermaid
sequenceDiagram
participant User as "User"
participant HA as "Home Assistant"
participant ESP as "ESPHome Firmware"
participant UI as "LVGL UI"
User->>HA : Change entity state (e.g., turn on light)
HA-->>ESP : State change via Home Assistant sensor platform
ESP->>UI : Update UI via helper functions
Note over ESP,UI : Updates are reactive; no polling needed for mapped entities
HA->>ESP : Call service (e.g., tab5_maj_calendrier_mois)
ESP->>UI : Render calendar popup with payload
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)
- [tab5-api-logic.yaml:486-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L486-L529)

## Detailed Component Analysis

### Placeholder system and naming conventions
- Placeholders are defined in user_entities.yaml and consumed via ${key} syntax in ESPHome YAML.
- Naming convention:
  - entity_tracker_*: device presence or media player used as presence indicators
  - entity_light_*: lights or light groups
  - entity_climate_*: climate devices
  - entity_temp_* / entity_hum_*: temperature/humidity sensors
  - entity_plante_*: plant moisture sensors (up to 5)
  - entity_plante_*_ec/_lux/_temp/_bat: detailed metrics per plant sensor
  - entity_primary_active: boolean flag gating push automations
  - entity_push_automation: automation ID used by push workflows
  - meteo_cell_*: weather card layout parameters

These names are consistent across the example and production files and must be kept unchanged to maintain compatibility with the firmware packages.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

### Required vs optional mappings
- Required for full functionality:
  - Presence/media: entity_tracker_pc, entity_tracker_tv
  - Lights: at least one entity_light_*
  - Climate: entity_climate_* if you want climate controls
  - Sensors: entity_temp_* and entity_hum_* for environment display
  - Plants: up to five entity_plante_* plus detail metrics if you use plant cards
  - System flags: entity_primary_active and entity_push_automation for push workflows
- Optional:
  - Phone battery: entity_phone_battery
  - Plant details: *_ec, *_lux, *_temp, *_bat
  - Weather layout parameters: meteo_cell_*

If a placeholder is not set, the corresponding ESPHome entity will fail to resolve during build or show unavailable at runtime.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)

### Relationship between user entities and ESPHome device configuration
- Resolution:
  - tab5-ha-hmi.yaml includes user_entities.yaml as substitutions.
  - Packages reference substitutions via ${entity_xxx} in entity_id fields.
- Validation:
  - ESPHome validates entity existence when connecting to Home Assistant. If an entity_id is invalid or unavailable, the sensor remains unavailable and logs may indicate connection or resolution issues.
- Runtime behavior:
  - On value changes, ESPHome triggers on_value lambdas that call UI helpers to update labels, icons, and colors.

```mermaid
flowchart TD
Start(["Firmware Boot"]) --> IncludeSubs["Include substitutions from user_entities.yaml"]
IncludeSubs --> BuildEntities["Build ESPHome entities with entity_id: ${...}"]
BuildEntities --> ConnectHA["Connect to Home Assistant API"]
ConnectHA --> Validate{"Entity IDs valid?"}
Validate --> |No| LogError["Log unavailable/missing entity"]
Validate --> |Yes| Monitor["Monitor entity states"]
Monitor --> UpdateUI["Update UI via helpers"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)

**Section sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)

### Common entity types and configuration options

- Climate
  - Placeholder: entity_climate_salon
  - Usage: ESPHome text/sensor entities read climate state; UI updates via services like tab5_maj_clim
  - Options typically include HVAC mode, preset, fan mode, swing mode, target temperature, current temperature
  - The firmware stores modes in globals and recolors UI accordingly

- Light
  - Placeholders: entity_light_chambre, entity_light_salon, entity_light_bureau
  - Usage: ESPHome binary_sensor tracks on/off; attribute brightness tracked separately
  - UI updates via update_light_card_ui and brightness sync helpers

- Cover
  - Not directly mapped via user_entities.yaml in this repository. Shutter state updates are pushed via API service tab5_maj_volet_etat rather than direct entity mapping.

- Sensor
  - Placeholders: entity_temp_salon, entity_hum_salon, entity_temp_chambre, entity_hum_chambre, entity_temp_plante
  - Plant sensors: entity_plante_1..5 and detail metrics *_ec, *_lux, *_temp, *_bat
  - Usage: ESPHome sensors subscribe to values and update UI with color-coded indicators

- Calendar
  - Integration via Home Assistant scripts that query calendars and push results to ESPHome services tab5_maj_calendrier_mois and tab5_maj_calendrier_jour

- WiFi credentials
  - Not defined in user_entities.yaml. WiFi credentials are managed via secrets.yaml and ESPHome network configuration outside the scope of entity mapping.

**Section sources**
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5-sensors-domotique.yaml:191-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L191-L410)
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)
- [tab5-calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)

### Data flows and processing logic

- Entity state flow:
  - Home Assistant entity changes trigger ESPHome sensor on_value callbacks
  - Callbacks call helper functions to update LVGL widgets (labels, icons, colors)
  - Brightness attributes are monitored separately for light popups

- Push flow (calendar):
  - Home Assistant script aggregates events from multiple calendars
  - Script calls ESPHome service with payload (codes, heures, details)
  - Firmware parses payload and renders calendar popup

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome"
participant UI as "LVGL UI"
HA->>ESP : esphome.tab5_ha_hmi_tab5_maj_calendrier_mois(annee, mois, codes, heures, details)
ESP->>ESP : cal_store_month_data(...)
ESP->>UI : Render month grid with codes/heures/details
Note over ESP,UI : Popup opens instantly due to pre-fetched data
```

**Diagram sources**
- [tab5-calendar.yaml:120-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L133)
- [tab5-api-logic.yaml:486-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L486-L529)

**Section sources**
- [tab5-sensors-domotique.yaml:78-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L189)
- [tab5-api-logic.yaml:486-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L486-L529)

## Dependency Analysis
- tab5-ha-hmi.yaml depends on user_entities.yaml for substitutions
- tab5-sensors-domotique.yaml depends on substitutions for entity_id resolution
- tab5-api-logic.yaml depends on Home Assistant automations/scripts to call services
- HomeAssistant_Config/packages/tab5_calendar.yaml depends on ESPHome services to push calendar data

```mermaid
graph LR
U["user_entities.yaml"] --> H["tab5-ha-hmi.yaml"]
H --> S["tab5-sensors-domotique.yaml"]
H --> A["tab5-api-logic.yaml"]
CA["tab5_calendar.yaml"] --> A
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)
- [tab5-api-logic.yaml:39-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L39-L529)
- [tab5-calendar.yaml:120-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L133)

**Section sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)
- [tab5-api-logic.yaml:39-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L39-L529)
- [tab5-calendar.yaml:120-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L133)

## Performance Considerations
- Use minimal entity mappings to reduce network traffic and parsing overhead
- Prefer attribute monitoring (e.g., brightness) only when necessary
- Pre-fetch calendar data to avoid latency on popup open
- Keep user_entities.yaml concise and accurate to prevent unnecessary retries on invalid entities

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Entity mapping issues
- Symptom: UI does not reflect entity state or shows unavailable
- Causes:
  - Placeholder not set in user_entities.yaml
  - Entity ID changed in Home Assistant
  - Entity unavailable due to integration issues
- Actions:
  - Verify placeholder exists and points to a valid entity
  - Check Home Assistant entity registry for correct IDs
  - Ensure OTA deployment after changing user_entities.yaml

**Section sources**
- [user_entities.example.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L12)
- [tab5-sensors-domotique.yaml:78-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L78-L155)

### Validation errors
- Symptom: Build or runtime errors indicating missing or invalid entity IDs
- Causes:
  - Typo in placeholder key
  - Incorrect entity type (e.g., using a switch where a light is expected)
- Actions:
  - Cross-check placeholder names against user_entities.example.yaml
  - Validate entity types in Home Assistant

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)

### Connection problems between Home Assistant and device
- Symptom: Device online but no data updates; weather/planning/climate not refreshing
- Causes:
  - API connection timeout or lost client
  - Shared condition flag disabled in Home Assistant automations
- Actions:
  - Check ESPHome API connection status and reboot timeout settings
  - Verify shared condition flags in push automations are enabled
  - Manually trigger push automation once to restore updates

**Section sources**
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [troubleshooting.md:23-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L30)

### Debugging techniques
- Insert debug markers directly into Home Assistant automations to observe failing steps
- Use input_text.set_value or similar low-cost side effects to capture intermediate values
- Remove debug markers after confirming fixes

**Section sources**
- [debugging.md:18-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L18-L30)

## Conclusion
The Tab5 integration relies on a clean separation between configuration and logic through substitution-based entity mapping. By centralizing entity IDs in user_entities.yaml, you can adapt the firmware to different installations without modifying core packages. Understanding the relationship between placeholders, ESPHome entities, and Home Assistant automations enables reliable operation and efficient troubleshooting. Always validate entity IDs, ensure API connectivity, and use targeted debugging techniques to resolve issues quickly.

[No sources needed since this section summarizes without analyzing specific files]