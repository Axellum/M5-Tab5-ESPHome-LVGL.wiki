# Brightness Control System

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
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
This document explains the brightness control system centered on a 320px LVGL arc gauge with live percentage display. It covers:
- The LVGL arc implementation and smooth user interactions
- Value range and mapping from 0–255 to percentage
- Real-time feedback during drag operations
- Debounced update mechanism using tab5_debounce_light_brightness to prevent excessive network calls
- Four preset shortcut buttons (10%, 35%, 65%, 100%) with immediate visual feedback and service call optimization
- Arc styling, knob behavior, and performance considerations for embedded hardware

## Project Structure
The brightness control is implemented as part of the light popup UI and coordinated by scripts and C++ helpers:
- UI definition and LVGL widgets are declared in light_popup.yaml
- Debounce logic and Home Assistant service calls are defined in tab5-scripts.yaml
- Synchronization between HA state and LVGL widgets is handled in tab5_custom.cpp
- Visual styles and color tokens are centralized in tab5-styles.yaml

```mermaid
graph TB
A["User Interaction<br/>Arc + Preset Buttons"] --> B["LVGL Arc Widget<br/>(light_popup.yaml)"]
B --> C["on_value Handler<br/>Update % Label + Execute Debounce Script"]
C --> D["Debounce Script<br/>(tab5-scripts.yaml)"]
D --> E["Home Assistant Service<br/>light.turn_on(entity_id, brightness)"]
F["HA State Updates<br/>(brightness sensor)"] --> G["C++ Sync Helper<br/>(tab5_custom.cpp)"]
G --> B
```

**Diagram sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

**Section sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

## Core Components
- 320px LVGL arc gauge with adjustable knob and live percentage label
- Debounced script that coalesces rapid value changes into a single Home Assistant call
- Preset shortcut buttons for quick brightness levels with immediate UI updates
- C++ synchronization helper that keeps the arc and label in sync with HA state without interfering with user interaction

Key responsibilities:
- UI: Define arc, label, and preset buttons; handle on_value events
- Scripts: Debounce and issue light.turn_on with current brightness
- C++: Update LVGL elements from HA state while avoiding conflicts during drag

**Section sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

## Architecture Overview
The brightness control follows a clear separation of concerns:
- LVGL handles input and rendering
- ESPHome scripts manage timing and network calls
- C++ ensures consistent UI state with backend data

```mermaid
sequenceDiagram
participant U as "User"
participant L as "LVGL Arc<br/>(light_popup.yaml)"
participant S as "Debounce Script<br/>(tab5-scripts.yaml)"
participant H as "Home Assistant"
participant C as "Sync Helper<br/>(tab5_custom.cpp)"
U->>L : Drag knob / Tap preset
L->>L : Update % label immediately
L->>S : Execute debounce script
Note over L,S : Each tick restarts delay
S-->>H : After idle, call light.turn_on(brightness)
H-->>C : Push brightness state change
C->>L : Update arc + label if not dragging
```

**Diagram sources**
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

## Detailed Component Analysis

### LVGL Arc Gauge and Live Percentage
- Arc dimensions: 320x320 pixels
- Value range: 0–255 (mapped to percentage for display)
- Live percentage label updates instantly on every value change
- The arc is adjustable and styled with a track color and indicator color
- Knob is fully opaque with padding for comfortable touch interaction

Behavior highlights:
- on_value handler formats and sets the percentage text
- Triggers debounced script to avoid flooding Home Assistant during drag

**Section sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)

### Debounced Update Mechanism (tab5_debounce_light_brightness)
Purpose:
- Prevent excessive network calls during continuous dragging
- Ensure only one light.turn_on is sent after the user stops interacting

Mechanism:
- Each value change restarts a 200ms delay
- When the delay completes (user is idle), the script reads the current arc value and calls light.turn_on with the entity and brightness
- Uses dynamic entity resolution via current_light_entity

```mermaid
flowchart TD
Start(["Value Change"]) --> Restart["Restart 200ms Delay"]
Restart --> Idle{"Idle for 200ms?"}
Idle --> |No| Restart
Idle --> |Yes| CallHA["Call light.turn_on<br/>with current brightness"]
CallHA --> End(["Done"])
```

**Diagram sources**
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)

**Section sources**
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)

### Preset Shortcut Buttons (10%, 35%, 65%, 100%)
Functionality:
- Immediate visual feedback by updating the arc value and percentage label
- Optimized service call using brightness_pct to set exact percentages
- Each button targets the currently selected light entity

Interaction flow:
- User taps a preset
- UI updates instantly (arc + label)
- Home Assistant service is called with the corresponding brightness percentage

**Section sources**
- [light_popup.yaml:192-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L192-L271)

### C++ Synchronization Helper
Role:
- Keeps the LVGL arc and percentage label synchronized with Home Assistant brightness state
- Avoids overriding user interaction during drag to prevent knob jumping

Key behaviors:
- Guards against updating when popup is hidden or arc is being pressed
- Converts brightness values to arc values and percentage strings
- Ensures safe updates even with NaN or out-of-range values

**Section sources**
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

### Arc Styling and Knob Behavior
Styling details:
- Track color uses a dedicated token for consistency across controls
- Indicator color provides visual feedback for current brightness level
- Knob is fully opaque with padding for better touch target size
- Arc width is set to provide clear visual indication of progress

Visual design principles:
- Consistent use of theme tokens for colors
- Clear contrast between track and indicator
- Touch-friendly knob sizing and spacing

**Section sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-styles.yaml:79-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L79-L81)

## Dependency Analysis
The brightness control system has clear dependencies between components:

```mermaid
graph LR
A["light_popup.yaml<br/>UI Definition"] --> B["tab5-scripts.yaml<br/>Debounce Logic"]
A --> C["tab5_custom.cpp<br/>State Sync"]
B --> D["Home Assistant<br/>light.turn_on"]
C --> A
D --> C
```

Key relationships:
- UI triggers scripts and receives state updates
- Scripts coordinate with Home Assistant services
- C++ ensures UI consistency with backend state

**Diagram sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

**Section sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

## Performance Considerations
Optimizations for smooth operation on embedded hardware:

- **Debouncing**: Prevents network flooding during drag operations by coalescing multiple value changes into a single service call
- **Immediate UI Feedback**: Percentage label updates instantly without waiting for network responses
- **Conditional Updates**: C++ sync helper avoids unnecessary updates during user interaction
- **Efficient Rendering**: LVGL arc widget is optimized for smooth dragging with minimal layout recalculations
- **Memory Management**: Uses stack-based buffers and efficient string formatting to minimize memory pressure

Best practices observed:
- Separate concerns between UI updates and network calls
- Use debouncing for expensive operations
- Provide immediate visual feedback for better user experience
- Guard against race conditions between user interaction and state synchronization

## Troubleshooting Guide
Common issues and solutions:

**Arc not responding to drag:**
- Check if the arc widget is properly configured as adjustable
- Verify that the popup is visible and not hidden
- Ensure LVGL initialization completed successfully

**Excessive network calls:**
- Confirm debounce script is executing correctly
- Verify that the 200ms delay is working as expected
- Check for any code paths that might bypass the debounce mechanism

**UI state desynchronization:**
- Review C++ sync helper logic for proper guards during drag operations
- Ensure Home Assistant state updates are reaching the device
- Check for any null pointer issues in the sync functions

**Preset buttons not updating correctly:**
- Verify that the correct entity ID is being used
- Check that both UI updates and service calls are executing
- Ensure brightness percentage values are within valid ranges

**Section sources**
- [light_popup.yaml:154-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L189)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

## Conclusion
The brightness control system provides a responsive and efficient interface for controlling light brightness through an intuitive arc gauge. Key strengths include:

- **Smooth User Experience**: Immediate visual feedback with debounced network calls
- **Robust Implementation**: Proper handling of edge cases and user interaction states
- **Performance Optimization**: Efficient resource usage suitable for embedded hardware
- **Maintainable Architecture**: Clear separation between UI, logic, and state management

The system successfully balances real-time responsiveness with network efficiency, providing users with a natural and predictable brightness control experience while minimizing the impact on system resources and network traffic.