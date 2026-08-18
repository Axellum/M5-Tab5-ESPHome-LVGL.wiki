# API Reference

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
This document is a comprehensive API reference for the ESPHome-based Tab5 HMI. It documents:
- All exposed ESPHome API services (tab5_maj_*) used by Home Assistant to push updates to the device UI
- Home Assistant-facing entities for volume control, current screen management, and screen navigation
- Event bus integration patterns and custom events
- Global variables, configuration parameters, and extension points
- Data schemas for weather payloads, climate states, light configurations, and game states
- Authentication, error handling, rate limiting considerations, and version compatibility notes
- Concrete examples of service calls, event handling, and integration patterns for extending the system

The system follows a push-only paradigm: Home Assistant detects changes and calls ESPHome API services; the firmware parses payloads and updates LVGL in one pass without polling.

**Section sources**
- [architecture.md:11-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L17)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

## Project Structure
The root entry point includes all packages and defines boot behavior. The key packages relevant to this API reference are:
- tab5_api_logic: ESPHome API service handlers that receive payloads and update UI via C++ lambdas
- tab5_ha_controls: Entities exposed to Home Assistant for remote observation/control of the screen
- tab5_globals: Shared global state variables accessed across packages
- tab5_scripts: Reusable scripts for complex actions (debounce, popups, calendar, assistant)
- tab5_lvgl: UI layout and pages (including swipe gestures and central card)
- user_entities: Substitutions mapping HA entity IDs into the firmware

```mermaid
graph TB
HA["Home Assistant"] --> API["ESPHome API Services<br/>tab5_maj_*"]
API --> Logic["API Logic Handlers<br/>(tab5-api-logic.yaml)"]
Logic --> Scripts["Scripts & Lambdas<br/>(tab5-scripts.yaml)"]
Scripts --> Globals["Globals<br/>(tab5-globals.yaml)"]
Scripts --> LVGL["LVGL UI<br/>(tab5-lvgl.yaml)"]
HA --> Controls["HA-facing Entities<br/>(tab5-ha-controls.yaml)"]
Controls --> Scripts
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)
- [tab5-ha-controls.yaml:19-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L108)
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)
- [tab5-lvgl.yaml:10-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L37)

**Section sources**
- [tab5-ha-hmi.yaml:12-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L192)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Core Components
- ESPHome API services: Defined under api.services with names starting with tab5_maj_*. Each service receives typed variables or a string payload and executes lambdas to parse data and update LVGL widgets via C++ functions.
- HA-facing entities: Numbers, text sensors, selects, buttons defined in tab5-ha-controls.yaml expose volume, current screen name, and navigation controls to Home Assistant dashboards.
- Global state: tab5-globals.yaml holds shared variables such as active_page, clim modes, system_volume, has_alerts, and panel indices.
- Scripts: tab5-scripts.yaml provides reusable sequences for debouncing, opening/closing popups, calendar rendering, assistant responses, and central rotator logic.

Key responsibilities:
- API services parse payloads and call C++ helpers to update UI safely (null-guarded).
- Scripts encapsulate multi-step actions and debounce interactions to avoid flooding HA.
- Globals provide a single source of truth for cross-component state.

**Section sources**
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)
- [tab5-ha-controls.yaml:19-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L108)
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)

## Architecture Overview
The system uses a push-only architecture where Home Assistant triggers automations that call ESPHome API services. The firmware processes payloads and updates LVGL directly. Boot sequence initializes hardware, media player, and waits for API connection before emitting a connected event.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant LOGIC as "API Logic Handlers"
participant SCRIPTS as "Scripts/Lambdas"
participant LVGL as "LVGL UI"
HA->>ESP : Call service tab5_maj_* with payload
ESP->>LOGIC : Route to handler (lambda)
LOGIC->>SCRIPTS : Execute script if needed
SCRIPTS->>LVGL : Update labels/widgets
LVGL-->>HA : UI reflects latest state
```

**Diagram sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5-ha-hmi.yaml:66-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L117)

**Section sources**
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [tab5-ha-hmi.yaml:66-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L117)

## Detailed Component Analysis

### ESPHome API Services (tab5_maj_*)
All services are defined under api.services in tab5-api-logic.yaml. They accept variables or a string payload and execute lambdas to parse and update UI.

Service catalog:
- tab5_maj_previsions_heures_bulk
  - Variables: payload (string)
  - Behavior: Parses hourly forecast bulk data and refreshes hourly forecast UI and page title
- tab5_maj_previsions_jours_bulk
  - Variables: payload (string)
  - Behavior: Parses daily forecast bulk data, refreshes daily forecast UI, invalidates alarm planning, updates planning banner
- tab5_maj_volet_etat
  - Variables: etat_physique (string)
  - Behavior: Updates shutter state UI and toggles wake word model based on movement
- tab5_maj_clim
  - Variables: target, current, mode, preset, fan, swing (strings)
  - Behavior: Updates climate popup targets, current temp, modes, and triggers recoloring script
- tab5_maj_alerte_meteo_france
  - Variables: payload (string)
  - Behavior: Parses Météo-France vigilance data and updates alert slots with appropriate colors
- tab5_maj_probabilites
  - Variables: uv, gel, neige (strings)
  - Behavior: Updates rain prediction icon and humidity-based coloring
- tab5_maj_meteo_actuelle
  - Variables: condition, temperature, humidite (strings)
  - Behavior: Updates current weather display and humidity color
- tab5_maj_pluie_1h
  - Variables: index_5mn, intensite (strings)
  - Behavior: Updates 1-hour rain visualization bars and sets has_rain flag
- tab5_maj_info_texte
  - Variables: texte, couleur, meteo_id (strings)
  - Behavior: Updates central info panel text and dismiss tracking
- tab5_maj_reponse_vocale
  - Variables: texte (string)
  - Behavior: Shows vocal response in central panel for 8 seconds
- tab5_assist_reponse
  - Variables: texte, image_url (string)
  - Behavior: Displays rich assistant response with optional image and opens assistant popup
- tab5_maj_alertes_ha_bulk
  - Variables: payload (string)
  - Behavior: Parses Home Assistant alerts and updates up to 4 alert slots
- tab5_maj_planning
  - Variables: ligne1, ligne2 (strings)
  - Behavior: Updates planning banner (legacy compatibility)
- tab5_maj_rdv_prochains
  - Variables: payload (string)
  - Behavior: Stores upcoming appointments and updates next appointment sensor
- tab5_maj_calendrier_mois
  - Variables: annee, mois, codes, heures, details (strings)
  - Behavior: Stores monthly calendar data and renders if popup is open
- tab5_maj_calendrier_jour
  - Variables: date, payload (string)
  - Behavior: Renders day detail for calendar popup if visible and matching date

Payload formats:
- Bulk forecasts use semicolon-delimited strings with structured fields per time slot
- Météo-France alerts use pipe-delimited fields for multiple weather conditions
- Calendar data uses hex codes for day types, time ranges, and detailed descriptions

Expected responses:
- Services do not return values; they trigger UI updates through LVGL widget modifications
- Some services trigger side effects like alarm invalidation or wake word model toggling

**Section sources**
- [tab5-api-logic.yaml:39-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L39-L529)

### Home Assistant-Facing Entities
The following entities are exposed to Home Assistant for remote control and monitoring:

Volume Control:
- number.tab5_volume_pct
  - Type: Template number (0-100%)
  - Read: Returns system_volume * 100
  - Write: Calls tab5_volume_apply script with normalized volume
  - Behavior: Debounces volume changes and syncs UI widgets

Current Screen Management:
- text_sensor.tab5_screen_name
  - Type: Template text sensor
  - Read: Reports currently displayed screen (home, games, popups, console)
  - Priority: Checks overlay layers first, then dashboard panels

Screen Navigation:
- select.tab5_goto_screen
  - Type: Template select with predefined options
  - Options: Home, Voice Assistant, Calendar, Alarm, Climate, Plants, TV Remote, System Console
  - Behavior: Closes games if needed, navigates to target screen, resets activity timer

Calendar Refresh:
- button.tab5_reload_calendar
  - Type: Template button
  - Action: Prefetches current and next month calendar data

**Section sources**
- [tab5-ha-controls.yaml:19-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L236)

### Event Bus Integration
Custom events:
- esphome.tab5_connected
  - Emitted when device successfully connects to Home Assistant API during boot
  - Used by health monitoring automations to detect connectivity

Event flow:
- Device boots and waits for API connection
- Once connected, emits esphome.tab5_connected event
- Health monitoring can subscribe to this event for status tracking

**Section sources**
- [tab5-ha-hmi.yaml:94-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L109)
- [tab5_health.yaml:137-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L137-L176)

### Global Variables and Configuration
Key globals used across components:
- active_page: Current main page index
- clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode: Climate control state
- system_volume, system_muted: Audio control state
- has_alerts, has_rain, has_info: Central panel content flags
- ha_alert_id_0..3, has_ha_alert_0..3: Individual alert tracking
- forecast_page_index: Weather forecast page selection
- assist_popup_open, assist_text_size: Voice assistant popup state
- cal_view_year, cal_view_month, cal_detail_date: Calendar popup state
- alarm-related globals: ringing state, scheduling, and skip logic

Configuration parameters:
- Entity substitutions from user_entities.yaml map HA entities into firmware
- API encryption key configured via secrets
- Reboot timeout set to prevent zombie devices

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [tab5-api-logic.yaml:13-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L13-L37)

### Data Schemas

Weather Payloads:
- Hourly forecast: Semicolon-delimited string with time, temperature, probability, and icon data
- Daily forecast: Semicolon-delimited string with day name, condition, min/max temperatures, and work hours
- Météo-France alerts: Pipe-delimited string with 11 fields covering wind, flood, storms, rain, snow, cold, waves, heat, avalanches

Climate States:
- target: Target temperature as string (parsed to float)
- current: Current temperature as string (parsed to float)  
- mode: HVAC mode (cool, heat, dry, fan_only, off)
- preset: Preset mode (eco, away, boost, none)
- fan: Fan mode (auto, low, quiet, etc.)
- swing: Swing mode (off, vertical, horizontal, both, windnice)

Light Configurations:
- Brightness: 0-255 integer value from HA light entity
- State: on/off boolean
- Entity ID: Mapped from user_entities.yaml substitutions

Game States:
- Game-specific state managed within isolated namespaces (Marble, Arkanoid, Pinball, Lode, Go, Trivia, Draughts, Chess)
- Each game maintains its own NVS persistence and LVGL state
- No direct API exposure for game state management

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [user_entities.example.yaml:18-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L75)

### Authentication Methods
- ESPHome API encryption using key from !secret api_encryption_key
- Connection authentication handled by ESPHome framework
- No additional application-level authentication implemented

### Error Handling Patterns
- Null checks before LVGL operations to prevent crashes during boot or disconnection
- Graceful degradation when HA is unavailable (device remains functional offline)
- Health monitoring automations detect and alert on various failure scenarios
- Service handlers include defensive programming with early returns for null pointers

### Rate Limiting Considerations
- Volume changes debounced at 150ms to prevent flooding HA
- Light brightness changes debounced at 200ms  
- Climate temperature changes debounced at 250ms
- Push automation pacing: 1 second between service blocks, 150ms between items in loops
- Prevents TCP stack exhaustion when combined with I2S audio streaming

### Version Compatibility Notes
- Minimum ESPHome version: 2026.7.0 required for official ST7123 driver and audio features
- Backward compatibility maintained for legacy services like tab5_maj_planning
- Entity ID mappings externalized to user_entities.yaml for easy adaptation

**Section sources**
- [tab5-api-logic.yaml:13-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L13-L37)
- [tab5-ha-hmi.yaml:12-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L15)
- [tab5-scripts.yaml:324-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L398)
- [architecture.md:206-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L206-L221)

## Dependency Analysis
Component relationships show clear separation of concerns:
- API services depend on C++ functions for safe UI updates
- Scripts coordinate between globals, LVGL, and HA services
- UI components remain declarative while logic moves to YAML lambdas and C++
- Health monitoring depends on device state entities

```mermaid
graph TD
API["API Services"] --> CPP["C++ Functions"]
API --> SCRIPTS["YAML Scripts"]
SCRIPTS --> GLOBALS["Global Variables"]
SCRIPTS --> LVGL["LVGL Widgets"]
SCRIPTS --> HA["Home Assistant Services"]
HEALTH["Health Monitoring"] --> STATE["Device State"]
STATE --> API
```

**Diagram sources**
- [tab5-api-logic.yaml:45-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L45-L529)
- [tab5-scripts.yaml:324-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L398)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [tab5-api-logic.yaml:45-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L45-L529)
- [tab5-scripts.yaml:324-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L398)

## Performance Considerations
- Push-only architecture eliminates polling overhead
- Bulk payload processing reduces network calls and UI redraws
- LVGL animations optimized with shorter durations and reduced amplitudes
- Memory-efficient style definitions using global references instead of per-widget allocations
- Adaptive IMU polling reduces CPU usage when no tilt-controlled games are active
- Pre-allocated LVGL pools in games eliminate heap allocation during gameplay

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and solutions:
- Device appears frozen: Check if push automations are disabled (is_primary_active)
- API connection failures: Monitor esphome.tab5_connected event and health notifications
- Volume inconsistencies: Ensure tab5_volume_apply script is used consistently across all volume controls
- Calendar not updating: Verify SNTP time synchronization and calendar prefetch scripts
- Games not closing properly: Use tab5_games_close_all script before opening new games

Health monitoring automations provide:
- Primary instance inactive detection (5+ minutes)
- Unexpected reboot detection via uptime monitoring
- API disconnection alerts (2+ minutes)

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-scripts.yaml:9-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L9-L31)

## Conclusion
The Tab5 HMI implements a robust push-only architecture with well-defined API services, comprehensive Home Assistant integration, and careful attention to performance and reliability. The modular design allows for easy extension while maintaining stability through defensive programming and health monitoring.

Key strengths:
- Clear separation between API layer, business logic, and UI presentation
- Comprehensive error handling and graceful degradation
- Efficient resource usage through bulk processing and optimized animations
- Extensible architecture supporting custom functionality through scripts and C++ extensions

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Service Calls

Weather Forecast Update:
```yaml
service: esphome.tab5_maj_previsions_jours_bulk
data:
  payload: "0;Soleil;27;14;1;Nuageux;24;12;2;Pluie;19;11;..."
```

Climate Control Update:
```yaml
service: esphome.tab5_maj_clim
data:
  target: "21.5"
  current: "19.2" 
  mode: "cool"
  preset: "none"
  fan: "auto"
  swing: "stop"
```

Volume Control:
```yaml
service: number.set_value
target:
  entity_id: number.tab5_volume_pct
data:
  value: 75
```

Screen Navigation:
```yaml
service: select.select_option
target:
  entity_id: select.tab5_goto_screen
data:
  option: "Calendrier"
```

### Extension Points
- Custom API services: Add new tab5_maj_* services following existing patterns
- Script extensions: Create reusable scripts in tab5-scripts.yaml for complex workflows
- UI components: Add new LVGL components following the declarative pattern
- Global state: Extend tab5-globals.yaml for new shared variables
- Health monitoring: Add new automations in HomeAssistant_Config/packages for custom health checks

**Section sources**
- [tab5-api-logic.yaml:39-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L39-L529)
- [tab5-scripts.yaml:324-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L398)
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)