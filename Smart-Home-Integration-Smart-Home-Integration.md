# Smart Home Integration

<cite>
**Referenced Files in This Document**
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5_tv.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the push-only smart home integration between Home Assistant and the Tab5 device. The device never polls; instead, Home Assistant automations detect state changes and push updates to the device via ESPHome API services. The firmware is reactive: it exposes service handlers that parse payloads and update UI components. Entity mappings are centralized in user_entities.yaml, while service handlers live in tab5-api-logic.yaml. Template sensors pre-process data on the Home Assistant side to keep firmware logic minimal and within memory constraints.

The system supports real-time synchronization for weather, climate control, lighting, plants, TV remote, roller shutters, calendar events, alerts, and system status. It includes debouncing strategies to minimize network traffic and robust error handling for network interruptions.

## Project Structure
The integration spans two main areas:
- Home Assistant configuration: automations, scripts, templates, and packages that prepare and push data.
- Device-side ESPHome configuration: API services that receive and render updates.

```mermaid
graph TB
HA["Home Assistant"]
AUT["Automations<br/>and Scripts"]
TPL["Template Sensors"]
PKG["Packages<br/>(calendar, alerts, health, tv)"]
ESPAPI["ESPHome API Services<br/>(tab5_maj_*)"]
FW["Firmware UI Logic<br/>(LVGL + C++)"]
ENT["Entity Mapping<br/>(user_entities.yaml)"]
HA --> AUT
AUT --> TPL
AUT --> PKG
AUT --> ESPAPI
TPL --> AUT
PKG --> AUT
ESPAPI --> FW
ENT --> AUT
```

**Diagram sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

## Core Components
- Push-only architecture: Home Assistant detects changes and pushes updates to the device via ESPHome API services. The device remains passive and consumes only what is pushed.
- Service handler contract: Each service (tab5_maj_*) receives a payload and calls firmware functions to update UI elements. Payload formats are strict and must match firmware expectations.
- Entity mapping: user_entities.yaml centralizes entity IDs used by automations and UI components, enabling stable references across integrations.
- Template sensors: Preprocess complex data into compact strings suitable for the device’s limited memory and API constraints.
- Packages: Modular Home Assistant packages handle calendar, alerts, health monitoring, and TV app launching with robust error handling and performance considerations.

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)

## Architecture Overview
The integration follows a unidirectional data flow from Home Assistant to the device. Automations trigger on state changes or time patterns, compute payloads using template sensors and scripts, and call ESPHome API services. The firmware parses these payloads and updates LVGL widgets accordingly. Health checks monitor connection status and alert when pushes stop.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant AUT as "Automation"
participant TPL as "Template Sensor"
participant ESP as "ESPHome API"
participant FW as "Firmware UI"
HA->>AUT : State change detected
AUT->>TPL : Compute payload
TPL-->>AUT : Compact string
AUT->>ESP : Call tab5_maj_* service
ESP->>FW : Parse payload and update UI
FW-->>HA : No response (push-only)
```

**Diagram sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)

## Detailed Component Analysis

### Push-Only Architecture
The device never requests its own state. All data flows one-directionally from Home Assistant to the device via ESPHome API services. This minimizes CPU and network usage when no changes occur. If an automation fails to fire, the screen may become stale without error, mitigated by guard automations and continue-on-error patterns.

```mermaid
flowchart TD
Start(["State Change"]) --> Check["Check Primary Active"]
Check --> |Off| Stop["No Push"]
Check --> |On| Compute["Compute Payload"]
Compute --> Push["Call ESPHome Service"]
Push --> Update["Update Firmware UI"]
Update --> End(["Done"])
```

**Diagram sources**
- [0001-push-only-zero-polling.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L9-L17)
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

### Service Handler Configuration
Service handlers in tab5-api-logic.yaml define the contract between Home Assistant and the device. Each handler receives variables, parses payloads, and updates UI components. Handlers include:
- Weather forecasts (hourly and daily bulk updates)
- Climate control state
- Weather alerts and probabilities
- Rain intensity visualization
- Calendar month and day details
- HA alerts and dismiss actions
- Voice assistant responses

```mermaid
classDiagram
class ServiceHandlers {
+tab5_maj_previsions_heures_bulk(payload)
+tab5_maj_previsions_jours_bulk(payload)
+tab5_maj_volet_etat(etat_physique)
+tab5_maj_clim(target, current, mode, preset, fan, swing)
+tab5_maj_alerte_meteo_france(payload)
+tab5_maj_probabilites(uv, gel, neige)
+tab5_maj_meteo_actuelle(condition, temperature, humidite)
+tab5_maj_pluie_1h(index_5mn, intensite)
+tab5_maj_info_texte(texte, couleur, meteo_id)
+tab5_assist_reponse(texte, image_url)
+tab5_maj_alertes_ha_bulk(payload)
+tab5_maj_rdv_prochains(payload)
+tab5_maj_calendrier_mois(annee, mois, codes, heures, details)
+tab5_maj_calendrier_jour(date, payload)
}
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)

**Section sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)

### Entity Mapping System
user_entities.yaml centralizes entity IDs for devices and sensors. This enables consistent references across automations and UI components. Examples include:
- Light entities for different rooms
- Climate control entity
- Plant moisture sensors
- TV remote entity
- Tracker entities for devices

```mermaid
graph LR
ENT["user_entities.yaml"]
LIGHT["Light Entities"]
CLIMATE["Climate Entity"]
PLANTS["Plant Sensors"]
TV["TV Remote"]
TRACKERS["Device Trackers"]
ENT --> LIGHT
ENT --> CLIMATE
ENT --> PLANTS
ENT --> TV
ENT --> TRACKERS
```

**Diagram sources**
- [user_entities.yaml:6-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L6-L67)

**Section sources**
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

### Template Sensor Implementations
Template sensors preprocess complex data into compact strings suitable for the device. The example shows how to compute the next rain phrase, including timing and intensity mapping. This keeps firmware logic simple and avoids exceeding API character limits.

```mermaid
flowchart TD
Input["Weather Data"] --> Process["Template Processing"]
Process --> Map["Map Intensity Terms"]
Map --> TimeCalc["Calculate Delay"]
TimeCalc --> Output["Compact String"]
Output --> Push["Push to Device"]
```

**Diagram sources**
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)

**Section sources**
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)

### Real-Time Data Synchronization Patterns
The system uses multiple automation patterns for real-time synchronization:
- Main updater automation triggers on weather, climate, calendar, and connection events
- Lightweight alerts automation handles quick updates without full refresh
- Specific automations for roller shutters and presence detection
- Debouncing through delays and queued modes to prevent network saturation

```mermaid
sequenceDiagram
participant TRIG as "Trigger"
participant AUT1 as "Main Automation"
participant AUT2 as "Alerts Automation"
participant DEV as "Device"
TRIG->>AUT1 : State change
AUT1->>DEV : Full refresh (weather, climate, calendar)
TRIG->>AUT2 : Alert change
AUT2->>DEV : Quick update (alerts only)
```

**Diagram sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)

**Section sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)

### Debouncing Mechanisms
The system implements several debouncing strategies:
- Delays between service calls to avoid TCP socket saturation
- Queued automation modes to prevent overlapping executions
- Time-based throttling for frequent updates
- Conditional execution based on device state

**Section sources**
- [automations_examples.yaml.example:13-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L13-L23)
- [tab5-alerts.yaml:15-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L46)

### Error Handling for Network Interruptions
Robust error handling includes:
- Continue-on-error flags on all service calls
- Guard conditions for entity existence
- Health monitoring automations for connection status
- Fallback mechanisms for unavailable entities
- Graceful degradation when external APIs fail

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [automations_examples.yaml.example:19-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L19-L23)

### Common Integrations

#### Climate Control
Climate control updates include target temperature, current temperature, HVAC mode, preset mode, fan mode, and swing mode. The system uses optimistic updates and recoloring scripts for visual feedback.

**Section sources**
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [automations_examples.yaml.example:147-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L157)

#### Lighting
Light entities are mapped in user_entities.yaml and can be controlled through standard Home Assistant automations. The system supports multiple lights per room with stable entity references.

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

#### Plants
Plant monitoring includes moisture, conductivity, illuminance, temperature, and battery levels for multiple sensors. The system provides detailed plant health information through popup interfaces.

**Section sources**
- [user_entities.yaml:28-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L28-L62)

#### TV Remote
The TV integration uses REST commands to launch applications directly on Samsung TVs. It includes a catalog of application IDs and handles physical input switching through remote key sequences.

**Section sources**
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

#### Roller Shutters
Roller shutter updates track physical state (open, closed, moving) and update UI indicators accordingly. The system integrates with motion detection to show active movement states.

**Section sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)
- [automations_examples.yaml.example:158-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L168)

### Automation Patterns

#### Weather Data Push
Weather data includes current conditions, hourly forecasts, daily forecasts, and rain probability. The system processes this data in chunks to optimize network usage and display rendering.

**Section sources**
- [automations_examples.yaml.example:48-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L146)

#### Calendar Events
Calendar integration combines multiple sources (work, holidays, family, birthdays) into a unified view. The system computes bitmasks for each day and provides detailed event information on demand.

**Section sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)

#### Alerts and System Status
Alerts include weather warnings, system updates, and device problems. The system provides dismissal functionality and maintains a history of dismissed alerts.

**Section sources**
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)

## Dependency Analysis
The system has clear dependency relationships between components:
- Automations depend on template sensors for data preprocessing
- Service handlers depend on firmware globals for state management
- Health monitoring depends on device diagnostics
- Calendar processing depends on multiple calendar sources

```mermaid
graph TB
AUT["Automations"]
TPL["Template Sensors"]
SVC["Service Handlers"]
GLOB["Global Variables"]
HEAL["Health Monitoring"]
CAL["Calendar Processing"]
AUT --> TPL
AUT --> SVC
SVC --> GLOB
HEAL --> AUT
CAL --> AUT
```

**Diagram sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Performance Considerations
Key performance optimizations include:
- Push-only architecture eliminates polling overhead
- Bulk updates reduce network calls (e.g., 15 days in one call)
- Chunked processing prevents UI freezing
- Debouncing through delays and queued modes
- Efficient payload formatting to minimize transmission size
- Selective updates for frequently changing data

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and solutions:

### Connection Issues
- ESPHome API connections exhausted due to lingering CLI sessions
- Device reboots when Home Assistant is unreachable (reboot timeout)
- Wi-Fi co-processor failures after OTA requiring power cycle

### Entity Mapping Problems
- Incorrect entity IDs causing silent failures
- Missing template sensor definitions
- Inconsistent entity references across configurations

### Update Delivery Failures
- Primary instance inactive blocking all pushes
- Calendar/weather API failures breaking automation chains
- Network interruptions during bulk updates

**Section sources**
- [troubleshooting.md:13-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L212)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Conclusion
The smart home integration provides a robust, efficient push-only architecture for real-time device updates. By centralizing entity mappings, implementing comprehensive error handling, and optimizing network usage, the system maintains responsiveness while minimizing resource consumption. The modular design allows for easy extension with new integrations while maintaining stability and performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Reference
- Service handler contracts and payload formats
- Entity mapping examples
- Template sensor patterns
- Automation best practices

[No sources needed since this section provides general guidance]