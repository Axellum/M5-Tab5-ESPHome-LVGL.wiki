# Climate State Schemas

<cite>
**Referenced Files in This Document**
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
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
This document specifies the climate control state schemas and behaviors for the Tab5 system, focusing on how Home Assistant climate entities are synchronized to the device display. It covers:
- The climate update payload structure (target temperature, current temperature, HVAC mode, preset modes, fan speeds, swing configurations)
- Temperature value range validation and debounced updates
- Mode transition rules and preset availability handling
- State synchronization between Home Assistant and LVGL UI elements
- Examples of complete/partial updates and error conditions
- Color coding for operational states
- Integration with arc thermostat UI components and popup controls

## Project Structure
The climate feature is composed of:
- UI components for compact card and full-screen popup
- A central API logic service that receives push updates from Home Assistant
- Scripts that debounce user interactions and recolor icons based on current state
- Global variables holding the authoritative state used by both UI and scripts

```mermaid
graph TB
subgraph "UI"
CC["climate_card.yaml"]
CP["climate_popup.yaml"]
HVC["climate_hvac_mode_btn.yaml"]
PRESET["climate_preset_toggle_btn.yaml"]
end
subgraph "Logic"
API["tab5-api-logic.yaml<br/>service: tab5_maj_clim"]
SCRIPTS["tab5-scripts.yaml<br/>scripts: tab5_debounce_clim_temp,<br/>tab5_clim_recolor"]
GLOBALS["tab5-globals.yaml<br/>globals: clim_target_temp,<br/>clim_hvac_mode, clim_preset_mode,<br/>clim_fan_mode, clim_swing_mode"]
end
HA["Home Assistant<br/>climate entity"]
CC --> |User taps ± or target| SCRIPTS
CP --> |Arc/±/Mode/Preset/Fan/Swing| SCRIPTS
HVC --> |HVAC mode change| SCRIPTS
PRESET --> |Preset toggle| SCRIPTS
SCRIPTS --> |homeassistant.service calls| HA
HA --> |Push via automation| API
API --> |Update globals + UI| GLOBALS
GLOBALS --> |Read by scripts/UI| SCRIPTS
GLOBALS --> |Display values| CC
GLOBALS --> |Display values| CP
```

**Diagram sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

## Core Components
- Compact climate card: displays room temperatures and a glass overlay with target temperature and ± buttons. Tapping the target opens the popup.
- Full-screen climate popup: three glass cards for MODE, TEMPERATURE, OPTIONS. Includes an arc thermostat (16–30 °C), ± buttons, presets (eco/away, boost), quiet fan toggle, and swing options (swing/stop, windnice).
- API logic service: receives push updates from Home Assistant and sets global state and UI labels.
- Scripts: debounce temperature changes and apply consistent icon coloring based on current state.
- Globals: hold the authoritative climate state used across UI and scripts.

Key responsibilities:
- User input (card and popup) updates globals optimistically and triggers debounced commands to Home Assistant.
- Home Assistant pushes back authoritative state via the API service, which re-renders UI and colors.

**Section sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

## Architecture Overview
The system uses an optimistic UI pattern with debounced writes and authoritative push-back from Home Assistant.

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "LVGL UI<br/>climate_card / climate_popup"
participant SC as "Scripts<br/>tab5_debounce_clim_temp / tab5_clim_recolor"
participant HA as "Home Assistant<br/>climate entity"
participant API as "API Logic<br/>tab5_maj_clim"
U->>UI : Tap ± or adjust arc
UI->>SC : Update clim_target_temp (optimistic)
UI->>SC : Execute tab5_debounce_clim_temp
SC->>HA : climate.set_temperature (after delay)
Note over SC,HA : Debounce groups rapid taps into one call
HA-->>API : Push state (target/current/mode/preset/fan/swing)
API->>SC : Set globals and call tab5_clim_recolor
SC->>UI : Recolor icons and update labels
```

**Diagram sources**
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

## Detailed Component Analysis

### Climate Update Payload Schema
The push payload received by the Tab5 API service contains:
- target: string representing the target temperature (float)
- current: string representing the current room temperature (float)
- mode: string representing HVAC mode
- preset: string representing preset mode
- fan: string representing fan speed/mode
- swing: string representing airflow swing configuration

Behavior:
- The service parses strings to floats for temperatures and updates globals and UI labels accordingly.
- After setting globals, it executes the centralized recolor script to reflect the new state visually.

Validation and constraints:
- Target temperature is clamped to 16–30 °C at the UI level before sending.
- When the HVAC mode is off, set_temperature forces hvac_mode to cool to satisfy device constraints.

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### Temperature Value Range Validation
- Arc thermostat min/max: 16–30 °C
- ± buttons clamp to 16–30 °C per step
- Step size: 0.5 °C
- Debounce: 250 ms; only one climate.set_temperature per gesture

```mermaid
flowchart TD
Start(["User adjusts target"]) --> ClampMin["Clamp to >= 16.0"]
ClampMin --> ClampMax["Clamp to <= 30.0"]
ClampMax --> UpdateGlobal["Set clim_target_temp"]
UpdateGlobal --> UpdateUI["update_clim_target_ui()"]
UpdateUI --> Debounce["tab5_debounce_clim_temp (250ms)"]
Debounce --> Send{"HVAC mode == off?"}
Send -- Yes --> ForceCool["Force hvac_mode=cool for set_temperature"]
Send -- No --> UseCurrent["Use current hvac_mode"]
ForceCool --> CallHA["Call climate.set_temperature"]
UseCurrent --> CallHA
CallHA --> End(["Done"])
```

**Diagram sources**
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### Mode Transition Rules
- Supported HVAC modes: cool, heat, dry, fan_only, off
- Off mode:
  - UI button calls climate.turn_off
  - For temperature adjustments, if mode is off or empty, set_temperature forces hvac_mode to cool to comply with device behavior
- Mode selection:
  - Each mode button sets clim_hvac_mode optimistically, then calls tab5_clim_recolor, then sends climate.set_hvac_mode to Home Assistant

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "HVAC mode button"
participant SC as "Scripts"
participant HA as "Home Assistant"
U->>UI : Select HVAC mode
UI->>SC : Set clim_hvac_mode (optimistic)
UI->>SC : Execute tab5_clim_recolor
SC->>HA : climate.set_hvac_mode(entity, hvac_mode)
HA-->>SC : Push state via tab5_maj_clim
SC->>UI : Recolor icons based on mode
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_popup.yaml:80-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L80-L98)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_popup.yaml:80-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L80-L98)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### Preset Availability Checks
- Presets supported in UI: eco (mapped to away), boost
- Toggle behavior: tapping an active preset toggles it back to none
- Implementation:
  - Sets clim_preset_mode optimistically
  - Executes tab5_clim_recolor to highlight active preset
  - Calls climate.set_preset_mode with the computed value

Notes:
- If the underlying device does not support a preset, Home Assistant will reject or ignore the command; the push-back via tab5_maj_clim will restore correct UI state.

**Section sources**
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_popup.yaml:212-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L231)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### Fan Speeds and Swing Configurations
- Fan modes:
  - Quiet toggle switches between quiet and auto
  - UI sets clim_fan_mode optimistically, then calls climate.set_fan_mode
- Swing modes:
  - Two options: swing (oscillation) and windnice (gentle breeze)
  - UI toggles clim_swing_mode and calls climate.set_swing_mode
- Coloring:
  - Active fan/swing states are highlighted using tab5_clim_recolor

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Fan/Swing buttons"
participant SC as "Scripts"
participant HA as "Home Assistant"
U->>UI : Toggle fan or swing
UI->>SC : Compute new clim_fan_mode/clim_swing_mode
UI->>SC : Execute tab5_clim_recolor
SC->>HA : climate.set_fan_mode or climate.set_swing_mode
HA-->>SC : Push state via tab5_maj_clim
SC->>UI : Recolor icons for fan/swing
```

**Diagram sources**
- [climate_popup.yaml:233-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L309)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_popup.yaml:233-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L309)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### State Synchronization Mechanism
- Optimistic UI:
  - On user actions, globals are updated immediately and UI reflects changes instantly
  - Commands are sent to Home Assistant after debounce
- Authoritative sync:
  - Home Assistant pushes the real state via tab5_maj_clim
  - The service updates globals and triggers tab5_clim_recolor to ensure UI matches device state

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Optimistic : "User action"
Optimistic --> Pending : "Debounce timer starts"
Pending --> Sent : "Send to Home Assistant"
Sent --> Synced : "Receive push via tab5_maj_clim"
Synced --> Idle : "UI updated and colored"
```

**Diagram sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

**Section sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

### Color Coding System
- Target color:
  - Blue when mode is cool
  - Red when mode is heat
  - Default otherwise
- Mode icons:
  - Highlight active mode; others dimmed
- Presets:
  - Eco/away highlighted when active
  - Boost highlighted when active
- Fan:
  - Quiet/low highlighted when active
- Swing:
  - Swing/vertical/horizontal/both/on/3d highlighted when active
  - Windnice highlighted when active

```mermaid
flowchart TD
ReadState["Read globals:<br/>mode, preset, fan, swing"] --> TargetColor["Set target color:<br/>cool=blue, heat=red, else default"]
ReadState --> ModeIcons["Highlight active mode icon"]
ReadState --> PresetIcons["Highlight active preset icon"]
ReadState --> FanIcon["Highlight quiet/low fan icon"]
ReadState --> SwingIcons["Highlight swing or windnice icon"]
```

**Diagram sources**
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

**Section sources**
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

### Integration with Arc Thermostat and Popup Controls
- Arc thermostat:
  - Range 16–30 °C
  - Updates clim_target_temp and label immediately
  - Triggers debounced set_temperature
- Popup controls:
  - Mode buttons set hvac_mode
  - Preset buttons toggle preset
  - Fan and swing buttons toggle respective modes
  - All actions use optimistic updates followed by Home Assistant calls

**Section sources**
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_popup.yaml:233-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L309)

## Dependency Analysis
- UI depends on globals for display values and on scripts for actions
- Scripts depend on globals to compute commands and on Home Assistant services
- API logic depends on Home Assistant automations to push state updates
- Globals are the single source of truth read by both UI and scripts

```mermaid
graph LR
UI["UI Components"] --> G["Globals"]
UI --> S["Scripts"]
S --> HA["Home Assistant Services"]
HA --> API["API Logic"]
API --> G
G --> UI
```

**Diagram sources**
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Performance Considerations
- Debouncing temperature changes reduces network load and prevents redundant commands during rapid interactions
- Optimistic UI improves perceived responsiveness by updating labels immediately
- Centralized recolor script avoids duplicated logic and ensures consistent visuals

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Rapid taps not applying temperature:
  - Ensure debounce is functioning; verify that only one climate.set_temperature is sent per gesture
  - Check that clim_target_temp is being clamped to 16–30 °C
- Mode off preventing temperature changes:
  - Confirm that set_temperature forces hvac_mode to cool when mode is off
- UI not reflecting device state:
  - Verify that Home Assistant pushes state via tab5_maj_clim and that tab5_clim_recolor runs
- Incorrect preset highlighting:
  - Confirm preset mapping (eco maps to away) and that toggle logic returns to none when tapped again

**Section sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)

## Conclusion
The Tab5 climate system combines optimistic UI updates with debounced writes and authoritative push-back from Home Assistant to deliver responsive and accurate control. Temperature clamping, mode-specific behavior, and centralized recoloring ensure consistent user experience. The defined schemas and flows provide a robust foundation for integrating with various climate devices while maintaining clear separation between UI, logic, and external services.

[No sources needed since this section summarizes without analyzing specific files]