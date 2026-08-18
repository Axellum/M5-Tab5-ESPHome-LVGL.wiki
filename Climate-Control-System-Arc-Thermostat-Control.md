# Arc Thermostat Control

<cite>
**Referenced Files in This Document**
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the 320px arc thermostat control used to adjust target temperature between 16°C and 30°C on a circular LVGL arc widget. It covers:
- Smooth, touch-based temperature adjustment via an adjustable arc
- Optimistic UI updates that reflect changes immediately before Home Assistant confirms
- Debounced temperature commands to prevent rapid-fire requests
- Visual feedback through color coding (blue for cooling, red for heating, white/neutral otherwise)
- Mathematical handling of boundaries and interaction flow
- Performance considerations for smooth animations and efficient redraws during user interaction

## Project Structure
The arc thermostat spans UI definitions, C++ helpers, and ESPHome scripts:
- UI layout and widgets are defined in YAML components
- C++ provides helper functions for optimistic UI updates
- Scripts implement debouncing and centralized recoloring logic
- API logic synchronizes authoritative state from Home Assistant back to the UI

```mermaid
graph TB
A["User Interaction<br/>Touch / Buttons"] --> B["LVGL Arc Widget<br/>arc_temp_popup"]
B --> C["Optimistic Update<br/>update_clim_target_ui()"]
C --> D["Debounced Command<br/>tab5_debounce_clim_temp"]
D --> E["Home Assistant Service<br/>climate.set_temperature"]
E --> F["State Sync Back<br/>tab5_maj_clim"]
F --> G["Centralized Recolor<br/>tab5_clim_recolor"]
G --> H["UI Feedback<br/>Target Color & Icons"]
```

**Diagram sources**
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [tab5-scripts.yaml:383-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L397)
- [tab5-api-logic.yaml:171-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L171-L198)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

**Section sources**
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:171-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L171-L198)

## Core Components
- 320x320 LVGL arc widget with min/max values set to 16–30°C and adjustable mode enabled
- Optimistic update function that writes the target value to both labels and the arc
- Debounce script that groups rapid taps into a single climate.set_temperature call
- Centralized recolor script that sets target text color based on HVAC mode (cool=blue, heat=red, off/other=white)
- Compact card buttons that mirror popup behavior with optimistic updates and debouncing

Key behaviors:
- Touch or drag on the arc updates clim_target_temp immediately and triggers debounce
- Minus/Plus buttons adjust by 0.5°C with boundary clamping at 16°C and 30°C
- Target label color reflects current HVAC mode; icons reflect active modes/presets/fan/swing

**Section sources**
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)
- [climate_popup.yaml:148-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L148-L184)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [tab5-scripts.yaml:383-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L397)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

## Architecture Overview
The system uses an optimistic UI pattern:
- Immediate visual feedback is applied locally without waiting for Home Assistant confirmation
- A short delay groups multiple rapid interactions into one command
- The authoritative state from Home Assistant re-applies colors and values to ensure consistency

```mermaid
sequenceDiagram
participant U as "User"
participant W as "LVGL Arc"
participant C as "C++ Helper"
participant S as "Debounce Script"
participant HA as "Home Assistant"
participant R as "Recolor Script"
U->>W : "Drag/Adjust arc"
W-->>C : "on_value(x)"
C->>C : "update_clim_target_ui(label, arc, x)"
C->>S : "script.execute tab5_debounce_clim_temp"
Note over S : "Groups rapid taps"
S->>HA : "climate.set_temperature(hvac_mode, temperature)"
HA-->>R : "State push via tab5_maj_clim"
R->>R : "Set target color & icon states"
R-->>U : "Updated UI colors & values"
```

**Diagram sources**
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [tab5-scripts.yaml:383-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L397)
- [tab5-api-logic.yaml:171-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L171-L198)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

## Detailed Component Analysis

### 320px Arc Widget Configuration
- Size: 320x320 pixels
- Range: min_value 16, max_value 30
- Adjustable: true (touch/drag supported)
- Indicator width matches track width for consistent visuals
- Initial value set to a default within range

Behavior:
- on_value handler updates clim_target_temp and calls optimistic UI update
- Triggers debounce script to send a single climate.set_temperature after interaction settles

**Section sources**
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)

### Optimistic UI Updates
- update_clim_target_ui formats the target temperature string and applies it to the label
- If an arc pointer is provided, lv_arc_set_value updates the indicator immediately
- In the compact card, only the label is updated since there is no arc

Purpose:
- Provides immediate visual feedback to the user
- Reduces perceived latency while awaiting Home Assistant confirmation

**Section sources**
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)

### Debounced Temperature Commands
- tab5_debounce_clim_temp waits 250ms then sends climate.set_temperature once per gesture
- Ensures hvac_mode is not off when sending temperature (forces cool if off)
- Groups rapid +/- button presses and arc adjustments into a single command

Benefits:
- Prevents flooding Home Assistant with repeated set_temperature calls
- Improves responsiveness and reduces network overhead

**Section sources**
- [tab5-scripts.yaml:383-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L397)
- [climate_popup.yaml:148-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L148-L184)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)

### Visual Feedback and Color Coding
- Target label color is set centrally based on HVAC mode:
  - Cool: blue
  - Heat: red
  - Off or other modes: white/neutral
- Icon states for presets, fan, swing, and quiet are also updated centrally

Implementation:
- tab5_clim_recolor reads globals and applies styles to target labels and icons
- Called both on optimistic taps and on authoritative state sync from Home Assistant

**Section sources**
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)
- [tab5_custom.h:614-625](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L614-L625)

### Boundary Handling and Step Size
- Minus/Plus buttons adjust by 0.5°C
- Values are clamped to the 16–30°C range
- Arc widget enforces min/max bounds natively

Result:
- Users cannot set temperatures outside the allowed range
- Consistent step size across arc and buttons

**Section sources**
- [climate_popup.yaml:148-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L148-L184)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)

### State Synchronization from Home Assistant
- tab5_maj_clim pushes authoritative values back to the UI
- Updates target labels, arc value, room temperature display, and mode globals
- Then executes centralized recolor to ensure consistent visuals

**Section sources**
- [tab5-api-logic.yaml:171-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L171-L198)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

### Mathematical Notes on Arc Positioning and Touch
- LVGL’s arc widget maps its internal value range to angular positions automatically
- With min_value 16 and max_value 30, each unit corresponds to a fixed angular increment
- Touch angle-to-temperature conversion is handled internally by LVGL; the application receives the resulting value via on_value
- Boundary enforcement is performed both by the widget and by explicit clamping in button handlers

Note:
- No custom angle math is implemented in this codebase; LVGL manages mapping and rendering

[No sources needed since this section explains conceptual mapping handled by LVGL]

## Dependency Analysis
The arc thermostat depends on several coordinated components:

```mermaid
graph LR
UI["climate_popup.yaml<br/>Arc + Buttons"] --> Cpp["tab5_custom.cpp<br/>update_clim_target_ui"]
UI --> Scripts["tab5-scripts.yaml<br/>debounce + recolor"]
Scripts --> HA["Home Assistant<br/>climate.set_temperature"]
HA --> API["tab5-api-logic.yaml<br/>tab5_maj_clim"]
API --> Scripts
Styles["tab5-styles.yaml<br/>colors"] --> Scripts
Tokens["tab5-ui-tokens.yaml<br/>modal geometry"] --> UI
Colors["tab5_custom.h<br/>UIColor constants"] --> Scripts
```

**Diagram sources**
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:171-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L171-L198)
- [tab5-styles.yaml:23-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L62)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5_custom.h:614-625](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L614-L625)

**Section sources**
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [tab5-scripts.yaml:383-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L489)
- [tab5-api-logic.yaml:171-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L171-L198)
- [tab5-styles.yaml:23-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L62)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5_custom.h:614-625](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L614-L625)

## Performance Considerations
- Optimistic updates avoid waiting for network round-trips, improving perceived responsiveness
- Debouncing reduces redundant service calls and minimizes UI flicker caused by frequent updates
- Centralized recolor ensures a single pass to update all relevant elements, reducing redundant style changes
- LVGL handles arc drawing efficiently; keeping updates minimal during interaction helps maintain smooth animations
- Using modal geometry tokens ensures consistent layout without recalculating positions repeatedly

Practical tips:
- Keep debounce delay balanced to group rapid inputs without delaying final confirmation
- Avoid excessive manual redraws; rely on LVGL’s event-driven updates
- Ensure color constants are centralized to prevent inconsistent styling across components

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Target does not change visually:
  - Verify update_clim_target_ui is called with valid label and arc pointers
  - Check that clim_target_temp is being updated before calling the function
- Multiple set_temperature calls sent rapidly:
  - Confirm debounce script is executing and not interrupted
  - Ensure on_value handlers trigger the debounce script consistently
- Incorrect color for target:
  - Validate HVAC mode global is set correctly before recolor
  - Ensure tab5_clim_recolor runs after state sync or user tap
- Arc appears stuck at boundaries:
  - Confirm min/max values are set to 16 and 30
  - Check button handlers clamp values appropriately

**Section sources**
- [tab5_custom.cpp:1627-1629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1627-L1629)
- [tab5-scripts.yaml:383-397](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L397)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)
- [climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)

## Conclusion
The 320px arc thermostat delivers an intuitive, responsive temperature control experience:
- Immediate visual feedback through optimistic updates
- Reliable command delivery via debounced Home Assistant calls
- Clear visual cues using color-coded feedback aligned with HVAC mode
- Robust boundary handling and smooth LVGL-based arc interaction
- Centralized styling and synchronization ensure consistency across UI states

This design balances performance and usability while maintaining a clean separation between UI, logic, and backend synchronization.