# Climate Control Integration

<cite>
**Referenced Files in This Document**
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains how the Tab5 device integrates with Home Assistant to control a climate entity (HVAC). It covers:
- Mapping between Home Assistant climate attributes and Tab5 UI elements
- Bidirectional synchronization: device changes update Home Assistant states, and Home Assistant pushes updates back to the device
- Debouncing mechanisms that prevent excessive network calls during rapid temperature adjustments or mode switches
- Examples of automation patterns, energy monitoring integration, and multi-zone scenarios
- Troubleshooting connectivity, mode sync issues, and optimizing update frequency for battery life
- The arc thermostat implementation and preset button functionality

## Project Structure
The climate integration spans UI components on the Tab5, ESPHome scripts and API services, and Home Assistant automations:
- UI components define the compact card and full-screen popup for climate controls
- ESPHome API service receives state from Home Assistant and updates the UI
- Scripts implement debouncing and centralized recoloring of icons
- Globals store current climate state used by both UI and scripts
- Home Assistant automation pushes climate state to the device and triggers device commands via Home Assistant services

```mermaid
graph TB
subgraph "Home Assistant"
HA_Climate["climate.entity"]
HA_Auto["Automation<br/>pushes tab5_maj_clim"]
end
subgraph "ESPHome Device"
API["API Service<br/>tab5_maj_clim"]
ScriptDebounce["Script<br/>tab5_debounce_clim_temp"]
ScriptRecolor["Script<br/>tab5_clim_recolor"]
Globals["Globals<br/>clim_target_temp, clim_hvac_mode, etc."]
UI_Card["UI: climate_card.yaml"]
UI_Popup["UI: climate_popup.yaml"]
end
HA_Auto --> API
API --> Globals
API --> UI_Card
API --> UI_Popup
UI_Popup --> ScriptDebounce
UI_Card --> ScriptDebounce
ScriptDebounce --> HA_Climate
UI_Popup --> HA_Climate
UI_Popup --> ScriptRecolor
API --> ScriptRecolor
```

**Diagram sources**
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [climate_card.yaml:92-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L128)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)

**Section sources**
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [climate_card.yaml:92-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L128)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)

## Core Components
- Compact climate card: displays current room temperatures and target temperature with +/- buttons; uses optimistic UI and debounced set_temperature
- Full-screen climate popup: three cards for Mode, Temperature (arc thermostat), and Options (presets, fan quiet, swing modes)
- ESPHome API service: receives Home Assistant climate state and updates UI labels, arc value, and globals
- Scripts: debounces temperature changes and centralizes icon recoloring based on active mode/preset/fan/swing
- Globals: hold current climate state shared across UI and scripts
- Home Assistant automation: periodically pushes climate state to the device and drives device commands via Home Assistant services

**Section sources**
- [climate_card.yaml:92-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L128)
- [climate_popup.yaml:48-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L309)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)

## Architecture Overview
The system implements a push-based model where Home Assistant periodically pushes climate state to the device. User interactions on the device trigger Home Assistant services to change the climate entity. A centralized script ensures consistent UI feedback and reduces redundant network calls.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Tab5 UI"
participant Script as "ESPHome Script"
participant HA as "Home Assistant"
participant HVAC as "Climate Entity"
User->>UI : Tap + / - or adjust arc
UI->>Script : Update global target temp (optimistic)
Script->>HA : Call climate.set_temperature (debounced)
HA->>HVAC : Apply new temperature
HA-->>UI : Push tab5_maj_clim with updated state
UI->>UI : Recolor icons and refresh labels
```

**Diagram sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_card.yaml:92-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L128)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Detailed Component Analysis

### Compact Climate Card
- Displays current temperatures for multiple zones and a target temperature
- +/- buttons update the target optimistically and invoke a debounced script to send a single set_temperature call after rapid taps
- Tapping the target opens the full-screen climate popup

Key behaviors:
- Optimistic UI updates for immediate feedback
- Debounce groups rapid taps into one command
- Opens popup for advanced controls

**Section sources**
- [climate_card.yaml:92-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L128)

### Full-Screen Climate Popup
- Mode card: selects HVAC modes (cool, heat, dry, fan_only, off) using templates and a dedicated off button
- Temperature card: arc thermostat (16–30 °C) with center target label and +/- buttons; adjusts are debounced
- Options card: presets (eco/away, boost), fan quiet toggle, and airflow modes (swing, windnice)

Key behaviors:
- Each button sets a global first, then calls the appropriate Home Assistant service
- Centralized recoloring script highlights active options immediately
- Arc thermostat updates target and triggers debounced set_temperature

**Section sources**
- [climate_popup.yaml:48-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L309)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### ESPHome API Service (tab5_maj_clim)
- Receives target temperature, current temperature, HVAC mode, preset, fan mode, and swing mode from Home Assistant
- Updates UI labels, arc value, and globals
- Triggers centralized recoloring to reflect active modes and options

Behavioral notes:
- Ensures UI stays synchronized with authoritative state from Home Assistant
- Uses LVGL functions to update labels and arc values directly

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### Debouncing Mechanism (tab5_debounce_clim_temp)
- Groups rapid +/- taps and arc adjustments into a single set_temperature call
- Enforces minimum delay before sending the command to reduce network traffic
- Forces HVAC mode to cool if the unit is off when setting temperature (device-specific behavior)

Flow:
- On user input, update global target temperature and UI
- Start/restart debounce timer
- After delay, send climate.set_temperature with current mode and target

**Section sources**
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_card.yaml:92-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L128)

### Centralized Recoloring (tab5_clim_recolor)
- Reads globals for mode, preset, fan, and swing
- Applies colors to icons and target labels based on active state
- Used both by user interactions (optimistic) and by incoming state updates (authoritative)

Highlights:
- Single source of truth for visual state
- Supports multiple swing modes including device-specific “windnice”

**Section sources**
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)
- [tab5-api-logic.yaml:195-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L195-L198)

### Globals and State Management
- Stores current climate target temperature, HVAC mode, preset, fan mode, and swing mode
- Shared across UI components and scripts to ensure consistency

Scope:
- Global variables are read/written by UI actions, scripts, and API service handlers

**Section sources**
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

### Home Assistant Automation and Push Model
- Periodically pushes climate state to the device via tab5_maj_clim
- Maps Home Assistant climate attributes to payload fields for the device
- Includes delays to avoid saturating the device’s TCP socket during other activities

Responsibilities:
- Keeps device UI synchronized with Home Assistant state
- Provides authoritative updates to correct any optimistic UI drift

**Section sources**
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)

### Arc Thermostat Implementation
- Range: 16–30 °C
- Adjustments update the target label immediately and trigger debounced set_temperature
- Center label shows target; bottom label shows current room temperature pushed by Home Assistant

Interaction:
- Dragging the arc knob updates target and schedules a single command after gesture ends
- +/- buttons follow the same optimistic + debounce pattern

**Section sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [screens.md:90-106](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L106)

### Preset Button Functionality
- Eco/Away and Boost toggles switch between preset modes and reset to none on re-tap
- Uses a template button that computes the next state, updates globals, recolors icons, and calls set_preset_mode

Behavior:
- Toggle semantics ensure predictable UX
- Immediate visual feedback via centralized recoloring

**Section sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [climate_popup.yaml:212-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L231)

## Dependency Analysis
```mermaid
graph LR
HA_Auto["Home Assistant Automation"] --> API["ESPHome API Service"]
API --> Globals["Globals"]
API --> UI["UI Labels & Arc"]
UI --> ScriptDebounce["Debounce Script"]
UI --> ScriptRecolor["Recolor Script"]
ScriptDebounce --> HA_Service["Home Assistant Service Calls"]
ScriptRecolor --> UI
```

**Diagram sources**
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

**Section sources**
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

## Performance Considerations
- Debouncing reduces repeated set_temperature calls during rapid adjustments, conserving bandwidth and device resources
- Push-only model avoids polling; Home Assistant decides when to update the device
- Delays in automation help avoid TCP saturation while audio or other streams are active
- Centralized recoloring minimizes redundant UI updates and keeps visuals consistent

Recommendations:
- Keep debounce intervals tuned to balance responsiveness and network load
- Use push-only updates and batch data where possible
- Monitor device connectivity and consider increasing push intervals if battery life is critical

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Connectivity problems: Ensure Home Assistant can reach the device and that the API service is available; check device logs for connection timeouts
- Mode synchronization issues: Verify that the automation pushes the correct HVAC mode and that the device’s globals are updated; confirm centralized recoloring runs on state updates
- Excessive updates: Confirm debouncing is active and not bypassed; review automation timing and delays
- Battery life optimization: Increase push interval, reduce UI refresh frequency, and rely on optimistic UI with debounced commands

Checkpoints:
- Validate that tab5_maj_clim receives expected payloads from Home Assistant
- Ensure globals reflect the latest state and that scripts use them consistently
- Confirm that user interactions trigger the correct Home Assistant services

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L408)
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)

## Conclusion
The Tab5 climate integration combines an optimistic UI with debounced commands and a push-based synchronization model from Home Assistant. This design delivers responsive control while minimizing network overhead and ensuring consistent state across devices. Centralized recoloring and well-defined globals provide a robust foundation for reliable climate control and easy extensibility.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Automation Patterns
- Periodic push of climate state to the device
- Event-driven updates triggered by climate entity changes
- Integration with weather and calendar data for contextual information

**Section sources**
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)

### Energy Monitoring Integration
- Use climate entity attributes (e.g., power usage if available) to drive additional dashboards or alerts
- Correlate HVAC activity with energy sensors to optimize scheduling and comfort

[No sources needed since this section provides general guidance]

### Multi-Zone Climate Control Scenarios
- Map multiple climate entities to different UI zones or tabs
- Aggregate status and allow per-zone control with consistent debouncing and recoloring logic
- Use separate globals and UI components for each zone while sharing common scripts

[No sources needed since this section provides general guidance]