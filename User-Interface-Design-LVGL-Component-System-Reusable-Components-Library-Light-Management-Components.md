# Light Management Components

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains the light management components that provide multi-light control without closing the popup, a brightness arc with live percentage display, color selection via named white presets and 12 color swatches, and efficient group control patterns. It covers configuration for different light entities, custom color palettes, group membership definitions, and performance considerations when controlling multiple lights simultaneously.

## Project Structure
The light management UI is implemented as an LVGL-based modal popup composed of three glass cards:
- Left card: light selector (three lights), power toggle, and “turn all off”
- Center card: brightness arc with live percentage and shortcut buttons
- Right card: named white presets and 12 color swatches

```mermaid
graph TB
A["light_popup.yaml"] --> B["light_color_preset_btn.yaml"]
A --> C["tab5-scripts.yaml"]
A --> D["tab5-globals.yaml"]
A --> E["tab5-sensors-domotique.yaml"]
C --> F["tab5_custom.cpp"]
E --> F
D --> C
```

**Diagram sources**
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1413-1519](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1413-L1519)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [screens.md:207-217](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L207-L217)

## Core Components
- light_popup: Full-screen modal providing multi-light selection, power toggle, brightness arc with live %, and color presets. All actions target the currently selected light entity stored in a global variable to avoid hardcoding entity IDs.
- light_color_preset_btn: Reusable circular button template used 12 times to apply named colors to the current light entity.

Key capabilities:
- Multi-light control without closing the popup by switching context via script execution.
- Brightness arc with live percentage label and debounced updates.
- Color wheel integration via named color presets (12 colors) plus three named whites.
- Group control via a single “turn all off” action targeting multiple entities.

**Section sources**
- [light_popup.yaml:43-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L139)
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

## Architecture Overview
The popup uses a shared context pattern:
- The currently controlled light entity ID is stored in a global string.
- Opening or selecting a light runs a script that sets this global and synchronizes UI state from Home Assistant states.
- Sensor updates push brightness changes back into the UI only when the popup is open and not being dragged.

```mermaid
sequenceDiagram
participant User as "User"
participant Popup as "light_popup.yaml"
participant Script as "tab5-scripts.yaml"
participant Globals as "tab5-globals.yaml"
participant Sensors as "tab5-sensors-domotique.yaml"
participant Custom as "tab5_custom.cpp"
User->>Popup : Long press / select light
Popup->>Script : Execute tab5_light_popup_show(light_idx)
Script->>Globals : Set current_light_entity
Script->>Custom : show_light_popup_ui(...)
Custom-->>Popup : Update title, selector, power icon, arc, %
Note over Popup : Popup remains open; user can switch lights
loop Brightness drag
Popup->>Script : Debounce tab5_debounce_light_brightness
Script->>HomeAssistant : light.turn_on(entity=current_light_entity, brightness)
end
loop HA state updates
Sensors->>Custom : sync_light_popup_brightness(...)
Custom-->>Popup : Update arc and % if popup open and not dragging
end
```

**Diagram sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

## Detailed Component Analysis

### light_popup: Multi-light Control Without Popup Closure
- Three selectable lights are presented as buttons. Selecting one executes a script that sets the active entity and refreshes UI elements (title, selector highlight, power icon, brightness arc).
- Power toggle targets the current light entity via a lambda returning the global entity ID.
- “Turn all off” sends a service call to multiple entities at once, enabling simple group control.

```mermaid
flowchart TD
Start(["Open/Select Light"]) --> SetEntity["Set current_light_entity<br/>via script"]
SetEntity --> SyncUI["Sync title, selector,<br/>power icon, arc, %"]
SyncUI --> Interact{"User Action?"}
Interact --> |Toggle| ToggleCurrent["light.toggle(current_light_entity)"]
Interact --> |All Off| TurnAllOff["light.turn_off(all 3 entities)"]
Interact --> |Brightness Arc| DebounceArc["Debounce + light.turn_on(brightness)"]
Interact --> |Color Preset| ApplyColor["light.turn_on(color_name)"]
DebounceArc --> End(["Update UI via sensors"])
ApplyColor --> End
ToggleCurrent --> End
TurnAllOff --> End
```

**Diagram sources**
- [light_popup.yaml:57-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L57-L139)
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [light_popup.yaml:192-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L192-L271)
- [light_popup.yaml:286-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L339)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)

**Section sources**
- [light_popup.yaml:43-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L139)
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [light_popup.yaml:273-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L339)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)

### Brightness Arc with Percentage Display and Shortcuts
- The arc ranges from 0–255 and displays a live percentage in the center.
- Dragging triggers a debounce script so only one update is sent after the finger is still.
- Shortcut buttons set common brightness levels (10%, 35%, 65%, 100%) and update both the arc and percentage label immediately.

```mermaid
flowchart TD
DragStart["Arc on_value"] --> UpdatePct["Compute % and update label"]
UpdatePct --> Debounce["Execute debounce script"]
Debounce --> Wait["Wait 200ms"]
Wait --> SendHA["light.turn_on(entity=current_light_entity,<br/>brightness=arc value)"]
SendHA --> End(["Done"])
```

**Diagram sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

**Section sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [light_popup.yaml:192-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L192-L271)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

### Color Wheel Integration via Named Presets
- Three named white presets (warm, cream, cool) use color_name values.
- Twelve round color swatches are instantiated using a reusable template, each sending a specific color_name to the current light entity.
- The template allows easy customization of displayed icon color versus actual payload color.

```mermaid
classDiagram
class LightColorPresetBtn {
+width : 78
+height : 78
+radius : 39
+bg_color : ${icon_color}
+on_short_click()
}
class LightPopupColors {
+white_presets : ["warmwhite","navajowhite","white"]
+color_swatches : ["gold","orange","orangered","red","deeppink","magenta","blueviolet","purple","blue","cyan","springgreen","green"]
}
LightPopupColors --> LightColorPresetBtn : "includes 12x"
```

**Diagram sources**
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [light_popup.yaml:286-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L339)
- [light_popup.yaml:341-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L369)

**Section sources**
- [light_popup.yaml:286-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L339)
- [light_popup.yaml:341-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Group Control Functionality
- A dedicated “turn all off” button calls the service with a list of three light entities, enabling simultaneous control across rooms.
- This provides a simple group control mechanism without requiring a separate group entity definition.

```mermaid
sequenceDiagram
participant User as "User"
participant Popup as "light_popup.yaml"
participant HA as "Home Assistant"
User->>Popup : Press "Tout éteindre"
Popup->>HA : light.turn_off([entity_light_chambre, entity_light_salon, entity_light_bureau])
HA-->>Popup : State updates propagate via sensors
```

**Diagram sources**
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)
- [user_entities.example.yaml:18-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L21)

**Section sources**
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)
- [user_entities.example.yaml:18-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L21)

### Configuration for Different Light Entity Types
- Entities are defined via substitution variables in a user-editable file, allowing mapping to any Home Assistant light entities.
- The popup references these variables through the script and sensor bindings, keeping UI logic decoupled from concrete entity IDs.

Configuration highlights:
- Global variable holds the currently selected light entity ID.
- Scripts map indices to entity IDs and titles.
- Sensors subscribe to state and brightness attributes for each light.

**Section sources**
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.example.yaml:18-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L21)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)

### Custom Color Palettes
- The palette consists of three named whites and twelve color swatches.
- Each swatch is parameterized via include variables, making it straightforward to add, remove, or reorder colors.
- The visual icon color can differ from the payload color to ensure readability on dark backgrounds.

**Section sources**
- [light_popup.yaml:286-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L286-L339)
- [light_popup.yaml:341-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Group Membership Definitions
- Group membership is defined inline in the “turn all off” action by listing the three light entity IDs.
- This approach avoids external group definitions and keeps control localized within the UI component.

**Section sources**
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)
- [user_entities.example.yaml:18-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L21)

## Dependency Analysis
The light management system integrates UI, scripts, globals, sensors, and C++ helpers:

```mermaid
graph LR
UI["light_popup.yaml"] --> Script["tab5-scripts.yaml"]
UI --> Globals["tab5-globals.yaml"]
UI --> Sensors["tab5-sensors-domotique.yaml"]
Script --> Custom["tab5_custom.cpp"]
Sensors --> Custom
UI --> Preset["light_color_preset_btn.yaml"]
```

- UI defines widgets and events.
- Scripts manage state transitions and debouncing.
- Globals store shared context (current light entity).
- Sensors push real-time updates to the UI.
- C++ helpers synchronize UI elements safely (e.g., avoiding knob jumps during drag).

**Diagram sources**
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1413-1519](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1413-L1519)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1413-1519](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1413-L1519)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

## Performance Considerations
- Debounced brightness updates prevent flooding Home Assistant with requests during drag gestures, improving responsiveness and reducing network load.
- Live percentage updates occur locally; actual service calls are deferred until the gesture ends.
- Brightness synchronization from Home Assistant is guarded to avoid interfering with user interaction (e.g., skipping updates while the arc is pressed).
- Group control via a single service call reduces overhead compared to issuing multiple individual commands.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Brightness arc does not reflect HA state: Ensure the popup is open and not being dragged; sensor updates skip during drag to prevent knob jumping.
- No effect when changing brightness: Verify debounce script is executing and that the current light entity is correctly set before opening the popup.
- Color preset has no effect: Confirm the target light supports the specified color_name and that the current light entity is set.
- Group “turn all off” does nothing: Check that all three entity IDs are correctly mapped in the user entities file and accessible to Home Assistant.

**Section sources**
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)
- [user_entities.example.yaml:18-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L21)

## Conclusion
The light management components provide a cohesive, efficient interface for multi-light control without closing the popup. They combine a brightness arc with live percentage feedback, named white presets, and a customizable palette of 12 colors. Group control is achieved through a simple service call to multiple entities. Configuration is decoupled from UI logic via globals and user entity mappings, and performance is optimized through debouncing and guarded synchronization.

[No sources needed since this section summarizes without analyzing specific files]