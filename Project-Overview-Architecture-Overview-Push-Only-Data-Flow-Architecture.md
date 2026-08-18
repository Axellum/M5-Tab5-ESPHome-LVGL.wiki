# Push-Only Data Flow Architecture

<cite>
**Referenced Files in This Document**
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the Tab5 push-only data flow architecture that eliminates device-side polling. In this design, Home Assistant detects state changes and pushes updates to the device via ESPHome API services named with the tab5_maj_* pattern. The firmware is purely reactive: it does not poll for changes, which reduces CPU usage and network overhead significantly. Updates are event-driven and real-time, triggered only when relevant states change.

The service endpoint pattern centralizes all incoming updates in a single ESPHome configuration file where each feature has dedicated update services (for example, climate, weather, forecasts, alerts, calendar). Each service handler receives a payload and delegates processing to C++ lambda functions that safely update the UI without crashing during boot or connection loss.

Error handling and resilience are implemented on both sides:
- Home Assistant automations use continue_on_error and guard conditions so one failing push does not block others.
- The device maintains last known states and remains useful during Home Assistant outages. A reboot timeout prevents “zombie” devices while avoiding unnecessary reboots during long HA maintenance windows.

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [architecture.md:172-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L172-L183)

## Project Structure
The push-only architecture spans two main areas:
- Home Assistant side: automations detect state changes and call ESPHome services to push data to the device.
- Device side: ESPHome defines api: services handlers that receive payloads and update LVGL UI through safe C++ lambdas.

```mermaid
graph TB
HA["Home Assistant"] --> |State change detected| Auto["Automation"]
Auto --> |Service call| ESPAPI["ESPHome API Services<br/>tab5_maj_*"]
ESPAPI --> Lambda["Lambda Handlers"]
Lambda --> CPP["C++ Update Functions"]
CPP --> LVGL["LVGL UI Updates"]
```

**Diagram sources**
- [automations_examples.yaml.example:25-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L48)
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)
- [architecture.md:172-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L172-L183)

**Section sources**
- [tab5-ha-hmi.yaml:176-185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L185)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)

## Core Components
- Service endpoints: Each feature exposes a dedicated ESPHome service under api: services: with a tab5_maj_* naming convention. Examples include climate updates, weather alerts, bulk forecasts, rain bars, info text, calendar month/day details, and assistant responses.
- Payload contracts: Services accept string payloads or typed variables (target, current, mode, preset, fan, swing, etc.). Bulk payloads use delimited strings parsed by C++ functions.
- Lambda handlers: YAML lambdas validate inputs, parse payloads, and call C++ functions to update UI components safely.
- Globals and context: Shared globals track current page, climate state, alert visibility, calendar view state, and other cross-cutting UI state.

Key responsibilities:
- Home Assistant automations trigger on entity state changes and call the appropriate service with prepared payloads.
- Device-side handlers ensure LVGL updates occur only after boot completion and when connected, preventing crashes and stale rendering.

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:305-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L385)
- [tab5-api-logic.yaml:426-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L527)
- [tab5-globals.yaml:12-147](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L147)

## Architecture Overview
The system follows a strict one-directional data flow: Home Assistant pushes updates; the device never requests its own state. This eliminates polling cycles and minimizes Wi-Fi radio wake-ups.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Auto as "Automation"
participant API as "ESPHome API Services"
participant Lambda as "Lambda Handler"
participant CPP as "C++ Update Function"
participant UI as "LVGL UI"
HA->>Auto : State change detected
Auto->>API : esphome.tab5_maj_* call
API->>Lambda : Parse payload and validate
Lambda->>CPP : Call update function
CPP->>UI : Safe LVGL update
UI-->>HA : Screen reflects latest state
```

**Diagram sources**
- [automations_examples.yaml.example:25-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L48)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [architecture.md:172-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L172-L183)

## Detailed Component Analysis

### Service Endpoint Pattern
Each feature has a dedicated service endpoint under api: services:. The naming convention uses tab5_maj_* to indicate “update” operations pushed from Home Assistant.

Examples:
- Climate: tab5_maj_clim accepts target, current, mode, preset, fan, swing and updates climate UI and colors.
- Weather alerts: tab5_maj_alerte_meteo_france parses pipe-delimited fields and updates alert icons and date color.
- Forecasts: tab5_maj_previsions_heures_bulk and tab5_maj_previsions_jours_bulk parse semicolon-delimited payloads and refresh forecast cards.
- Rain graph: tab5_maj_pluie_1h updates individual bars and sets has_rain global.
- Info panel: tab5_maj_info_texte updates central info banner with color and dismiss ID.
- Calendar: tab5_maj_calendrier_mois and tab5_maj_calendrier_jour store and render calendar data.
- Assistant response: tab5_assist_reponse renders Markdown and optional image in assistant popup.

```mermaid
flowchart TD
Start(["Service Received"]) --> Validate["Validate Variables"]
Validate --> Parse{"Payload Type?"}
Parse --> |Bulk String| Split["Split Delimited Fields"]
Parse --> |Typed Vars| MapVars["Map to Local Variables"]
Split --> Update["Call C++ Update Function"]
MapVars --> Update
Update --> UI["Update LVGL Widgets"]
UI --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:305-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L385)
- [tab5-api-logic.yaml:426-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L527)

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:305-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L385)
- [tab5-api-logic.yaml:426-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L527)

### Home Assistant Automation Triggers
Automations listen for state changes on entities such as weather, climate, calendar, and sensors. When a change occurs, they prepare payloads and call the corresponding ESPHome service.

Key patterns:
- Trigger on entity state changes or time patterns.
- Use continue_on_error to prevent one failure from blocking subsequent pushes.
- Format datetime values explicitly to avoid schema validation failures.
- Use guards like is defined to handle missing template variables gracefully.

Example flows:
- Weather and climate updates trigger a full refresh chain with delays to avoid TCP socket saturation.
- Lightweight alert updates run in a separate automation to minimize latency.
- Shutter state sync triggers a specific service to update shutter UI and motion indicators.

```mermaid
sequenceDiagram
participant Sensor as "Entity"
participant Auto as "Automation"
participant Service as "esphome.tab5_maj_*"
participant Device as "Device UI"
Sensor-->>Auto : State changed
Auto->>Service : Call with payload
Service-->>Device : Update UI
Note over Auto,Service : continue_on_error ensures partial failures do not block other updates
```

**Diagram sources**
- [automations_examples.yaml.example:25-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L48)
- [automations_examples.yaml.example:147-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L167)
- [automations_examples.yaml.example:308-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L308-L399)

**Section sources**
- [automations_examples.yaml.example:25-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L48)
- [automations_examples.yaml.example:147-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L167)
- [automations_examples.yaml.example:308-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L308-L399)

### Device-Side Lambda Processing
Lambda handlers in the ESPHome configuration receive payloads and delegate to C++ functions. They perform:
- Null checks to prevent UI updates before LVGL initialization.
- Parsing of delimited strings using tokenization functions.
- Updating globals and UI elements safely.
- Invoking scripts for reusable multi-step actions.

Important safeguards:
- Check boot_complete and api.connected before LVGL calls.
- Use bounded buffers for large payloads to avoid truncation.
- Update derived UI elements (like page titles) after bulk data changes.

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:305-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L385)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)

### Error Handling and Connection Recovery
Resilience is built into both Home Assistant and device layers:

Home Assistant health package:
- Detects primary instance inactivity and notifies users.
- Detects unexpected reboots by monitoring uptime drops.
- Detects ESPHome API disconnections and warns about failed pushes.

Device-side recovery:
- Reboot timeout prevents zombie devices while allowing long HA outages without cycling reboots.
- Boot sequence waits for API connection and emits a connected event to HA.
- Last known states remain visible during outages; device stays useful offline.

```mermaid
flowchart TD
Start(["System Startup"]) --> WaitAPI["Wait for API Connection"]
WaitAPI --> Connected{"Connected?"}
Connected --> |Yes| Notify["Emit Connected Event"]
Connected --> |No| LogWarn["Log Warning"]
Notify --> Ready["Ready for Push Updates"]
LogWarn --> Ready
Ready --> Monitor["Monitor API Status"]
Monitor --> Offline{"API Disconnected?"}
Offline --> |Yes| Alert["Notify User"]
Offline --> |No| Continue["Continue Normal Operation"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:94-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L109)
- [tab5-health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

**Section sources**
- [tab5-health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-ha-hmi.yaml:94-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L109)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

### Offline Resilience and Last Known States
Because the device never polls, it relies on the last pushed state to display information during Home Assistant outages. The firmware maintains:
- Forecast data cached for current views.
- Calendar month and day details stored locally.
- Alarm and reminder lists persisted on-device to ensure announcements still trigger even if HA goes down between push and scheduled time.

This design ensures the device remains functional as a clock, game console, diagnostics tool, and local alarm system even when Home Assistant is unavailable.

**Section sources**
- [tab5-api-logic.yaml:465-480](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L480)
- [tab5-api-logic.yaml:481-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L527)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

## Dependency Analysis
The push-only architecture creates clear dependencies between Home Assistant automations and device service handlers.

```mermaid
graph LR
HA_Auto["Home Assistant Automations"] --> |Calls| ESP_Services["ESPHome API Services"]
ESP_Services --> |Parses| Cpp_Libs["C++ Update Functions"]
Cpp_Libs --> |Updates| LVGL_UI["LVGL UI Components"]
LVGL_UI --> |Displays| User["User Interface"]
```

**Diagram sources**
- [automations_examples.yaml.example:25-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L48)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [architecture.md:172-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L172-L183)

**Section sources**
- [automations_examples.yaml.example:25-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L48)
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [architecture.md:172-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L172-L183)

## Performance Considerations
The push-only design delivers significant performance benefits:
- CPU usage stays near zero when no state changes occur because the device never initiates polling cycles.
- Network overhead is minimized since Wi-Fi radio wake-ups only happen when Home Assistant pushes updates.
- Delays between service calls prevent TCP socket saturation when multiple updates are sent together.
- Bulk payloads reduce the number of service calls by packing multiple data points into a single message.

These optimizations make the system suitable for always-on embedded devices with limited resources.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their resolutions:

Weather, planning, or climate data missing while device appears online:
- Root cause: Push automations gated behind a shared boolean helper that was stuck off.
- Fix: Enable the helper and the guard automation that resets it on HA boot.

Unexpected device reboots during HA downtime:
- Root cause: ESPHome reboot_timeout too short caused cycling reboots when HA was unreachable.
- Fix: Increase reboot_timeout to allow longer outages without cycling.

Black screen after software reboot:
- Root cause: Display reset pin wired through I2C GPIO expander needs settle time.
- Fix: Add blocking delay before display reset sequence.

OTA causing black screen and network loss:
- Root cause: Wi-Fi co-processor link failed to come up after software reboot.
- Fix: Perform full power cycle to reset both P4 and C6 processors.

Connection exhaustion:
- Root cause: Open ESPHome CLI sessions hold connections indefinitely.
- Fix: Close CLI sessions and kill orphaned processes.

**Section sources**
- [troubleshooting.md:23-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L30)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)

## Conclusion
The Tab5 push-only data flow architecture eliminates device-side polling by making Home Assistant responsible for detecting state changes and pushing updates to the device. This design reduces CPU usage and network overhead while providing real-time synchronization through an event-driven model.

The service endpoint pattern centralizes all incoming updates in ESPHome with dedicated tab5_maj_* services for each feature. Lambda handlers process payloads safely and update the UI through robust C++ functions that guard against null pointers and incomplete initialization.

Error handling and resilience are implemented across both layers: Home Assistant automations use continue_on_error and guards to prevent cascading failures, while the device maintains last known states and remains useful during outages. The reboot timeout balances anti-zombie protection with tolerance for long maintenance windows.

This architecture demonstrates how embedded devices can achieve efficient, reliable, and responsive user interfaces by shifting polling logic to the cloud or server side and treating the device as a pure consumer of push updates.

[No sources needed since this section summarizes without analyzing specific files]