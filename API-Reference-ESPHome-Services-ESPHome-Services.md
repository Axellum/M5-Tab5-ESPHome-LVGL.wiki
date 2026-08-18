# ESPHome Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
This document provides comprehensive API documentation for all ESPHome service endpoints exposed by the Tab5 device under the tab5_maj_* namespace. It covers parameter names, data types, payload formats, expected behavior, and UI impact for each service. It also includes example automation calls from Home Assistant YAML and explains error handling patterns, validation rules, and edge cases. Finally, it maps how each service updates LVGL components on the screen.

The services are defined in the ESPHome configuration and delegate most logic to C++ functions that safely update LVGL widgets. The push model is one-way: Home Assistant triggers automations that call these services; the device never initiates network requests.

**Section sources**
- [architecture.md:172-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L172-L183)

## Project Structure
At a high level:
- Service definitions live in the ESPHome API block.
- Each service receives parameters (often a single string payload), validates them, and invokes C++ helpers to parse and render UI changes.
- Shared state is kept in globals and passed into C++ context structures for rendering.
- UI components are declared in LVGL YAML files and referenced by IDs in lambdas.

```mermaid
graph TB
HA["Home Assistant Automation"] --> |service call| ESP["ESPHome API Handler"]
ESP --> |lambda| Cpp["C++ Functions<br/>tab5_custom.*"]
Cpp --> LVGL["LVGL Widgets<br/>IDs in ui_components/*.yaml"]
Cpp --> G["Globals<br/>tab5-globals.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5-custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L26)

**Section sources**
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)
- [tab5-globals.yaml:12-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L176)

## Core Components
- Service handlers: Define the contract between Home Assistant and the device. They accept typed variables or payloads and execute lambdas that call C++ functions.
- C++ layer: Implements parsing, color mapping, animations, and safe LVGL updates with null guards.
- Globals: Centralized state shared across scripts and services (e.g., current panel, flags for alerts/rain/info).
- Scripts: Reusable sequences for complex actions like debouncing, vocal responses, calendar rendering, and central rotator control.

Key responsibilities:
- Parsing delimited payloads (semicolon-separated records, pipe-separated fields).
- Updating forecast tiles, rain bars, climate cards, alerts, info panels, assistant popup, and calendar popups.
- Managing central card rotation and visibility based on active content.

**Section sources**
- [tab5-custom.h:177-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L177-L364)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)

## Architecture Overview
The Tab5 uses a push-based architecture where Home Assistant automations call ESPHome services. Each service handler validates inputs and delegates to C++ functions that update LVGL widgets. The central card rotates among planning, rain, weather alerts, info text, and up to four Home Assistant alert banners. Calendar and assistant features use additional scripts and caches.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant L as "Lambda"
participant C as "C++ Layer"
participant UI as "LVGL UI"
HA->>API : Call tab5_maj_previsions_jours_bulk(payload)
API->>L : Execute lambda
L->>C : parse_and_update_jours_bulk(payload)
C-->>UI : Update daily forecast slots & page title
L->>C : alarm_invalidate()
L->>C : build_planning_lines_from_jours(...)
C-->>UI : Update planning banner if needed
```

**Diagram sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)

## Detailed Component Analysis

### Service: tab5_maj_previsions_heures_bulk
Purpose: Push hourly forecast data in bulk to refresh the hourly forecast tiles and page title.

Parameters:
- payload: string — semicolon-delimited records; each record has pipe-separated fields for time, condition, temperature, precipitation.

Behavior:
- Parses the payload via C++ function.
- Computes the correct hourly page index based on current forecast page.
- Refreshes hourly forecast slots and updates the page title to reflect the visible range.

UI components affected:
- Hourly forecast cards (time, temperature, probability labels).
- Page title wrapper and label showing the range of displayed hours.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_previsions_heures_bulk
data:
  payload: "{{ hourly_payload }}"
```

Validation and errors:
- If the target time widget is not initialized, the handler returns early.
- Payloads exceeding internal buffer limits are silently rejected by C++ parsing.

Edge cases:
- Empty or partial chunks are tolerated; missing entries default to neutral values.
- Title refresh only occurs when the title area is currently shown.

**Section sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)

### Service: tab5_maj_previsions_jours_bulk
Purpose: Push daily forecast data in bulk to refresh the daily forecast tiles, invalidate alarm calculations, and optionally rebuild the planning banner.

Parameters:
- payload: string — semicolon-delimited records; each record has pipe-separated fields for day name, condition, min/max temps, work hours, weekend flags.

Behavior:
- Parses the payload and updates daily forecast slots.
- Recomputes the daily page index and refreshes daily tiles.
- Invalidates alarm scheduling so next ring calculation uses updated planning.
- If temporary planning is not shown, builds two-line planning text from stored daily data and updates the planning banner.

UI components affected:
- Daily forecast cards (day labels, temperatures, icons).
- Planning banner lines.
- Alarm-related scheduling (indirectly via invalidation).

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_previsions_jours_bulk
data:
  payload: "{{ daily_payload }}"
```

Validation and errors:
- Early return if day slot widgets are not initialized.
- Payload size constraints enforced by C++ parser.

Edge cases:
- Weekend/holiday days suppress work hours display.
- Planning banner rebuild is skipped if a temporary planning overlay is active.

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)
- [forecast_daily.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L26)

### Service: tab5_maj_clim
Purpose: Update the climate card with target temperature, current temperature, HVAC mode, preset, fan mode, and swing mode.

Parameters:
- target: string — float representation of target temperature.
- current: string — float representation of current temperature.
- mode: string — HVAC mode (e.g., cool, heat, off).
- preset: string — preset mode (e.g., eco, away, boost).
- fan: string — fan mode (e.g., auto, low, quiet).
- swing: string — swing mode (e.g., stop, vertical, horizontal, both).

Behavior:
- Converts strings to floats and updates global climate state.
- Updates target temperature labels and arc value.
- Updates current temperature label with degree symbol.
- Sets HVAC mode, preset, fan, and swing globals.
- Executes centralized recolor script to apply consistent icon colors.

UI components affected:
- Target temperature label and popup label.
- Popup arc value.
- Current temperature label.
- Climate mode/preset/fan/swing icons (via recolor script).

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_clim
data:
  target: "21.5"
  current: "19.8"
  mode: "cool"
  preset: "eco"
  fan: "auto"
  swing: "stop"
```

Validation and errors:
- Early return if climate widgets are not initialized.
- Recolor script ensures consistent visual state even before HA feedback arrives.

Edge cases:
- Optimistic UI updates occur on user taps; final state is corrected by this service when HA responds.

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)

### Service: tab5_maj_alerte_meteo_france
Purpose: Push Meteo-France vigilance alerts and phrase to update the central alert panel.

Parameters:
- payload: string — pipe-delimited 11 fields: phrase_pluie, globale, vent, inondation, orages, pluie_inondation, neige_verglas, grand_froid, vagues_submersion, canicule, avalanches.

Behavior:
- Copies payload into a fixed-size buffer and tokenizes fields.
- Updates rain phrase label and hides numeric rain indicators.
- Colors the date label based on global vigilance level.
- Filters and displays up to four active alerts with appropriate icons and colors.
- Sets global flag indicating presence of alerts.

UI components affected:
- Rain phrase label.
- Date label color.
- Alert slots (up to four) with icons and colors.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_alerte_meteo_france
data:
  payload: "{{ alerte_payload }}"
```

Validation and errors:
- Buffer size limit enforced; long payloads are truncated safely.
- Missing fields default to empty or green status.

Edge cases:
- Only non-green and non-empty fields are shown.
- Alert count capped at four; extra alerts are ignored.

**Section sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)

### Service: tab5_maj_probabilites
Purpose: Update probability indicators for UV, frost, and snow.

Parameters:
- uv: string — integer probability value.
- gel: string — integer probability value.
- neige: string — integer probability value.

Behavior:
- Converts strings to integers and updates global snow probability.
- Chooses rain prediction icon and color based on snow threshold and humidity.

UI components affected:
- Rain prediction icon and its color.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_probabilites
data:
  uv: "30"
  gel: "10"
  neige: "6"
```

Validation and errors:
- Early return if day slot widgets are not initialized.

Edge cases:
- Snow probability above threshold forces warning color regardless of humidity.

**Section sources**
- [tab5-api-logic.yaml:281-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L303)

### Service: tab5_maj_meteo_actuelle
Purpose: Update current weather condition, temperature, and humidity.

Parameters:
- condition: string — weather condition code or description.
- temperature: string — float temperature value.
- humidite: string — float humidity percentage.

Behavior:
- Updates global humidity.
- Adjusts rain prediction icon color based on humidity unless snow probability is high.

UI components affected:
- Rain prediction icon color.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_meteo_actuelle
data:
  condition: "nuageux"
  temperature: "18.5"
  humidite: "65"
```

Validation and errors:
- Early return if rain prediction widget is not initialized.

Edge cases:
- Color selection respects snow probability override.

**Section sources**
- [tab5-api-logic.yaml:305-319](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L319)

### Service: tab5_maj_pluie_1h
Purpose: Update the 1-hour rain intensity bar chart with per-interval intensities.

Parameters:
- index_5mn: string — integer index from 0 to 8 representing 5-minute intervals.
- intensite: string — intensity level (e.g., Pluie faible, Pluie modérée, Pluie forte, Pluie très forte).

Behavior:
- Maps intensity to color and height.
- Updates the corresponding rain bar widget.
- Recomputes global rain presence based on any non-zero bar.

UI components affected:
- Rain bars (rb_0_in through rb_8_in).
- Global rain flag.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_pluie_1h
data:
  index_5mn: "3"
  intensite: "Pluie modérée"
```

Validation and errors:
- Early return if rain bar widgets are not initialized.
- Unknown intensities result in empty bar.

Edge cases:
- Multiple calls update different bars; overall rain presence is derived from all bars.

**Section sources**
- [tab5-api-logic.yaml:323-370](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L370)

### Service: tab5_maj_info_texte
Purpose: Update the central info panel with multi-line text, color, and optional dismissal ID.

Parameters:
- texte: string — text content (supports markup for colors).
- couleur: string — color token or hex.
- meteo_id: string — unique ID for dismissal tracking.

Behavior:
- Stores dismissal ID in global.
- Updates info text UI with provided text, color, and dismissal context.
- Integrates with central panel rotation and visibility.

UI components affected:
- Info text label and wrapper.
- Central panel visibility and rotation.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_info_texte
data:
  texte: "#ff0000 Alerte météo#<br/>Vigilance orange"
  couleur: "ALERT_DATE_ORANGE"
  meteo_id: "alerte_20260801"
```

Validation and errors:
- Dismissal ID is stored for later dismissal via tap.

Edge cases:
- Multi-line text supports color spans.
- Dismissal persists locally until cleared.

**Section sources**
- [tab5-api-logic.yaml:375-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L385)

### Service: tab5_maj_reponse_vocale
Purpose: Display a temporary vocal response in the central card.

Parameters:
- texte: string — response text to display.

Behavior:
- Executes script to show vocal response temporarily.
- Pauses central rotator during display.
- Auto-hides after duration.

UI components affected:
- Vocal response wrapper and label.
- Central panel rotation state.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_reponse_vocale
data:
  texte: "Température actuelle : 18°C, humidité 65%."
```

Validation and errors:
- Script handles display timing and restoration.

Edge cases:
- Only shown on forecast page.
- Long text scrolls automatically.

**Section sources**
- [tab5-api-logic.yaml:387-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L393)
- [tab5-scripts.yaml:510-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L510-L543)

### Service: tab5_assist_reponse
Purpose: Display a rich assistant response with Markdown support and optional image.

Parameters:
- texte: string — Markdown text (tables supported, aligned in monospace).
- image_url: string — optional URL for image display.

Behavior:
- Formats Markdown text for LVGL monospace font.
- Sets response text with appropriate font size.
- Optionally loads image and shows loading hint.
- Opens assistant popup automatically.

UI components affected:
- Assistant response label.
- Assistant image widget and hint.
- Assistant popup visibility.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_assist_reponse
data:
  texte: "| Col1 | Col2 |\n|------|------|\n| A    | B    |"
  image_url: "https://example.com/image.png"
```

Validation and errors:
- Image loading is conditional; empty URL hides image area.
- Font size adapts to user preference.

Edge cases:
- Tables are aligned using monospace font.
- Loading hint appears while image downloads.

**Section sources**
- [tab5-api-logic.yaml:398-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L398-L424)

### Service: tab5_maj_alertes_ha_bulk
Purpose: Push Home Assistant alert banners in bulk to update up to four alert slots.

Parameters:
- payload: string — structured alert data for multiple slots.

Behavior:
- Builds UI slot structures referencing wrappers, labels, flags, and IDs.
- Syncs central context with current rain/alert/info states.
- Parses and updates alert slots with content and visibility.
- Writes back updated flags and panel state to globals.

UI components affected:
- Up to four alert wrappers and labels.
- Central panel visibility and rotation.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_alertes_ha_bulk
data:
  payload: "{{ ha_alerts_payload }}"
```

Validation and errors:
- Slot structure ensures safe access to LVGL objects.
- Context sync prevents inconsistent panel state.

Edge cases:
- Alerts are dismissed individually via tap.
- Dismissal persists locally and triggers HA script.

**Section sources**
- [tab5-api-logic.yaml:426-450](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L450)

### Service: tab5_maj_planning
Purpose: Update the planning banner with two lines of text.

Parameters:
- ligne1: string — first line of planning text.
- ligne2: string — second line of planning text.

Behavior:
- Updates planning text UI with provided lines.
- Maintains formatting and colors.

UI components affected:
- Planning banner labels.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_planning
data:
  ligne1: "Auj.: 09:00 - 17:30"
  ligne2: "Dem.: Repos"
```

Validation and errors:
- Early return if planning label is not initialized.

Edge cases:
- Largely superseded by automatic planning generation from daily forecasts.

**Section sources**
- [tab5-api-logic.yaml:455-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L455-L463)

### Service: tab5_maj_rdv_prochains
Purpose: Store upcoming appointments for alarm announcements and display.

Parameters:
- payload: string — pipe-delimited list of epoch|title pairs (max 8 entries).

Behavior:
- Stores appointment data internally.
- Updates next appointment sensor for alarm integration.
- Ensures announcements trigger precisely at scheduled times.

UI components affected:
- Next appointment sensor (for alarm system).
- Indirectly affects alarm popup and announcements.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_rdv_prochains
data:
  payload: "1722500000|Réunion|1722503600|Déjeuner"
```

Validation and errors:
- Duplicate appointments are tracked to avoid repeated announcements.

Edge cases:
- Announcements continue even if HA disconnects between push and trigger.

**Section sources**
- [tab5-api-logic.yaml:473-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L473-L479)

### Service: tab5_maj_calendrier_mois
Purpose: Cache and render monthly calendar data including codes, working hours, and optional details.

Parameters:
- annee: string — year (e.g., "2026").
- mois: string — month (1-12).
- codes: string — 62 hex characters (2 per day) representing work, holidays, school vacations, appointments, birthdays.
- heures: string — 31 fields of "HH:MM-HH:MM" separated by pipes.
- details: string — 31 fields of "type|text;..." separated by tildes.

Behavior:
- Stores month data in cache with TTL and eviction policy.
- If calendar popup is open for the same month, re-renders immediately.
- Supports embedded day details for instant tap responses.

UI components affected:
- Calendar popup grid and detail view.
- Day cells with dots for appointments/birthdays.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_calendrier_mois
data:
  annee: "2026"
  mois: "8"
  codes: "{{ codes_string }}"
  heures: "{{ heures_string }}"
  details: "{{ details_string }}"
```

Validation and errors:
- Year/month bounds checked before caching.
- Stale cache triggers silent refresh.

Edge cases:
- Details field optional; absence falls back to day-specific script.
- Cache evicts distant months to conserve memory.

**Section sources**
- [tab5-api-logic.yaml:486-505](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L486-L505)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

### Service: tab5_maj_calendrier_jour
Purpose: Render day detail information in the calendar popup.

Parameters:
- date: string — ISO date (YYYY-MM-DD).
- payload: string — semicolon-delimited lines of "type|text;" (max 6 lines).

Behavior:
- Validates that calendar popup is open and detail date matches.
- Renders day detail lines with icons and text.
- Ignores updates if detail date has changed (navigation).

UI components affected:
- Day detail popup status label and line items.

Example automation call:
```yaml
action: esphome.tab5_ha_hmi_tab5_maj_calendrier_jour
data:
  date: "2026-08-15"
  payload: "ferie|Fête du Travail;rdv|14:00 · Réunion"
```

Validation and errors:
- Early return if popup or detail label not initialized.
- Silently ignores mismatched dates.

Edge cases:
- Fallback to month-level details if available.
- Line count limited to six.

**Section sources**
- [tab5-api-logic.yaml:510-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L510-L527)

## Dependency Analysis
Services depend on:
- C++ functions for parsing and UI updates.
- Globals for shared state (current panel, flags, climate settings).
- Scripts for complex interactions (vocal response, calendar rendering, central rotator).
- LVGL components defined in UI YAML files.

```mermaid
graph LR
S["Services<br/>tab5-api-logic.yaml"] --> F["C++ Functions<br/>tab5_custom.*"]
S --> G["Globals<br/>tab5-globals.yaml"]
S --> SC["Scripts<br/>tab5-scripts.yaml"]
F --> U["LVGL UI<br/>ui_components/*.yaml"]
SC --> U
```

**Diagram sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)

**Section sources**
- [tab5-globals.yaml:12-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L176)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)

## Performance Considerations
- Bulk services split large payloads into chunks to avoid buffer overflows.
- Calendar cache evicts distant months to manage memory usage.
- Central rotator pauses during vocal responses to prevent conflicts.
- Null checks prevent crashes when LVGL widgets are not yet initialized.
- Debounce scripts reduce network calls for volume and brightness adjustments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Service calls fail due to uninitialized widgets: Ensure LVGL initialization completes before sending updates.
- Payload too large: Split bulk payloads into smaller chunks; respect buffer limits.
- Calendar popup not updating: Verify cache TTL and ensure month/year match current view.
- Climate UI inconsistent: Use recolor script to synchronize icon states after updates.
- Assistant popup not opening: Check image URL validity and font size settings.

Error handling patterns:
- Early returns when widgets are null.
- Safe string copying with buffer bounds checking.
- Graceful degradation when optional fields are missing.

**Section sources**
- [tab5-api-logic.yaml:45-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L45-L53)
- [tab5-api-logic.yaml:205-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L205-L211)

## Conclusion
The Tab5 ESPHome services provide a robust interface for pushing data from Home Assistant to update the device's UI. Each service is designed with safety checks, efficient parsing, and clear separation between YAML handlers and C++ logic. The push-based architecture ensures reliable updates while minimizing network overhead. Proper payload formatting and adherence to buffer limits are essential for optimal performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Service Call Examples from Home Assistant Automations

#### Example: Updating Daily Forecasts
```yaml
alias: "Update Tab5 Daily Forecasts"
trigger:
  - platform: time_pattern
    minutes: "/30"
action:
  - service: esphome.tab5_ha_hmi_tab5_maj_previsions_jours_bulk
    data:
      payload: "{{ build_daily_forecast_payload() }}"
```

#### Example: Updating Climate Card
```yaml
alias: "Update Tab5 Climate"
trigger:
  - platform: state
    entity_id: climate.salon
action:
  - service: esphome.tab5_ha_hmi_tab5_maj_clim
    data:
      target: "{{ state_attr('climate.salon', 'temperature') }}"
      current: "{{ states('sensor.salon_temperature') }}"
      mode: "{{ state_attr('climate.salon', 'hvac_mode') }}"
      preset: "{{ state_attr('climate.salon', 'preset_mode') }}"
      fan: "{{ state_attr('climate.salon', 'fan_mode') }}"
      swing: "{{ state_attr('climate.salon', 'swing_mode') }}"
```

#### Example: Showing Assistant Response
```yaml
alias: "Show Assistant Response"
trigger:
  - platform: event
    event_type: assist_response
action:
  - service: esphome.tab5_ha_hmi_tab5_assist_reponse
    data:
      texte: "{{ response_text }}"
      image_url: "{{ image_url | default('') }}"
```

[No sources needed since this section provides general examples]