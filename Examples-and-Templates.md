# Examples and Templates

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
- [scripts_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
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
This document provides ready-to-use examples and templates for integrating the Tab5 HMI with Home Assistant. It focuses on:
- Weather data pushing to the device
- Climate control automations
- Light management scripts and popups
- Plant monitoring setups
- Template sensors for derived values
- Automation patterns for state change detection
- The user_entities.yaml template and naming conventions
- Copy-paste-ready integration patterns for popular integrations
- Validation techniques, error handling, and troubleshooting guidance

The project uses a push-only architecture: Home Assistant detects changes and pushes updates to the device via ESPHome services. The device never polls HA; it renders last-known state when offline.

**Section sources**
- [README.md:82-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L158)

## Project Structure
At a high level:
- HomeAssistant_Config contains example automations, scripts, template sensors, and packages (alerts, calendar, health).
- Tab5 contains LVGL UI components, firmware configuration, and the user entity mapping file that binds HA entities to UI elements.
- docs holds troubleshooting and architectural decisions.

```mermaid
graph TB
subgraph "Home Assistant"
A["Automations<br/>automations_examples.yaml.example"]
B["Template Sensors<br/>template_sensors_examples.yaml"]
C["Scripts<br/>scripts_examples.yaml"]
D["Packages<br/>tab5_alerts.yaml / tab5_calendar.yaml / tab5_health.yaml"]
end
subgraph "ESPHome Device"
E["UI Components<br/>light_popup.yaml / climate_card.yaml / moisture_sensors.yaml / forecast_daily.yaml"]
F["User Entities Mapping<br/>user_entities.yaml"]
end
A --> |Push weather, climate, alerts| E
B --> |Derived values| A
C --> |Device-triggered actions| A
D --> |Alerts, calendar, health guards| A
F --> |Entity IDs used by UI| E
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

**Section sources**
- [README.md:226-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L226-L264)

## Core Components
Key building blocks you will reuse across examples:
- Push automation chain: triggers on weather/climate/calendar/state changes, builds payloads, and calls ESPHome services to update the screen.
- Template sensors: compute concise strings or counts on HA side to reduce device-side logic.
- Scripts: invoked from the device to execute HA actions (e.g., toggle lights).
- Packages: reusable modules for alerts, calendar, and health monitoring.
- UI components: LVGL cards and popups bound to HA entities via user_entities.yaml.

**Section sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

## Architecture Overview
The system follows a push-only flow:
- HA automations detect changes and build compact payloads.
- ESPHome services receive payloads and update LVGL widgets.
- Device displays last known state when offline.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant AUT as "Automation<br/>automations_examples.yaml.example"
participant SVC as "ESPHome Services"
participant DEV as "Tab5 Firmware"
participant UI as "LVGL UI"
HA->>AUT : Trigger (weather/climate/calendar/state)
AUT->>AUT : Build payload (templates, calendars, forecasts)
AUT->>SVC : Call esphome.* services with payload
SVC->>DEV : Push data over ESPHome API
DEV->>UI : Update labels, icons, colors
Note over DEV,UI : If HA is unreachable, UI keeps last known state
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [README.md:82-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L158)

## Detailed Component Analysis

### Weather Data Pushing
- Main automation triggers on weather, climate, rain sensor, time pattern, connection events, and calendar changes.
- It pushes:
  - Current weather (temperature, humidity)
  - Short-term rain intensity bars
  - Daily and hourly forecasts (bulk payloads)
  - Info banner with weather alerts and system status
- Use `continue_on_error` and `is defined` guards to avoid breaking the whole chain if one external API call fails.

```mermaid
flowchart TD
Start(["Trigger"]) --> BuildWeather["Build current weather payload"]
BuildWeather --> RainBars["Build 1h rain bars (9 slots)"]
RainBars --> Daily["Fetch daily forecast + calendar events"]
Daily --> Hourly["Fetch hourly forecast"]
Hourly --> InfoBanner["Build info banner (alerts + updates + problems)"]
InfoBanner --> End(["Push to device"])
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)

**Section sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)

### Climate Control Automations
- The main automation pushes climate target, current temperature, mode, preset, fan, and swing to the device.
- The climate card supports optimistic target updates and debounced set_temperature calls to avoid excessive network traffic.

```mermaid
sequenceDiagram
participant UI as "Climate Card"
participant DEV as "Firmware"
participant AUT as "Automation"
participant CLIM as "Climate Entity"
UI->>DEV : Tap +/- (optimistic UI update)
DEV->>AUT : Debounce script executes
AUT->>CLIM : Set target temperature (once per gesture)
AUT->>DEV : Push updated climate state
DEV->>UI : Refresh target and current temps
```

**Diagram sources**
- [automations_examples.yaml.example:147-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L157)
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)

**Section sources**
- [automations_examples.yaml.example:147-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L157)
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)

### Light Management Scripts and Popups
- Scripts are triggered from the device to perform HA actions (e.g., toggle lights).
- The light popup provides:
  - Light selector (room-based)
  - Brightness arc with live percentage and shortcuts
  - Color presets (named whites and color swatches)
- All actions target a dynamic entity ID resolved at runtime.

```mermaid
sequenceDiagram
participant UI as "Light Popup"
participant DEV as "Firmware"
participant HA as "Home Assistant"
participant LIGHT as "Light Entity"
UI->>DEV : Adjust brightness arc
DEV->>HA : Debounced light.turn_on with brightness
HA-->>DEV : Acknowledge
DEV->>UI : Update arc and % label
UI->>HA : Toggle power or set color preset
```

**Diagram sources**
- [light_popup.yaml:103-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L140)
- [light_popup.yaml:153-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L271)
- [light_popup.yaml:285-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L369)
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)

**Section sources**
- [light_popup.yaml:103-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L140)
- [light_popup.yaml:153-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L271)
- [light_popup.yaml:285-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L369)
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)

### Plant Monitoring Setup
- Up to five BLE plant sensors are displayed in four dynamic slots (driest, second driest, median, wettest).
- Long press opens detail popup showing moisture, EC, lux, temperature, and battery.
- Ensure each sensor has corresponding entity IDs mapped in user_entities.yaml.

```mermaid
flowchart TD
S1["Sensor 1..5 updates"] --> Sort["Sort by moisture level"]
Sort --> Slots["Fill 4 UI slots dynamically"]
Slots --> Detail["Long press -> detail popup"]
Detail --> Metrics["Moisture, EC, Lux, Temp, Battery"]
```

**Diagram sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [user_entities.yaml:35-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L35-L62)

**Section sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [user_entities.yaml:35-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L35-L62)

### Template Sensors for Derived Values
- Example: “Next Rain Phrase” computes a short human-readable string based on next rain timestamp and 1-hour forecast attributes.
- Keep templates simple and robust with defaults and guards to avoid errors when entities are missing.

```mermaid
flowchart TD
TStart(["Template Sensor"]) --> CheckHasValue{"Has value?"}
CheckHasValue -- No --> Dry["Return 'Dry' phrase"]
CheckHasValue -- Yes --> CalcDelay["Compute delay from timestamps"]
CalcDelay --> MapIntensity["Map raw intensity to short text"]
MapIntensity --> Output["Render final phrase"]
```

**Diagram sources**
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)

**Section sources**
- [template_sensors_examples.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L12-L57)

### Automation Examples for State Change Detection
- Primary automation listens to multiple triggers (weather, climate, rain sensor, time pattern, connection event, calendar).
- Lightweight alerts automation handles dismisses and quick updates without re-running heavy forecast/calendar queries.

```mermaid
sequenceDiagram
participant TRIG as "Triggers"
participant MAIN as "Main Automation"
participant ALERT as "Alerts Automation"
participant FW as "Firmware"
TRIG->>MAIN : State/time/connection events
MAIN->>FW : Push full dashboard data
TRIG->>ALERT : Dismiss/alert updates
ALERT->>FW : Push lightweight alert/info banner
```

**Diagram sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)

**Section sources**
- [automations_examples.yaml.example:25-486](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L486)

### Script Templates for Complex Operations
- Scripts are invoked from the device to execute HA actions (e.g., toggle LEDs).
- Keep scripts minimal and focused; offload complex logic to automations or templates.

**Section sources**
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)

### User Entities Template and Naming Conventions
- Copy user_entities.example.yaml to user_entities.yaml and replace placeholder IDs with your actual Home Assistant entity IDs.
- Group entities logically (lights, climate, plants, trackers, system flags).
- Keep consistent naming: prefix by domain and room/function (e.g., light.salon, sensor.plant_sensor_XXXX_moisture).

```mermaid
classDiagram
class UserEntities {
+entity_tracker_pc
+entity_tracker_tv
+entity_light_chambre
+entity_light_salon
+entity_light_bureau
+entity_climate_salon
+entity_temp_salon
+entity_hum_salon
+entity_plante_1..5
+meteo_cell_width
+meteo_cell_height
+meteo_cell_y
}
```

**Diagram sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [user_entities.yaml:5-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L5-L67)

**Section sources**
- [user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

### Integration Patterns for Popular Integrations
- Calendar: Use calendar.get_events with bounded windows and format dates explicitly to avoid validation failures.
- Weather: Use weather.get_forecasts for daily/hourly data; build bulk payloads and send via ESPHome services.
- Climate: Push target/current/mode/preset/fan/swing; use optimistic UI updates with debouncing on the device.
- Lights: Use light.toggle/turn_on with brightness/color_name; debounce rapid adjustments.
- Alerts: Use persistent notifications and notify services; track dismissed alerts to avoid repeated banners.

**Section sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [automations_examples.yaml.example:88-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L88-L145)
- [automations_examples.yaml.example:253-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L253-L295)
- [automations_examples.yaml.example:147-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L157)
- [light_popup.yaml:103-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L140)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)

## Dependency Analysis
- Automations depend on template sensors and packages (alerts, calendar, health).
- UI components depend on user_entities.yaml for entity bindings.
- Scripts bridge device interactions to HA services.

```mermaid
graph LR
TS["Template Sensors"] --> AUT["Automations"]
PKG["Packages (alerts/calendar/health)"] --> AUT
AUT --> SVC["ESPHome Services"]
SVC --> FW["Firmware"]
FW --> UI["LVGL UI"]
UE["User Entities"] --> UI
SCR["Scripts"] --> AUT
```

**Diagram sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)

**Section sources**
- [automations_examples.yaml.example:25-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L295)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)
- [scripts_examples.yaml:25-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/scripts_examples.yaml#L25-L32)

## Performance Considerations
- Use bulk payloads to minimize network calls (daily/hourly forecasts, rain bars).
- Add delays between service calls to avoid saturating the ESP32-P4 TCP socket while audio I2S is active.
- Format datetimes explicitly to prevent silent validation failures.
- Debounce rapid UI interactions (brightness, climate target) to reduce unnecessary HA calls.
- Offload heavy computations to templates and packages; keep firmware logic minimal.

**Section sources**
- [automations_examples.yaml.example:10-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L10-L23)
- [automations_examples.yaml.example:88-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L88-L145)
- [automations_examples.yaml.example:253-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L253-L295)
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [light_popup.yaml:153-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L271)

## Troubleshooting Guide
Common issues and fixes:
- Black screen after software reboot: add display reset delay before toggling reset_pin.
- Missing weather/planning/climate data: ensure the shared primary instance flag is ON and its guard automation is enabled.
- STT/TTS broken due to entity ID collisions: disable mirroring integration causing duplicates.
- Touch not working: enable “Allow service calls” in ESPHome integration options.
- Calendar/weather push breaks rest of automation: format datetime explicitly and add continue_on_error guards.
- ESPHome API connections exhausted: close orphaned CLI sessions holding connections.
- Device reboots periodically when HA is unreachable: adjust api reboot_timeout appropriately.
- Black screen + no network after OTA: perform a full power cycle to recover Wi-Fi co-processor link.

**Section sources**
- [troubleshooting.md:13-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L118)
- [troubleshooting.md:131-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L131-L212)

## Conclusion
This guide consolidates practical examples and templates for weather pushing, climate control, light management, and plant monitoring within the Tab5 ecosystem. By following the push-only architecture, using robust templates, debounced UI interactions, and package-based helpers, you can build a responsive and resilient home automation dashboard. Always validate entity IDs, format datetimes explicitly, and leverage continue-on-error patterns to maintain reliability.

## Appendices

### Quick Start Checklist
- Copy user_entities.example.yaml to user_entities.yaml and fill in your entity IDs.
- Include automations, scripts, and packages in Home Assistant configuration.
- Compile and flash ESPHome firmware; verify device connectivity.
- Test weather, climate, calendar, and light flows; adjust delays and payloads as needed.

**Section sources**
- [README.md:206-223](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L206-L223)
- [user_entities.example.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L12)