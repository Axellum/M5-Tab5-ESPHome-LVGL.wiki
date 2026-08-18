# Climate Control Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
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

## Introduction
This document provides detailed API documentation for the ESPHome climate control service tab5_maj_clim used to synchronize HVAC entity state with the Tab5 device UI. It explains how target temperature, current temperature, HVAC mode (cool/heat/dry/fan/off), preset modes (eco/boost/none), fan modes, and swing settings are pushed from Home Assistant to the device, how the UI updates through the arc thermostat and popup components, and how a centralized recoloring script keeps icons consistent. It also includes examples of calling the service from Home Assistant automations, formatting temperatures with degree symbols, and maintaining synchronization between device state and display. Finally, it outlines how climate controls integrate with other system features such as alarm scheduling based on work hours.

## Project Structure
The climate control feature spans several files:
- Service definition and UI update logic live in the ESPHome API logic file.
- Centralized icon recoloring is implemented in the scripts file.
- The UI components define the compact card and the full-screen popup that render the thermostat arc, labels, and buttons.
- Home Assistant automation examples show how to call the service with data from a climate entity.
- Documentation describes the two-level control model (compact card and popup).

```mermaid
graph TB
HA["Home Assistant<br/>automation"] --> |calls| SVC["ESPHome service<br/>tab5_maj_clim"]
SVC --> UI["LVGL UI objects<br/>labels + arc"]
SVC --> G["Globals<br/>clim_target_temp,<br/>clim_hvac_mode,<br/>clim_preset_mode,<br/>clim_fan_mode,<br/>clim_swing_mode"]
G --> RECOLOR["Centralized script<br/>tab5_clim_recolor"]
RECOLOR --> ICONS["Mode/preset/fan/swing<br/>icons"]
UI --> POPUP["Climate popup<br/>arc + labels"]
UI --> CARD["Compact card<br/>target label"]
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [climate_popup.yaml:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L200)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)
- [screens.md:90-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L103)

## Core Components
- Service tab5_maj_clim: Accepts string parameters for target temperature, current temperature, HVAC mode, preset mode, fan mode, and swing mode. Converts temperature strings to floats, updates LVGL labels and arc, sets globals, then triggers centralized recoloring.
- Centralized recoloring script tab5_clim_recolor: Reads the four climate globals and applies active/inactive colors to mode, preset, fan quiet, swing, and windnice icons; also colors the target value based on HVAC mode.
- UI components:
  - Compact card displays the target temperature and allows ± adjustments with optimistic UI updates and debounced calls to Home Assistant.
  - Popup contains an arc thermostat (16–30 °C), center target label, room temperature label, and option buttons for presets, fan quiet, swing, and windnice.

Key behaviors:
- Temperature values are formatted with one decimal place; current temperature includes a degree symbol and unit.
- Mode-based coloring: cool targets blue, heat targets red, others white.
- Presets eco/away and boost toggle active colors; fan quiet and swing states highlight their respective icons.

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)

## Architecture Overview
The flow begins when Home Assistant pushes climate state to the device via the tab5_maj_clim service. The service converts string inputs to numeric types where needed, updates UI elements directly, writes state into globals, and delegates visual styling to the centralized recoloring script. User interactions in the UI perform optimistic updates by setting globals and invoking the recoloring script before sending commands to Home Assistant. Debouncing ensures rapid taps only trigger a single set_temperature call.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome service<br/>tab5_maj_clim"
participant UI as "LVGL UI"
participant SCR as "Script<br/>tab5_clim_recolor"
HA->>ESP : Call service with target,current,mode,preset,fan,swing
ESP->>UI : Update target label(s) and arc value
ESP->>UI : Update current temperature label with degree symbol
ESP->>ESP : Set globals clim_*
ESP->>SCR : Execute centralized recoloring
SCR-->>UI : Apply active/inactive colors to icons and target
Note over HA,UI : UI reflects authoritative state from HA
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

## Detailed Component Analysis

### Service: tab5_maj_clim
Purpose:
- Receives climate state from Home Assistant and synchronizes the device UI.
- Parameters:
  - target: string representing the desired temperature (converted to float internally).
  - current: string representing the current room temperature (converted to float internally).
  - mode: string HVAC mode (e.g., cool, heat, dry, fan_only, off).
  - preset: string preset mode (e.g., eco, away, boost, none).
  - fan: string fan mode (e.g., auto, low, quiet).
  - swing: string swing mode (e.g., off, vertical, horizontal, both, on, 3d, windnice).

Processing steps:
- Validates UI object references exist before updating.
- Parses target and current strings to floats.
- Updates the target temperature label in both compact card and popup.
- Sets the arc indicator value to the target temperature.
- Formats the current temperature label with one decimal place plus degree symbol and unit.
- Writes climate globals for mode, preset, fan, and swing.
- Executes the centralized recoloring script to apply consistent icon colors.

Example call from Home Assistant automation:
- The automation reads attributes from a climate entity and passes them to the service using template expressions. Replace the placeholder entity ID with your actual climate entity.

Temperature formatting:
- Target temperature is displayed with one decimal place.
- Current temperature is displayed with one decimal place followed by a degree symbol and unit.

Synchronization:
- After user actions, the UI performs optimistic updates by setting globals and running the recoloring script immediately. When Home Assistant responds with the authoritative state, tab5_maj_clim re-applies the correct state, ensuring consistency.

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [automations_examples.yaml.example:147-156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L147-L156)

### Centralized Recoloring Script: tab5_clim_recolor
Purpose:
- Single source of truth for icon colors across all climate controls.
- Reads the four climate globals and applies active or inactive colors to:
  - HVAC mode icons (cool, heat, dry, fan_only, off).
  - Preset icons (eco/away and boost).
  - Fan quiet icon.
  - Swing and windnice icons.
- Colors the target temperature label based on HVAC mode:
  - Cool: blue.
  - Heat: red.
  - Others: default text color.

Behavior highlights:
- If UI objects are not initialized, the script exits early to avoid errors.
- Uses predefined color constants for active and inactive states.
- Supports multiple swing modes including windnice for Daikin Onecta airflow.

**Section sources**
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)

### UI Components: Compact Card and Popup
Compact card:
- Displays the target temperature and allows ± adjustments.
- Optimistic UI updates set the global target temperature and refresh the label immediately.
- Debounce groups rapid taps and sends a single set_temperature command after the gesture ends.

Popup:
- Full-screen modal with three glass cards:
  - MODE: stacked HVAC mode buttons (cool, heat, dry, fan_only, off).
  - TEMPÉRATURE: arc thermostat (16–30 °C), center target label, ± buttons, and room temperature label.
  - OPTIONS: presets (eco/boost toggles), fan quiet, swing, and windnice.
- Each button sets the appropriate global and runs the recoloring script before calling Home Assistant services.
- Arc changes update the target label and trigger debounce to send a single temperature change.

Templates and factorization:
- HVAC mode buttons use a reusable template with variables for suffix, mode, icon, and label.
- Preset toggle buttons use a template that toggles between the selected preset and none.
- Some buttons remain individual due to unique service calls and lambda logic.

**Section sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [climate_popup.yaml:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L200)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [screens.md:90-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L103)

### User Interaction Flow: Temperature Adjustment
When users adjust the target temperature:
- Immediate UI feedback updates the target label and arc.
- Rapid taps are grouped by a debounce mechanism.
- A single Home Assistant service call is sent after the gesture completes.
- The authoritative state is later pushed back via tab5_maj_clim to ensure consistency.

```mermaid
flowchart TD
Start(["User tap ± or arc"]) --> UpdateTarget["Update global target temp<br/>and UI labels"]
UpdateTarget --> Debounce["Debounce timer starts"]
Debounce --> Taps{"More taps?"}
Taps --> |Yes| UpdateTarget
Taps --> |No| SendHA["Send single set_temperature to HA"]
SendHA --> AwaitState["Await authoritative state"]
AwaitState --> PushBack["Push state via tab5_maj_clim"]
PushBack --> SyncUI["Reapply UI and colors"]
SyncUI --> End(["Stable synchronized state"])
```

**Diagram sources**
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [climate_card.yaml:94-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L129)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Dependency Analysis
- The service depends on LVGL UI object IDs for labels and arcs.
- Globals act as the shared state bridge between UI interactions and the recoloring script.
- Templates reduce duplication for mode and preset buttons while preserving unique behavior for specific controls.
- Home Assistant automations provide the authoritative state push to keep the device UI synchronized.

```mermaid
graph LR
UI["UI components<br/>popup + card"] --> G["Globals<br/>clim_*"]
G --> RECOLOR["tab5_clim_recolor"]
UI --> HA["Home Assistant services<br/>set_hvac_mode / set_preset_mode / set_fan_mode / set_swing_mode"]
HA --> SVC["tab5_maj_clim"]
SVC --> UI
SVC --> G
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

## Performance Considerations
- Optimistic UI updates improve perceived responsiveness by showing changes immediately.
- Debouncing reduces network overhead by grouping rapid temperature adjustments into a single command.
- Centralized recoloring avoids duplicated logic and ensures consistent visuals across all climate controls.
- Early-exit checks prevent unnecessary processing if UI objects are not yet initialized.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Icons not updating: Ensure the recoloring script is executed after setting globals. Verify that UI object IDs referenced by the script exist.
- Target temperature not reflecting changes: Confirm that the service receives valid numeric strings for target and current, and that labels and arc IDs are correctly bound.
- Stale state after user interaction: Check that Home Assistant returns authoritative state and that tab5_maj_clim is invoked to re-sync the UI.
- Degree symbol display: Verify that the current temperature label uses the proper format string with the degree symbol and unit.

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:408-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L408-L489)
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)

## Conclusion
The tab5_maj_clim service is the central mechanism for synchronizing HVAC state between Home Assistant and the Tab5 device UI. It parses string inputs, updates LVGL elements, manages globals, and delegates styling to a centralized recoloring script. The UI employs optimistic updates and debouncing to deliver responsive interactions while maintaining consistency through authoritative state pushes. This design supports robust climate control across the compact card and popup, integrates seamlessly with Home Assistant automations, and complements other system features such as alarm scheduling based on work hours.

[No sources needed since this section summarizes without analyzing specific files]