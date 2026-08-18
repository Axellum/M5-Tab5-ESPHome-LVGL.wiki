# Weather Alerts Service

<cite>
**Referenced Files in This Document**
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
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
This document specifies the API for the tab5_maj_alerte_meteo_france weather alert service used by the Tab5 device to display Meteo-France vigilance alerts and related weather information. It defines the pipe-delimited payload format, explains how vigilance levels map to visual indicators on the device, and provides examples of Home Assistant automations that convert Meteo-France data into the required payload. It also documents the UI integration with the daily forecast component and the alert banner system.

## Project Structure
The weather alert pipeline spans Home Assistant (data preparation and automation), ESPHome API logic (payload parsing and UI updates), and LVGL-based UI components (display rendering). Key files:
- Home Assistant automations build and push the alert payload via an ESPHome service.
- ESPHome API logic parses the payload and updates UI elements (alert icons, date color, info banner).
- UI components define the layout for forecast cards and alert slots.

```mermaid
graph TB
HA["Home Assistant<br/>Automations & Templates"] --> API["ESPHome API Logic<br/>tab5_maj_alerte_meteo_france"]
API --> UI["LVGL UI<br/>Alert slots + Date color + Info banner"]
UI --> Cards["Forecast Daily Cards<br/>Icons + Tabs"]
```

**Diagram sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

**Section sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

## Core Components
- Alert Payload Service: tab5_maj_alerte_meteo_france accepts a single string payload with 11 pipe-separated fields representing Meteo-France vigilance levels for different phenomena.
- UI Mapping: The firmware maps vigilance levels to colors and icons, updates the date label color based on global vigilance, and shows up to four active alerts.
- Dismiss System: A persistent list tracks dismissed alerts so users can clear banners until conditions change or new IDs appear.

Key responsibilities:
- Home Assistant templates and automations assemble the payload from Meteo-France sensor states and attributes.
- ESPHome service parses the payload and updates UI elements accordingly.
- UI components render alert slots and integrate with forecast cards.

**Section sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

## Architecture Overview
The alert flow starts in Home Assistant, where templates extract Meteo-France vigilance levels and next-rain phrases, then push them to the Tab5 via an ESPHome service. The firmware parses the payload, applies severity rules, and updates the UI.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API<br/>tab5_maj_alerte_meteo_france"
participant UI as "LVGL UI"
participant Cards as "Forecast Daily"
HA->>API : Push payload (pipe-delimited)
API->>API : Parse fields (phrase_pluie, globale, vent, ...)
API->>UI : Update rain phrase text
API->>UI : Set date label color by globale level
API->>UI : Show up to 4 active alerts with severity colors
UI-->>Cards : Refresh forecast page title if needed
```

**Diagram sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

## Detailed Component Analysis

### API Definition: tab5_maj_alerte_meteo_france
- Service name: tab5_maj_alerte_meteo_france
- Input variable: payload (string)
- Payload format: 11 pipe-delimited fields
  - Field order:
    1. phrase_pluie (next rain phrase)
    2. globale (overall vigilance level)
    3. vent (wind)
    4. inondation (flood)
    5. orages (thunderstorms)
    6. pluie_inondation (rain-flood)
    7. neige_verglas (snow/ice)
    8. grand_froid (extreme cold)
    9. vagues_submersion (waves/submersion)
    10. canicule (heat wave)
    11. avalanches (avalanches)
- Default values: All fields default to “Vert” except phrase_pluie which defaults to empty; ensure capitalization matches expected levels.
- Severity mapping:
  - Vert: No alert (hidden or muted)
  - Jaune: Yellow warning
  - Orange: Warning
  - Rouge: Critical alert
- UI effects:
  - Date label color changes based on globale level (Yellow/Orange/Red).
  - Up to four active alerts are shown with icons and severity-appropriate colors.
  - Rain phrase is updated; specific numeric rain indicators are hidden when using this alert path.

Payload construction example (Home Assistant):
- Build the payload by concatenating state and attribute values with pipe separators, ensuring proper capitalization and defaults.

Firmware parsing and UI update:
- The service copies the payload into a buffer, tokenizes by pipe, and updates UI elements accordingly.
- Active alerts are filtered to exclude “Vert”, empty, or unknown levels.
- Colors are applied per severity: Yellow, Warning (Orange), Alert Red (Rouge).

**Section sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [scenarios.py:77-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L77-L95)

### Vigilance Levels and Visual Indicators
- Global vigilance (globale) controls the date label color:
  - Jaune → Yellow
  - Orange → Orange
  - Rouge → Red
- Per-phenomena vigilance levels control alert slot visibility and color:
  - Vert → Hidden/muted
  - Jaune → Yellow icon
  - Orange → Warning color
  - Rouge → Alert red color
- Maximum of four active alerts displayed at once.

Color constants and semantics are defined in the firmware’s UI color definitions.

**Section sources**
- [tab5-api-logic.yaml:232-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L232-L278)
- [tab5_custom.h:598-614](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L598-L614)

### Home Assistant Automation Examples
- Primary automation pushes the full set of screen data including the alert payload every ten minutes and on relevant state changes.
- Lightweight automation pushes only alerts/info text on rapid triggers (rain phrase changes, vigilance updates, dismiss actions).
- Both automations call the same service with the same payload template to keep behavior consistent.

Example references:
- Full refresh automation includes the alert payload push alongside current weather, probabilities, hourly/daily forecasts, and climate data.
- Lightweight automation focuses on alert/info updates without heavy calendar/weather calls.

**Section sources**
- [automations_examples.yaml.example:25-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L53)
- [automations_examples.yaml.example:308-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L308-L331)

### Template Sensors for Next Rain Phrase
- A template sensor computes a concise next-rain phrase based on Météo-France’s 1-hour forecast and reference time.
- It normalizes intensity labels and calculates delay until next rain, producing a short human-readable string suitable for the alert payload.

Usage:
- Include this template sensor in your Home Assistant configuration to provide the first field of the alert payload (phrase_pluie).

**Section sources**
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)

### UI Integration: Daily Forecast Component
- The daily forecast component renders five cards showing weather icons, titles, and temperatures.
- While not directly driven by the alert payload, it shares context with the firmware’s refresh routines and uses similar icon layers and styling.
- When alert data changes, the firmware may refresh forecast page titles to reflect updated bounds or context.

Integration notes:
- Icons are updated by firmware functions; do not assign text/colors directly in UI YAML.
- The alert system complements the forecast display by adding severity-aware banners and colored dates.

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)

### Dismiss System for Alerts and Info Banners
- A persistent input_text stores dismissed alert IDs to hide banners until conditions change.
- Scripts handle dismissing individual alerts or clearing the entire info panel, including weather alerts and system issues.
- Cleanup automation prunes obsolete IDs (e.g., when updates are installed or sensors recover).

Behavior:
- Weather alert banners use IDs like “meteo:jaune/orange/rouge” to allow targeted dismissal.
- Dismiss events from the device trigger Home Assistant scripts to update the dismissed list and push updates back to the device.

**Section sources**
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

## Dependency Analysis
- Home Assistant depends on Météo-France integration entities and attributes to build the payload.
- ESPHome API logic depends on the exact payload field order and values to update UI correctly.
- UI components depend on firmware-provided IDs and styles; they should not hardcode dynamic content.

```mermaid
graph LR
MF["Meteo-France Entities"] --> HA["Home Assistant Templates/Automations"]
HA --> API["ESPHome API Logic"]
API --> UI["LVGL UI Elements"]
UI --> Cards["Forecast Daily Cards"]
```

**Diagram sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

**Section sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)

## Performance Considerations
- Payload size limits:
  - Alert payload buffer is sized to avoid truncation; ensure payloads stay within limits.
  - Bulk payloads (daily/hourly forecasts) have strict byte limits enforced by firmware to prevent memory issues.
- Push frequency:
  - Use lightweight automations for frequent alert/info updates to avoid saturating the device’s TCP socket during audio activity.
- Template efficiency:
  - Preprocess long strings in Home Assistant to reduce firmware processing overhead.

Recommendations:
- Keep payload fields concise and capitalized consistently.
- Avoid unnecessary delays in alert-only automations.
- Monitor payload lengths in tests to prevent silent truncation.

**Section sources**
- [tab5-api-logic.yaml:200-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L210)
- [automations_examples.yaml.example:10-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L10-L23)
- [scenarios.py:77-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L77-L95)

## Troubleshooting Guide
Common issues and resolutions:
- Missing or incorrect vigilance levels:
  - Ensure all attributes are present and capitalized; defaults to “Vert” if missing.
  - Verify the sensor entity ID matches your region (replace placeholders).
- Truncated payload:
  - Check payload length; firmware enforces buffer limits.
  - Shorten phrases or remove non-essential details.
- Alerts not dismissing:
  - Confirm meteo_id is provided in info text pushes; mismatched IDs prevent dismissal.
  - Use the dismiss script to update the dismissed list and trigger a refresh.
- UI not updating:
  - Verify the service call reaches ESPHome; check logs for errors.
  - Ensure UI element IDs exist and are initialized before updates.

Debugging steps:
- Inspect Home Assistant template outputs for correct field values.
- Validate payload structure against the 11-field specification.
- Review firmware logs for payload length warnings or parsing errors.

**Section sources**
- [automations_examples.yaml.example:48-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L48-L53)
- [tab5_alerts.yaml:16-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L85)
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)

## Conclusion
The tab5_maj_alerte_meteo_france service provides a robust mechanism to display Meteo-France vigilance alerts on the Tab5 device. By constructing a well-formed pipe-delimited payload in Home Assistant and leveraging the ESPHome API logic, you can show severity-aware alerts, update date colors, and manage dismissible banners. Integrating with the daily forecast component ensures a cohesive weather experience, while performance-conscious automation design keeps the device responsive. Follow the payload specification and troubleshooting guidance to maintain reliable operation.