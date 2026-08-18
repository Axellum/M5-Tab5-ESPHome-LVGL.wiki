# Light Management Popup

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the light management popup system that allows users to select and control multiple lights simultaneously without closing the popup. It covers:
- Multi-light selection and state synchronization
- Brightness arc with live percentage display and debounced updates
- Color preset system (three named whites plus 12 color tiles)
- Shortcut buttons for common brightness levels (10/35/65/100%)
- Group control (turn all off)
- Real-time status updates from Home Assistant
- Integration points and customization options for entities, groups, and color palettes

## Project Structure
The light popup is implemented as an LVGL modal overlay composed of three cards:
- Left card: Light selector (Chambre/Salon/LEDs), power toggle, and “Turn all off” group action
- Center card: Brightness arc with live percentage label and shortcut buttons
- Right card: Three named white presets and a 4x3 grid of 12 color presets

Key files:
- UI layout and interactions: [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- Reusable color tile component: [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- Popup open logic and entity resolution: [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- Real-time brightness sync from HA: [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- Global state for current light: [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- User-configured light entities: [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- C++ helpers for UI sync and debouncing: [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)

```mermaid
graph TB
A["User Interaction<br/>light_popup.yaml"] --> B["Script: tab5_light_popup_show<br/>tab5-scripts.yaml"]
B --> C["C++ UI Sync<br/>show_light_popup_ui / sync_light_popup_brightness<br/>tab5_custom.cpp"]
B --> D["Global: current_light_entity<br/>tab5-globals.yaml"]
D --> E["Home Assistant Services<br/>light.turn_on / light.toggle / light.turn_off"]
F["HA Brightness Sensors<br/>tab5-sensors-domotique.yaml"] --> C
G["Color Preset Buttons<br/>light_color_preset_btn.yaml"] --> E
H["User Entities<br/>user_entities.yaml"] --> B
```

**Diagram sources**
- [light_popup.yaml:40-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L40-L140)
- [light_popup.yaml:141-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L272)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

## Core Components
- Multi-light selector: Three selectable light cards (Chambre, Salon, LEDs). Selection highlights the active light and updates icons based on its on/off state.
- Power toggle: Toggles the currently selected light via Home Assistant’s light.toggle service using the dynamic entity id stored in global state.
- Group control: “Turn all off” calls light.turn_off on all three configured light entities at once.
- Brightness arc: Adjustable arc (0–255) with live percentage label; updates are debounced to avoid flooding Home Assistant during drag.
- Color presets: Three named whites (warmwhite, navajowhite, white) and 12 color tiles (gold through green) that call light.turn_on with color_name.
- Real-time sync: When the popup is open, brightness changes from other sources update the arc and percentage label automatically.

**Section sources**
- [light_popup.yaml:44-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L44-L140)
- [light_popup.yaml:141-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L272)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5-custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

## Architecture Overview
The popup uses a shared global to track the currently selected light entity. Opening the popup resolves titles, states, and brightness values for all three lights and renders them. Interactions send Home Assistant services against the current entity or all entities. Real-time brightness updates from Home Assistant push back into the UI while preserving user interaction.

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Popup UI<br/>light_popup.yaml"
participant S as "Script<br/>tab5_light_popup_show"
participant G as "Globals<br/>current_light_entity"
participant C as "C++ UI Helpers<br/>tab5_custom.cpp"
participant HA as "Home Assistant"
U->>UI : Select light (tap)
UI->>S : Execute script with light_idx
S->>G : Set current_light_entity
S->>C : show_light_popup_ui(titles, is_on, brightness)
C-->>UI : Update title, selection border, power icon, arc
U->>UI : Drag brightness arc
UI->>S : Debounce script (delayed)
S->>HA : light.turn_on(entity=current_light_entity, brightness_pct)
HA-->>UI : Brightness attribute updates
UI->>C : sync_light_popup_brightness(...)
C-->>UI : Update arc and % label
```

**Diagram sources**
- [light_popup.yaml:68-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L68-L98)
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

## Detailed Component Analysis

### Multi-light Control Architecture
- The popup maintains a single global variable representing the currently selected light entity. All actions (toggle, brightness, color) target this dynamic entity rather than hard-coded IDs.
- On open, the script sets the current entity and populates UI elements:
  - Title reflects the selected light name
  - Selector borders highlight the active light
  - Power icon color reflects on/off state
  - Brightness arc and percentage reflect the current value (or zero if off)

```mermaid
flowchart TD
Start(["Open Popup"]) --> Resolve["Resolve kEntities[light_idx]"]
Resolve --> SetGlobal["Set current_light_entity"]
SetGlobal --> ReadStates["Read is_on[] and brightness[] for all lights"]
ReadStates --> Render["Render title, selection, power icon, arc, %"]
Render --> End(["Ready for interaction"])
```

**Diagram sources**
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

**Section sources**
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

### Brightness Arc and Percentage Display
- The arc ranges from 0 to 255. The percentage label is updated live as the knob moves.
- To avoid spamming Home Assistant during dragging, each movement restarts a debounce timer; only when the user stops does the system send a single light.turn_on with brightness_pct.
- If the popup is closed or the arc is being dragged, incoming brightness updates from Home Assistant are ignored to prevent UI jitter.

```mermaid
flowchart TD
DragStart["Arc on_value"] --> UpdateLabel["Update % label immediately"]
UpdateLabel --> Debounce["Restart debounce delay"]
Debounce --> Idle{"User stopped?"}
Idle --> |No| Debounce
Idle --> |Yes| SendHA["Call light.turn_on with brightness_pct"]
SendHA --> WaitSync["Wait for HA brightness updates"]
WaitSync --> SyncUI["sync_light_popup_brightness updates arc and %"]
```

**Diagram sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-376](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L376)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

**Section sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-376](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L376)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

### Color Preset System
- Named whites: warmwhite, navajowhite, white. Each sends light.turn_on with color_name to set white temperature.
- 12-color palette: gold, orange, orangered, red, deeppink, magenta, blueviolet, purple, blue, cyan, springgreen, green. Each tile calls light.turn_on with the corresponding color_name.
- Tiles are reusable components parameterized by color_name and icon_color for visual consistency.

```mermaid
classDiagram
class ColorPresetButton {
+string color_name
+on_short_click()
}
class LightPopup {
+named_whites : ["warmwhite","navajowhite","white"]
+color_tiles : ["gold","orange",...,"green"]
+call_turn_on(color_name)
}
LightPopup --> ColorPresetButton : "instantiates x12"
```

**Diagram sources**
- [light_popup.yaml:286-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L339)
- [light_popup.yaml:341-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:286-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Shortcut Buttons for Common Brightness Levels
- Four buttons set brightness to 10%, 35%, 65%, and 100% instantly.
- Each button calls light.turn_on with brightness_pct and synchronizes the arc and percentage label locally for immediate feedback.

**Section sources**
- [light_popup.yaml:192-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L192-L272)

### Group Control Functionality
- “Turn all off” triggers light.turn_off across all three configured light entities simultaneously, enabling quick group control from within the popup.

**Section sources**
- [light_popup.yaml:122-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L140)

### Real-time Status Updates
- Brightness sensors for each light publish updates to Home Assistant attributes.
- When the popup is open and the sensor matches the current entity, the UI updates the arc and percentage label without interrupting user input.

**Section sources**
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

### Integration with Home Assistant Light Entities
- All actions target the dynamic current_light_entity, which is resolved from user-defined entity mappings.
- The popup opens via a script that reads the current on/off state and brightness for all three lights to initialize the UI accurately.

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

## Dependency Analysis
- UI layer depends on scripts to resolve entities and render state.
- Scripts depend on globals to store the current entity and on C++ helpers to update LVGL widgets safely.
- Sensors bridge HA brightness attributes back to the UI, guarded by popup visibility and drag state to avoid conflicts.
- Color preset buttons reuse a single component template to reduce duplication and simplify customization.

```mermaid
graph LR
UI["light_popup.yaml"] --> Script["tab5-scripts.yaml"]
Script --> Globals["tab5-globals.yaml"]
Script --> CPP["tab5_custom.cpp"]
Sensors["tab5-sensors-domotique.yaml"] --> CPP
UI --> Sensors
UI --> Presets["light_color_preset_btn.yaml"]
Script --> Entities["user_entities.yaml"]
```

**Diagram sources**
- [light_popup.yaml:40-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L40-L140)
- [light_popup.yaml:141-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L272)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

**Section sources**
- [light_popup.yaml:40-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L40-L369)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)

## Performance Considerations
- Debounced brightness updates prevent excessive network calls during slider drags, improving responsiveness and reducing load on Home Assistant.
- Real-time brightness sync avoids updating the UI while the user is actively dragging to prevent knob jumping and ensure smooth interaction.
- Using a single reusable component for color tiles reduces memory usage and simplifies maintenance.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Brightness not updating: Ensure the popup is open and the current entity matches the sensor. The sync function ignores updates when the popup is hidden or the arc is pressed.
- No effect when pressing color tiles: Verify current_light_entity is set correctly by opening the popup from the intended light.
- Group “Turn all off” not working: Confirm all three light entities are defined in user_entities.yaml and reachable in Home Assistant.
- Arc jumps during drag: The system intentionally ignores incoming brightness updates while dragging; wait until release to see the final synced value.

**Section sources**
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1646-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1697)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

## Conclusion
The light management popup provides a cohesive, multi-light control experience with real-time feedback and efficient integration with Home Assistant. Its design separates concerns between UI, scripting, global state, and C++ helpers, enabling robust behavior during user interactions and external state changes. Customization is straightforward through user entity mappings and color preset definitions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Customization Options
- Light entities: Edit user_entities.yaml to map Chambre, Salon, and Bureau to your Home Assistant light entities.
- Group control: Modify the “Turn all off” action to include additional entities if you expand beyond three lights.
- Color palette: Extend or modify the 12-color grid in light_popup.yaml and add corresponding entries in light_color_preset_btn.yaml if you need new presets.
- White presets: Adjust the named whites (warmwhite, navajowhite, white) to match your light’s supported color names.

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [light_popup.yaml:122-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L140)
- [light_popup.yaml:286-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)