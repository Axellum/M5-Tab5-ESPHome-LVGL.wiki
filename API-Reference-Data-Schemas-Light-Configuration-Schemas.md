# Light Configuration Schemas

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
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
This document describes the light configuration schemas and control architecture used by the Tab5 system to manage multiple light entities. It covers:
- Light entity state structures (brightness, color values, group membership)
- Multi-light control architecture for simultaneous management
- Color preset system with predefined colors and named white tones
- Brightness arc implementation with percentage display and shortcut buttons
- Examples of state updates, group operations, and color transitions
- Error handling for invalid inputs and network issues

The system integrates ESPHome UI components with Home Assistant services to provide a responsive, debounced user experience while keeping presentation logic centralized in C++.

## Project Structure
Light functionality spans several files:
- UI definitions for the light popup and color presets
- Sensors that mirror Home Assistant light states and brightness attributes
- Scripts that debounce interactions and open the light popup with synchronized state
- C++ helpers that update LVGL widgets safely and consistently
- Globals that track the currently selected light entity
- HA controls that expose screen state and navigation

```mermaid
graph TB
UI["UI: light_popup.yaml"] --> Script["Script: tab5_light_popup_show"]
UI --> Preset["Preset Button: light_color_preset_btn.yaml"]
Script --> Cpp["C++: show_light_popup_ui / sync_light_popup_brightness"]
Sensors["Sensors: tab5-sensors-domotique.yaml"] --> Cpp
Cpp --> HA["Home Assistant Services"]
Globals["Globals: current_light_entity"] --> Script
HA_Screen["HA Controls: tab5-ha-controls.yaml"] --> UI
```

**Diagram sources**
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [light_color_preset_btn.yaml:20-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L26)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-ha-controls.yaml:74-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L74-L84)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-ha-controls.yaml:74-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L74-L84)

## Core Components
- Light Popup UI: A modal with three cards — Lamp selector (Chambre/Salon/LEDs), Brightness (arc + % + shortcuts), and Colors (named whites + preset palette). All actions target the dynamic entity id(current_light_entity).
- Color Preset Buttons: Reusable template button that sends a light.turn_on with a named color.
- State Mirroring: ESPHome sensors subscribe to each light’s on/off state and brightness attribute, updating the UI via C++ helpers.
- Debounce Scripts: The brightness arc triggers a debounced script that calls light.turn_on once the interaction settles.
- C++ Helpers: Centralized functions to update icons, arcs, and labels safely, including guards for closed popups and active drags.
- Globals: current_light_entity tracks which light is being edited in the popup.
- HA Controls: Expose the current screen name, including “Lights” when the light popup is visible.

**Section sources**
- [light_popup.yaml:43-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L139)
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [light_popup.yaml:273-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-ha-controls.yaml:74-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L74-L84)

## Architecture Overview
The multi-light control architecture uses a shared popup that dynamically targets one light at a time via a global variable. When opened, it reads the current on/off state and brightness from ESPHome sensors and renders them into LVGL widgets. User interactions either call Home Assistant services directly (toggle, turn off all) or go through debounced scripts (brightness arc). Real-time updates flow back from Home Assistant to ESPHome sensors, which push changes to the UI via C++ helpers.

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Popup UI"
participant S as "ESPHome Script"
participant H as "Home Assistant"
participant L as "Light Entity"
U->>UI : Open light popup
UI->>S : Execute tab5_light_popup_show(light_idx)
S->>H : Read light states & brightness
H-->>S : is_on[], brightness[]
S->>UI : show_light_popup_ui(...)
Note over UI : Title, selection highlight, power icon, arc synced
U->>UI : Drag brightness arc
UI->>S : Execute tab5_debounce_light_brightness
S->>H : light.turn_on(entity_id=current_light_entity, brightness=arc_value)
H-->>L : Apply brightness
L-->>H : New brightness attribute
H-->>UI : Sensor update -> sync_light_popup_brightness()
UI->>UI : Update arc and % label
```

**Diagram sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)

## Detailed Component Analysis

### Light Entity State Model
- Brightness: Represented as an integer 0–255 in the LVGL arc; displayed as a percentage (0–100%) in the label. The arc value is clamped to 0–255 before rendering.
- Color: Two mechanisms:
  - Named whites via color_name (e.g., warmwhite, navajowhite, white).
  - Preset colors via color_name using standard names (e.g., gold, orange, red, blue, green).
- Group Membership: A “Turn off all” action targets a comma-separated list of light entities to switch them off together.

Data flows:
- On/off state and brightness are mirrored by ESPHome sensors bound to Home Assistant light entities.
- The popup reads these sensors to initialize and continuously refresh the UI.

**Section sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

### Multi-Light Control Architecture
- Shared Popup: A single popup instance manages three logical lights (Chambre, Salon, LEDs). Selection is tracked by index and reflected visually.
- Dynamic Targeting: All service calls use the dynamic id(current_light_entity) so the same UI can control any selected light without hardcoding entity IDs.
- Global Context: current_light_entity is set when opening the popup and drives which sensor updates apply to the UI.

```mermaid
flowchart TD
Start(["Open Popup"]) --> Select["Set current_light_entity<br/>and read is_on[], brightness[]"]
Select --> Render["Render title, selection, power icon, arc"]
Render --> Interact{"User Action?"}
Interact --> |Toggle| Toggle["Call light.toggle on current_light_entity"]
Interact --> |All Off| AllOff["Call light.turn_off on grouped entities"]
Interact --> |Brightness| Bright["Debounced light.turn_on with brightness"]
Interact --> |Color| Color["Call light.turn_on with color_name"]
Toggle --> Sync["Sensor updates -> UI sync"]
AllOff --> Sync
Bright --> Sync
Color --> Sync
Sync --> End(["Updated UI"])
```

**Diagram sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:103-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L139)
- [light_popup.yaml:153-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L271)
- [light_popup.yaml:285-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L368)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

**Section sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:43-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L139)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

### Color Preset System
- Named Whites: Three buttons send color_name values representing white temperature variants.
- Preset Palette: A 4×3 grid of round buttons applies standard color names to the selected light. Each button is a reusable template that injects the color_name payload.

Usage examples:
- Warm white: send color_name = warmwhite
- Blue: send color_name = blue
- Green: send color_name = green

**Section sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Brightness Arc Implementation
- Arc Range: 0–255 mapped to 0–100% display.
- Live Percentage Label: Updated on every arc change.
- Debounced Updates: A script delays sending light.turn_on until the user stops dragging, preventing excessive network calls.
- Shortcuts: Four buttons set specific percentages (10%, 35%, 65%, 100%) and immediately update both the arc and label.

```mermaid
flowchart TD
A["Arc value changed"] --> B["Update % label"]
B --> C["Execute debounce script"]
C --> D{"Idle timeout elapsed?"}
D --> |No| E["Restart delay"]
D --> |Yes| F["Send light.turn_on with brightness"]
F --> G["HA returns new brightness"]
G --> H["sync_light_popup_brightness updates arc and label"]
```

**Diagram sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [light_popup.yaml:191-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L191-L271)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

**Section sources**
- [light_popup.yaml:153-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L271)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

### Group Operations
- Turn Off All: A single button calls light.turn_off with a comma-separated list of all three light entities, enabling coordinated shutdown.

Example operation:
- Press “Turn off all” to switch Chambre, Salon, and LEDs off simultaneously.

**Section sources**
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)

### Examples of State Updates, Group Operations, and Color Transitions
- State update: Adjust brightness via arc; the debounced script sends a single update after the drag ends; the UI reflects the new brightness.
- Group operation: Use “Turn off all” to switch multiple lights off in one action.
- Color transition: Tap a preset color button to apply a named color to the selected light.

**Section sources**
- [light_popup.yaml:153-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L271)
- [light_popup.yaml:285-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L368)
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

## Dependency Analysis
Key dependencies and relationships:
- UI depends on scripts to open the popup and synchronize state.
- Sensors depend on Home Assistant light entities and push updates to C++ helpers.
- C++ helpers depend on LVGL objects and guard against invalid states (hidden popup, active drag).
- Globals provide the current light context across UI and scripts.
- HA controls report the current screen, including when the light popup is open.

```mermaid
graph LR
UI["light_popup.yaml"] --> Script["tab5-scripts.yaml"]
Script --> Cpp["tab5_custom.cpp"]
Sensors["tab5-sensors-domotique.yaml"] --> Cpp
Cpp --> UI
Globals["tab5-globals.yaml"] --> Script
HAControls["tab5-ha-controls.yaml"] --> UI
```

**Diagram sources**
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-ha-controls.yaml:74-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L74-L84)

**Section sources**
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-ha-controls.yaml:74-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L74-L84)

## Performance Considerations
- Debouncing: Brightness adjustments are debounced to avoid flooding Home Assistant with requests during continuous slider movement.
- Conditional Updates: Brightness synchronization skips updates when the popup is hidden or when the user is actively dragging the arc, preventing visual jitter.
- Clamping: Arc values are clamped to valid ranges to ensure consistent behavior even if unexpected values arrive.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Invalid color values: If a color_name is not supported by the light, Home Assistant will reject the command. Verify the color name exists in your light integration.
- Out-of-range brightness settings: The arc enforces 0–255 internally; the percentage label displays 0–100%. If brightness appears incorrect, check the underlying light’s brightness scale and ensure the device supports the requested level.
- Network connectivity issues: During rapid brightness changes, only one request is sent after the user stops dragging. If the device is offline, the UI may lag behind; reconnecting will resynchronize via sensor updates.
- Popup state conflicts: If the popup is closed or the arc is being dragged, brightness updates from Home Assistant are ignored to prevent knob jumping. Ensure you are not interacting with the arc when expecting immediate sync.

**Section sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [light_popup.yaml:191-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L191-L271)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

## Conclusion
The Tab5 light system provides a robust, user-friendly interface for controlling multiple lights with precise brightness and color management. By centralizing UI updates in C++, debouncing network calls, and mirroring Home Assistant state through ESPHome sensors, it delivers a smooth and reliable experience. The modular design makes it easy to extend with additional lights, colors, or grouping strategies while maintaining consistency and performance.