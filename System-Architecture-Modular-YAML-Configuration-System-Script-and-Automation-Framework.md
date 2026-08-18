# Script and Automation Framework

<cite>
**Referenced Files in This Document**
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [scripts_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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

## Introduction
This document explains the script and automation framework that powers the Tab5 device’s user interface and its integration with Home Assistant. It focuses on:
- Reusable ESPHome scripts for complex, multi-step operations (debounce, UI orchestration, voice assistant flows, calendar, lighting, climate).
- The execution model of scripts, parameter passing, error handling, and restart modes.
- How Home Assistant automations push data to the device via a defined API contract and how the device responds by updating the UI.
- Common automation patterns, debugging techniques, and performance optimization strategies for reliable, responsive operation under real-world conditions.

## Project Structure
The framework spans two layers:
- Device-side (ESPHome): reusable scripts and an API service layer that updates the UI based on incoming payloads.
- Host-side (Home Assistant): automations that gather data from external services (weather, calendar, system health) and push it to the device using the device’s API services.

```mermaid
graph TB
subgraph "Home Assistant"
A["Automations<br/>push weather/calendar/alerts"]
B["Scripts called by device<br/>(e.g., tab5_calendrier_mois)"]
H["Health checks<br/>(disconnections, reboots)"]
end
subgraph "Device (ESPHome)"
C["API Services<br/>(tab5_maj_*)"]
D["Reusable Scripts<br/>(tab5_scripts)"]
E["UI / LVGL Updates"]
end
A --> |esphome.* services| C
C --> D
D --> E
C --> |calls| B
H --> A
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)

**Section sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)

## Core Components
- Reusable ESPHome scripts: Centralized sequences for debouncing inputs, orchestrating UI transitions, managing voice assistant state, calendar rendering, light/climate control, and game open/close flows.
- Device API services: Typed variables and lambda handlers that parse payloads and update UI components consistently.
- Home Assistant automations: Push-only updates that aggregate external data and call device services with well-defined payloads.
- Global state: Shared variables that coordinate behavior across scripts, services, and UI components.

Key responsibilities:
- Debounce volume, brightness, and temperature changes to reduce network calls and ensure smooth UX.
- Manage voice assistant lifecycle (start, stop, interrupt, response display).
- Render calendar month/day views with caching and pre-fetching.
- Update central rotator panels (alerts, info, planning) and handle dismiss actions.
- Open/close games and arcade selector while ensuring only one overlay is active.

**Section sources**
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Architecture Overview
The system follows a push-only pattern:
- Home Assistant automations collect data and call device services with payloads.
- Device services parse payloads and update UI through lambdas and reusable scripts.
- Scripts encapsulate complex sequences (delays, conditionals, UI animations) and can be reused across triggers.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant DevAPI as "Device API Services"
participant Scripts as "Reusable Scripts"
participant UI as "LVGL UI"
HA->>DevAPI : Call service with payload
DevAPI->>DevAPI : Parse payload (lambda)
DevAPI->>Scripts : Execute sequence (e.g., render, debounce)
Scripts->>UI : Update widgets, animate, set globals
Scripts-->>DevAPI : Complete
DevAPI-->>HA : Acknowledge (implicit)
```

**Diagram sources**
- [automations_examples.yaml.example:47-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L47-L295)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)

## Detailed Component Analysis

### Reusable Scripts (ESPHome)
- Execution model:
  - Each script has a mode: single or restart. Restart allows interruption and re-execution; single queues or ignores concurrent runs.
  - Parameters are passed via parameters block and consumed in lambdas or subsequent steps.
  - Delays and conditional logic are used to debounce user interactions and manage timing-sensitive operations.
- Examples:
  - Volume debouncing and application: ensures a single media_player.volume_set after a gesture completes and keeps UI consistent.
  - Light brightness debouncing: throttles light.turn_on calls during slider movement.
  - Climate target debouncing: groups rapid taps into a single climate.set_temperature call.
  - Voice assistant flow: start/stop/interrupt, show responses, sync settings, and auto-open/close popups.
  - Calendar: open, navigate months, render month grid, fetch details, and cache management.
  - Game launcher: close all games then open selected game with injected LVGL pointers and fonts.

```mermaid
flowchart TD
Start(["User Interaction"]) --> Debounce["Debounce Delay"]
Debounce --> Apply{"Apply Action?"}
Apply --> |Yes| UpdateUI["Update UI State"]
UpdateUI --> CallHA["Call Home Assistant Service"]
CallHA --> End(["Done"])
Apply --> |No| Wait["Wait for Next Tick"]
Wait --> Debounce
```

**Diagram sources**
- [tab5-scripts.yaml:324-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L398)

**Section sources**
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)

### Device API Services
- Purpose: Define typed variables and parse payloads to update UI consistently.
- Patterns:
  - Bulk payloads use delimited strings parsed in lambdas.
  - Conditional UI updates guard against null pointers and inactive screens.
  - Scripts are executed from services to reuse complex sequences (e.g., recolor climate icons, show vocal response).
- Examples:
  - Weather and forecast updates: parse bulk payloads and refresh daily/hourly forecasts.
  - Climate updates: set targets, modes, presets, fan, swing, and trigger centralized recoloring.
  - Alerts and info text: update banners, colors, and dismiss IDs.
  - Calendar responses: store month/day data and re-render if popup is visible.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Svc as "Service Handler"
participant Scr as "Script"
participant UI as "UI"
HA->>Svc : tab5_maj_clim(target,current,mode,preset,fan,swing)
Svc->>Svc : Parse variables
Svc->>UI : Set labels/values
Svc->>Scr : Execute tab5_clim_recolor
Scr->>UI : Recolor icons based on globals
UI-->>Svc : Updated
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

### Home Assistant Automations
- Push-only updates:
  - Triggered by entity states, time patterns, or events.
  - Use continue_on_error to prevent partial failures from blocking entire flows.
  - Respect TCP socket constraints with delays between blocks and within loops.
- Data aggregation:
  - Combine weather forecasts, calendar events, and system health into compact payloads.
  - Use templates to format strings safely and avoid raw datetime values.
- Example flows:
  - Main updater pushes alerts, current weather, probabilities, rain bars, daily/hourly forecasts, climate state, shutter status, and info text.
  - Lightweight alerts automation pushes only alert/info sections quickly without full scans.
  - Screen presence automation toggles backlight based on device presence.

```mermaid
sequenceDiagram
participant Trg as "Trigger"
participant Aut as "Automation"
participant Dev as "Device API"
participant UI as "Device UI"
Trg->>Aut : State change / time tick
Aut->>Aut : Build payload (templates)
Aut->>Dev : esphome.tab5_ha_hmi_tab5_maj_*
Dev->>UI : Update widgets
UI-->>Aut : Implicit success
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)

**Section sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)

### Parameter Passing and Orchestration
- Parameters:
  - Scripts accept typed parameters (float, bool, int, string) and consume them in lambdas or subsequent steps.
  - Services define variables that are parsed and used to update UI or invoke scripts.
- Orchestration:
  - Scripts chain multiple steps: delays, conditions, UI updates, and Home Assistant service calls.
  - Globals coordinate shared state across scripts and services (e.g., conversation mode, calendar view, system volume).
- Examples:
  - Volume application accepts volume and push_device flags to decide whether to send a device command and to timestamp the last push.
  - Calendar day tap uses cell index to compute date, check cache, and optionally fetch details from Home Assistant.

**Section sources**
- [tab5-scripts.yaml:345-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L345-L368)
- [tab5-scripts.yaml:857-897](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L857-L897)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

### Error Handling and Resilience
- Continue-on-error:
  - Automations use continue_on_error to ensure one failing step does not block others.
- Guards:
  - Lambdas check for null UI pointers and inactive screens before updating.
  - Payload parsing includes safe defaults and buffer limits to avoid truncation.
- Health monitoring:
  - Health automations detect primary instance inactivity, unexpected reboots, and API disconnections, notifying operators to maintain reliability.

**Section sources**
- [automations_examples.yaml.example:47-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L47-L295)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Dependency Analysis
- Coupling:
  - Automations depend on device service names; renaming requires coordinated updates on both sides.
  - Scripts depend on global state and LVGL component IDs; adding new modals requires updates to idle detection lists.
- External integrations:
  - Weather, calendar, and system updates are aggregated in Home Assistant and pushed as payloads.
  - Media players and lights are controlled via Home Assistant services from device scripts.

```mermaid
graph LR
HA_Auto["HA Automations"] --> Dev_Svc["Device Services"]
Dev_Svc --> Dev_Scripts["Device Scripts"]
Dev_Scripts --> HA_Scripts["HA Scripts (calendar, etc.)"]
Dev_Scripts --> HA_Controls["HA Controls (lights, media)"]
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)

**Section sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:8-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L1100)

## Performance Considerations
- Debouncing:
  - Volume, brightness, and climate controls debounce to reduce network calls and improve UX.
- Batch updates:
  - Daily and hourly forecasts are sent as bulk payloads to minimize round trips.
- Delays:
  - Intentional delays between automation blocks and within loops prevent saturating the device’s TCP socket, especially when audio streams are active.
- Caching:
  - Calendar data is cached per month; re-renders occur only when needed, and adjacent months are pre-fetched silently.
- Idle management:
  - Auto-return to main screen and popup closing are managed by intervals to avoid unnecessary UI redraws.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Verify service contracts:
  - Ensure Home Assistant automations call the correct device service names and pass expected payloads.
- Check health automations:
  - Monitor notifications for primary instance inactivity, unexpected reboots, and API disconnections.
- Debugging tips:
  - Use logger entries in scripts to trace execution paths.
  - Validate template outputs in Home Assistant to avoid malformed payloads.
  - Confirm LVGL component IDs exist and are non-null before updates.
- Common issues:
  - Mismatched service names between HA and device will fail silently; keep them synchronized.
  - Raw datetime values in templates can break payloads; always format explicitly.
  - Excessive network calls due to missing debouncing can cause lag or timeouts.

**Section sources**
- [automations_examples.yaml.example:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L1-L23)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

## Conclusion
The Tab5 script and automation framework combines reusable ESPHome scripts with a robust Home Assistant push-only architecture to deliver responsive, resilient UI updates. By centralizing complex sequences, enforcing disciplined parameter passing, and implementing careful error handling and performance optimizations, the system maintains stability and usability even under demanding conditions. Adhering to the documented patterns and contracts ensures seamless integration and easy extensibility as features evolve.