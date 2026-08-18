# Climate Control System

<cite>
**Referenced Files in This Document**
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the climate control system that integrates Home Assistant HVAC entities with a compact dashboard card and a near-fullscreen popup. The UI provides three glass cards: Mode (stacked cool/heat/dry/fan/off), Temperature (a 320px arc thermostat with optimistic target updates), and Options (presets eco/boost, quiet fan mode, and airflow controls including swing and Daikin “Brise” windnice). It covers entity mapping, service call patterns, debounced temperature updates, dimmed states when off, real-time temperature display with color coding, and performance considerations for smooth interactions and efficient state synchronization.

## Project Structure
The climate feature is composed of LVGL UI components and ESPHome services/scripts that bridge to Home Assistant:
- Compact dashboard card for quick target adjustments and opening the full popup
- Near-fullscreen popup with three glass cards for comprehensive control
- Reusable button templates for HVAC modes and preset toggles
- Centralized scripts for recoloring icons and debouncing temperature changes
- API logic service to push authoritative state from Home Assistant back to the device
- Entity mapping file that binds the UI to the actual Home Assistant climate entity

```mermaid
graph TB
UI_Card["Compact Card<br/>climate_card.yaml"] --> Popup["Popup<br/>climate_popup.yaml"]
Popup --> BtnMode["HVAC Mode Buttons<br/>climate_hvac_mode_btn.yaml"]
Popup --> BtnPreset["Preset Toggle Buttons<br/>climate_preset_toggle_btn.yaml"]
Popup --> ArcTemp["Arc Thermostat<br/>320px"]
Popup --> FanSwing["Fan & Airflow<br/>Quiet / Swing / Windnice"]
UI_Card -.-> Debounce["Debounce Temp<br/>tab5_debounce_clim_temp"]
Popup -.-> Debounce
Debounce --> HA["Home Assistant<br/>climate.set_temperature"]
BtnMode --> HA
BtnPreset --> HA
FanSwing --> HA
HA -. State Push .-> API["tab5_maj_clim<br/>tab5-api-logic.yaml"]
API --> Recolor["Recolor Icons<br/>tab5_clim_recolor"]
Recolor --> UI_Card
Recolor --> Popup
```

**Diagram sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)

**Section sources**
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [user_entities.yaml:18-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L18-L19)

## Core Components
- Compact dashboard card: Shows current room temperatures and a central target value within a glass-styled zone. Tapping the target opens the popup; +/- buttons adjust the target optimistically and trigger a debounced update.
- Near-fullscreen popup: Three glass cards:
  - Mode: stacked buttons for cool, heat, dry, fan_only, and off
  - Temperature: 320px arc thermostat with center target label and +/- buttons
  - Options: presets (eco/away and boost), quiet fan toggle, swing toggle, and windnice toggle
- Button templates: Reusable definitions for HVAC mode buttons and preset toggle buttons
- Scripts:
  - tab5_debounce_clim_temp: Groups rapid taps into a single set_temperature call
  - tab5_clim_recolor: Centralized icon coloring based on current globals
- API service:
  - tab5_maj_clim: Authoritative state push from Home Assistant updating targets, current temp, modes, presets, fan, and swing

**Section sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Architecture Overview
The system uses an optimistic UI pattern combined with debounced service calls and authoritative state pushes:
- User interactions immediately update local globals and UI colors without waiting for Home Assistant
- Temperature changes are debounced to avoid flooding Home Assistant with set_temperature calls
- Home Assistant periodically pushes the authoritative state via tab5_maj_clim, which re-applies values and triggers centralized recoloring
- Entity mapping ties UI actions to the correct Home Assistant climate entity

```mermaid
sequenceDiagram
participant U as "User"
participant C as "Climate Card<br/>climate_card.yaml"
participant P as "Popup<br/>climate_popup.yaml"
participant S as "Scripts<br/>tab5-scripts.yaml"
participant A as "API Logic<br/>tab5-api-logic.yaml"
participant H as "Home Assistant"
U->>C : Tap + or -
C->>S : Update clim_target_temp + call debounce
S-->>H : Set temperature (debounced)
Note over S,H : Rapid taps grouped into one call
U->>P : Adjust arc or press mode/preset/fan/swing
P->>S : Update globals + recolor icons
P->>H : Call appropriate climate service
H-->>A : Push state (target/current/mode/preset/fan/swing)
A->>S : Execute recolor script
S-->>C : Update labels/colors
S-->>P : Update labels/colors
```

**Diagram sources**
- [climate_card.yaml:94-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L129)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_popup.yaml:235-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L235-L309)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Detailed Component Analysis

### Compact Dashboard Card
- Glass-styled control zone displays the target temperature and +/- buttons
- Tapping the target opens the full-screen popup
- +/- buttons update the global target optimistically and invoke the debounce script to send a single set_temperature after user interaction settles

Key behaviors:
- Optimistic UI: immediate visual feedback before Home Assistant responds
- Debounced updates: prevents rapid-fire commands during fast tapping
- Bounds: clamps target between configured min/max values

**Section sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)

### Near-Fullscreen Popup
Three glass cards provide comprehensive control:

- Mode card: Stacked buttons for cool, heat, dry, fan_only, and off
  - Each button sets the HVAC mode globally, recolors icons immediately, then calls the corresponding Home Assistant service
  - Off uses a dedicated service call path

- Temperature card: 320px arc thermostat
  - Adjustable arc updates the target and invokes the debounce script
  - Center label shows the target; bottom label shows current room temperature pushed by Home Assistant

- Options card: Presets, ventilation, and airflow
  - Presets: eco/away and boost toggles using a template that toggles to none when pressed again
  - Ventilation: quiet fan mode toggle
  - Airflow: swing toggle and windnice toggle (Daikin Onecta-specific)

**Section sources**
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### Deferencing and Debounce Mechanisms
- Temperature debounce: Groups rapid +/- taps and arc adjustments into a single set_temperature call after a short delay
- Optimistic updates: Globals and UI colors are updated immediately on tap, ensuring responsive UX even if Home Assistant/Daikin cloud responses are delayed
- Authority: Home Assistant pushes authoritative state via tab5_maj_clim, which resets globals and triggers recoloring to reconcile any discrepancies

```mermaid
flowchart TD
Start(["User Interaction"]) --> UpdateGlobal["Update Global Target/Mode"]
UpdateGlobal --> Recolor["Recolor Icons Immediately"]
Recolor --> Debounce{"Debounce Timer?"}
Debounce --> |No| Wait["Wait for Stability"]
Debounce --> |Yes| SendHA["Send Home Assistant Service"]
Wait --> Debounce
SendHA --> End(["UI Synced"])
```

**Diagram sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_card.yaml:94-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L129)

**Section sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_card.yaml:94-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L129)

### Airflow Controls and Daikin “Brise” Windnice Integration
- Swing toggle: Switches between stop and swing (vertical/horizontal/both/on/3d depending on device capabilities)
- Windnice toggle: Dedicated control for Daikin Onecta’s windnice feature
- Both use optimistic updates and centralized recoloring to reflect active state instantly

**Section sources**
- [climate_popup.yaml:260-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L260-L309)
- [tab5-scripts.yaml:477-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L477-L489)

### Real-Time Temperature Display and Color Coding
- Target temperature color reflects mode: blue for cooling, red for heating, neutral otherwise
- Current room temperature displayed at the bottom of the temperature card
- Icon colors for modes, presets, fan, and airflow are centrally managed and updated both optimistically and authoritatively

**Section sources**
- [tab5-scripts.yaml:428-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L428-L489)
- [climate_popup.yaml:138-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L138-L198)

### Entity Mapping Configuration
- The climate entity ID used by the UI is mapped in the user entities file
- All service calls reference this mapped entity ID, decoupling UI from specific device IDs

**Section sources**
- [user_entities.yaml:18-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L18-L19)

### Service Call Patterns
- HVAC mode: climate.set_hvac_mode
- Preset mode: climate.set_preset_mode
- Fan mode: climate.set_fan_mode
- Swing mode: climate.set_swing_mode
- Turn off: climate.turn_off
- Temperature: climate.set_temperature (debounced)

All calls include the mapped entity_id and relevant data fields.

**Section sources**
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_popup.yaml:235-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L235-L309)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### Error Handling for Disconnected Devices
- The API configuration includes a reboot timeout to recover from prolonged Home Assistant disconnections
- While not specific to climate, this mechanism helps prevent zombie states where the device remains online but cannot communicate with Home Assistant
- For climate-specific unavailability, rely on Home Assistant to push state updates; if no updates arrive, the UI retains last known optimistic state until connectivity resumes

**Section sources**
- [tab5-api-logic.yaml:17-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L17-L37)

## Dependency Analysis
The climate system depends on several coordinated pieces:
- UI components define interactions and visuals
- Templates standardize repeated controls
- Scripts manage state transitions, debouncing, and styling
- API logic receives authoritative state from Home Assistant
- Entity mapping abstracts device-specific IDs

```mermaid
graph LR
Card["climate_card.yaml"] --> Popup["climate_popup.yaml"]
Popup --> ModeBtn["climate_hvac_mode_btn.yaml"]
Popup --> PresetBtn["climate_preset_toggle_btn.yaml"]
Popup --> Scripts["tab5-scripts.yaml"]
Scripts --> API["tab5-api-logic.yaml"]
API --> Scripts
Card --> Scripts
Scripts --> Entities["user_entities.yaml"]
Scripts --> Globals["tab5-globals.yaml"]
```

**Diagram sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [user_entities.yaml:18-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L18-L19)
- [tab5-globals.yaml:33-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L33-L42)

**Section sources**
- [tab5-globals.yaml:33-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L33-L42)
- [user_entities.yaml:18-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L18-L19)

## Performance Considerations
- Debounced temperature updates reduce network overhead and prevent command storms during rapid interactions
- Optimistic UI updates ensure smooth arc interactions and immediate feedback without waiting for Home Assistant round-trips
- Centralized recoloring minimizes redundant UI updates and keeps styling consistent across components
- Using a single Home Assistant instance avoids duplicate entity issues and simplifies state synchronization
- Glass cards and modal structure keep rendering lightweight while providing rich interactivity

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If temperature changes do not apply: verify debounced script execution and ensure Home Assistant is reachable; check that the mapped entity ID is correct
- If icons do not reflect state: confirm that tab5_clim_recolor is executed both on user interactions and on authoritative state pushes
- If the device appears stuck offline: review the reboot timeout behavior and network connectivity; the system will attempt recovery after prolonged disconnection
- If Daikin windnice does not respond: ensure swing/windnice toggles are sending the correct values and that Home Assistant reports the expected state

**Section sources**
- [tab5-api-logic.yaml:17-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L17-L37)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [user_entities.yaml:18-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L18-L19)

## Conclusion
The climate control system delivers a responsive, visually clear interface for HVAC management through optimistic updates, debounced commands, and authoritative state synchronization. The compact card enables quick adjustments, while the near-fullscreen popup offers comprehensive control over modes, temperature, presets, fan, and airflow—including Daikin windnice. Centralized scripts and API logic ensure consistency and reliability, while entity mapping abstracts device specifics for maintainability.

[No sources needed since this section summarizes without analyzing specific files]