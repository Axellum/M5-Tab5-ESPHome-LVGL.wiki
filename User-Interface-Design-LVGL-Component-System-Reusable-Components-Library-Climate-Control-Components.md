# Climate Control Components

<cite>
**Referenced Files in This Document**
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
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
This document explains the climate control system implemented for the Tab5 device, focusing on:
- The compact climate card for quick temperature display and controls
- The full-screen climate popup with advanced HVAC settings
- Mode selection (cool/heat/dry/fan/off) via a reusable button template
- Preset toggles (eco/boost) via a toggle button template
- The arc thermostat implementation with 320px radius touch controls
- Temperature adjustment mechanisms with optimistic UI updates and debounced Home Assistant calls
- Airflow and swing control integration
- Configuration for different HVAC entity types and custom preset mappings
- Performance optimizations for smooth user interactions

## Project Structure
The climate system is composed of LVGL UI components defined in YAML and coordinated by ESPHome scripts and API services. Key files:
- Compact card: climate_card.yaml
- Full popup: climate_popup.yaml
- Reusable templates: climate_hvac_mode_btn.yaml, climate_preset_toggle_btn.yaml
- Shared state: tab5-globals.yaml
- Debounce and recoloring logic: tab5-scripts.yaml
- Home Assistant push updates: tab5-api-logic.yaml

```mermaid
graph TB
Card["climate_card.yaml"] --> Popup["climate_popup.yaml"]
Popup --> HVACTpl["climate_hvac_mode_btn.yaml"]
Popup --> PresetTpl["climate_preset_toggle_btn.yaml"]
Card --> Scripts["tab5-scripts.yaml"]
Popup --> Scripts
Scripts --> Globals["tab5-globals.yaml"]
Scripts --> HA["tab5-api-logic.yaml"]
HA --> Card
HA --> Popup
```

**Diagram sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Core Components
- climate_card: Compact view showing room temperatures and a glassy control zone with target temperature and ± buttons. Tapping the target opens the climate popup.
- climate_popup: Full-screen modal with three cards:
  - MODE: HVAC mode selection (cool/heat/dry/fan_only/off)
  - TEMPERATURE: 320px arc thermostat with adjustable knob, center target label, ± buttons, and current room temperature
  - OPTIONS: Presets (eco/away mapped to “eco”, boost), fan quiet toggle, swing modes (swing/stop and windnice/brise)
- climate_hvac_mode_btn: Template for HVAC mode buttons that set clim_hvac_mode, trigger recoloring, and call climate.set_hvac_mode
- climate_preset_toggle_btn: Template for preset toggles that flip between a preset and “none” and call climate.set_preset_mode
- Shared globals: clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
- Debounce script: tab5_debounce_clim_temp groups rapid taps into a single climate.set_temperature call after a delay
- Recolor script: tab5_clim_recolor centralizes icon colors based on current globals

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)

## Architecture Overview
The system uses an optimistic UI pattern:
- User interaction updates local globals immediately and refreshes UI labels
- A debounce script delays the actual Home Assistant service call to avoid spamming the backend during rapid taps
- Home Assistant pushes authoritative state back via tab5_maj_clim, which updates globals and triggers centralized recoloring

```mermaid
sequenceDiagram
participant U as "User"
participant Card as "climate_card.yaml"
participant Popup as "climate_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant HA as "Home Assistant"
participant API as "tab5-api-logic.yaml"
U->>Card : Tap ± or target
Card->>Scripts : Update clim_target_temp + update_clim_target_ui()
Card->>Scripts : Execute tab5_debounce_clim_temp
Note over Card,Scripts : Optimistic UI update; no immediate HA call
U->>Popup : Adjust arc or tap ±
Popup->>Scripts : Update clim_target_temp + update_clim_target_ui()
Popup->>Scripts : Execute tab5_debounce_clim_temp
Scripts-->>HA : After delay, call climate.set_temperature
HA-->>API : Push updated state via tab5_maj_clim(target,current,mode,preset,fan,swing)
API->>Scripts : Set globals and execute tab5_clim_recolor
Scripts-->>Card : Update labels and arc values
Scripts-->>Popup : Update labels and arc values
```

**Diagram sources**
- [climate_card.yaml:84-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L84-L128)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Detailed Component Analysis

### Compact Climate Card
- Displays room temperatures outside the glass control zone
- Glassy control zone contains:
  - Target temperature label
  - Invisible click area to open the climate popup
  - Minus and plus buttons with optimistic updates and debounced HA calls
- Uses shared global clim_target_temp and update_clim_target_ui to reflect changes instantly

```mermaid
flowchart TD
Start(["Tap ±"]) --> Clamp["Clamp value within 16–30 °C"]
Clamp --> UpdateGlobal["Update clim_target_temp"]
UpdateGlobal --> UpdateUI["update_clim_target_ui()"]
UpdateUI --> Debounce["Execute tab5_debounce_clim_temp"]
Debounce --> End(["After delay, call climate.set_temperature"])
```

**Diagram sources**
- [climate_card.yaml:84-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L84-L128)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)

### Full Climate Popup
- Three-card layout:
  - MODE: HVAC mode buttons using climate_hvac_mode_btn template
  - TEMPERATURE: 320px arc thermostat with adjustable knob, center target label, ± buttons, and current room temperature
  - OPTIONS: Presets (eco/away and boost), fan quiet toggle, swing modes (swing/stop and windnice/brise)
- Arc thermostat:
  - Range 16–30 °C, 320x320 size
  - Updates clim_target_temp and UI immediately
  - Triggers debounced set_temperature
- Swing and airflow:
  - Toggle swing between swing and stop
  - Separate button for windnice (brise)
  - Both update clim_swing_mode and call climate.set_swing_mode
- Fan quiet:
  - Toggle between quiet and auto
  - Updates clim_fan_mode and calls climate.set_fan_mode

```mermaid
classDiagram
class ClimatePopup {
+arc_temp_popup : arc
+clim_target_popup : label
+val_temp_int_popup : label
+popup_btn_clim_cool : button
+popup_btn_clim_heat : button
+popup_btn_clim_dry : button
+popup_btn_clim_fan : button
+popup_btn_clim_off : button
+popup_btn_clim_eco : button
+popup_btn_clim_boost : button
+popup_btn_clim_quiet : button
+popup_btn_clim_swing : button
+popup_btn_clim_windnice : button
}
class GlobalState {
+clim_target_temp : float
+clim_hvac_mode : string
+clim_preset_mode : string
+clim_fan_mode : string
+clim_swing_mode : string
}
ClimatePopup --> GlobalState : "reads/writes"
```

**Diagram sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

**Section sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)

### HVAC Mode Button Template
- Parameters: suffix, hvac_mode, icon, label_text
- Behavior:
  - Sets clim_hvac_mode optimistically
  - Executes tab5_clim_recolor to highlight active mode
  - Calls climate.set_hvac_mode with entity_id from configuration

```mermaid
sequenceDiagram
participant U as "User"
participant Btn as "climate_hvac_mode_btn.yaml"
participant Scripts as "tab5-scripts.yaml"
participant HA as "Home Assistant"
U->>Btn : Tap mode button
Btn->>Btn : Set clim_hvac_mode
Btn->>Scripts : Execute tab5_clim_recolor
Btn->>HA : Call climate.set_hvac_mode(entity_id, hvac_mode)
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [tab5-scripts.yaml:408-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L490)

**Section sources**
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)

### Preset Toggle Button Template
- Parameters: suffix, preset_name, icon, label_text
- Behavior:
  - Toggles between preset_name and "none"
  - Updates clim_preset_mode optimistically
  - Executes tab5_clim_recolor
  - Calls climate.set_preset_mode with entity_id from configuration

```mermaid
sequenceDiagram
participant U as "User"
participant Btn as "climate_preset_toggle_btn.yaml"
participant Scripts as "tab5-scripts.yaml"
participant HA as "Home Assistant"
U->>Btn : Tap preset button
Btn->>Btn : Toggle clim_preset_mode (preset <-> none)
Btn->>Scripts : Execute tab5_clim_recolor
Btn->>HA : Call climate.set_preset_mode(entity_id, preset_mode)
```

**Diagram sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:408-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L490)

**Section sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### Arc Thermostat Implementation
- 320x320 arc with min_value=16, max_value=30
- Adjustable knob updates clim_target_temp and UI immediately
- Debounced set_temperature prevents rapid state changes
- Center label shows target temperature; current room temperature shown below

```mermaid
flowchart TD
Touch["Touch arc"] --> Value["on_value(x)"]
Value --> UpdateGlobal["Set clim_target_temp = x"]
UpdateGlobal --> UpdateUI["update_clim_target_ui()"]
UpdateUI --> Debounce["Execute tab5_debounce_clim_temp"]
Debounce --> CallHA["After delay, call climate.set_temperature"]
```

**Diagram sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)

### Airflow and Swing Integration
- Swing toggle: flips between swing and stop, updates clim_swing_mode, calls climate.set_swing_mode
- Windnice (brise): separate button toggling windnice vs stop, also calls climate.set_swing_mode
- Quiet fan: toggles between quiet and auto, updates clim_fan_mode, calls climate.set_fan_mode

```mermaid
sequenceDiagram
participant U as "User"
participant Popup as "climate_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant HA as "Home Assistant"
U->>Popup : Tap swing or windnice
Popup->>Popup : Update clim_swing_mode
Popup->>Scripts : Execute tab5_clim_recolor
Popup->>HA : Call climate.set_swing_mode(entity_id, swing_mode)
U->>Popup : Tap quiet
Popup->>Popup : Update clim_fan_mode
Popup->>Scripts : Execute tab5_clim_recolor
Popup->>HA : Call climate.set_fan_mode(entity_id, fan_mode)
```

**Diagram sources**
- [climate_popup.yaml:233-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L309)
- [tab5-scripts.yaml:408-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L490)

**Section sources**
- [climate_popup.yaml:233-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L309)

### Debounced Update Handling
- tab5_debounce_clim_temp waits 250ms before calling climate.set_temperature
- Ensures rapid taps are grouped into a single command
- Forces hvac_mode to cool if currently off to satisfy device constraints

```mermaid
flowchart TD
Start(["Rapid taps"]) --> Queue["Queue updates in clim_target_temp"]
Queue --> Delay["Wait 250ms"]
Delay --> Resolve["Resolve final temperature"]
Resolve --> ForceMode{"Is mode off?"}
ForceMode --> |Yes| SetCool["Set hvac_mode to cool"]
ForceMode --> |No| KeepMode["Keep current mode"]
SetCool --> CallHA["Call climate.set_temperature"]
KeepMode --> CallHA
```

**Diagram sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### Centralized Recoloring
- tab5_clim_recolor reads clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
- Applies appropriate colors to icons and target labels
- Called both on optimistic taps and on authoritative state push from Home Assistant

```mermaid
flowchart TD
Trigger["On tap or HA push"] --> ReadGlobals["Read clim_* globals"]
ReadGlobals --> ComputeColors["Compute active/inactive colors"]
ComputeColors --> Apply["Apply colors to icons and labels"]
Apply --> End(["UI reflects current state"])
```

**Diagram sources**
- [tab5-scripts.yaml:408-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L490)

**Section sources**
- [tab5-scripts.yaml:408-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L490)

### Home Assistant State Push
- tab5_maj_clim receives target, current, mode, preset, fan, swing
- Updates globals and UI elements directly
- Triggers tab5_clim_recolor to ensure consistent visual state

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "tab5-api-logic.yaml"
participant Scripts as "tab5-scripts.yaml"
participant UI as "climate_card.yaml / climate_popup.yaml"
HA->>API : Call tab5_maj_clim(target,current,mode,preset,fan,swing)
API->>API : Parse payload and set globals
API->>UI : Update labels and arc values
API->>Scripts : Execute tab5_clim_recolor
Scripts-->>UI : Apply colors to icons and targets
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L490)

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Dependency Analysis
- climate_card depends on:
  - tab5_scripts for debouncing and UI updates
  - tab5_globals for clim_target_temp
  - climate_popup for opening the modal
- climate_popup depends on:
  - climate_hvac_mode_btn and climate_preset_toggle_btn templates
  - tab5_scripts for debouncing and recoloring
  - tab5_globals for all clim_* states
  - tab5_api_logic for authoritative state updates
- Templates depend on:
  - tab5_scripts for recoloring
  - tab5_globals for state management
  - Configuration variables for entity_id and parameters

```mermaid
graph LR
Card["climate_card.yaml"] --> Scripts["tab5-scripts.yaml"]
Card --> Globals["tab5-globals.yaml"]
Popup["climate_popup.yaml"] --> HVACTpl["climate_hvac_mode_btn.yaml"]
Popup --> PresetTpl["climate_preset_toggle_btn.yaml"]
Popup --> Scripts
Popup --> Globals
Scripts --> HA["tab5-api-logic.yaml"]
HA --> Card
HA --> Popup
```

**Diagram sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Performance Considerations
- Debounced temperature updates reduce network load and prevent device conflicts
- Optimistic UI updates provide immediate feedback without waiting for Home Assistant responses
- Centralized recoloring minimizes redundant color calculations across multiple components
- Arc thermostat range clamping avoids invalid values and reduces error handling overhead
- Template reuse reduces YAML duplication and improves maintainability

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If temperature does not update:
  - Verify debounced script is executing and not blocked
  - Check that clim_target_temp is being updated locally
  - Ensure Home Assistant service calls are reaching the climate entity
- If icons are not colored correctly:
  - Confirm tab5_clim_recolor is called after state changes
  - Verify globals contain expected values
  - Check that UI element IDs exist when recoloring runs
- If popup does not open:
  - Ensure animate_popup_open is called with correct popup ID
  - Verify modal_scrim and modal_header includes are properly configured

**Section sources**
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Conclusion
The climate control system combines responsive UI components with robust state management and performance optimizations. The optimistic update pattern ensures smooth interactions while debouncing prevents excessive backend calls. Centralized recoloring and reusable templates maintain consistency and simplify customization. The architecture supports different HVAC entities and preset mappings through configurable templates and shared globals.

[No sources needed since this section summarizes without analyzing specific files]