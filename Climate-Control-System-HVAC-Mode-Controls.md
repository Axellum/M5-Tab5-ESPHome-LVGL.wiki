# HVAC Mode Controls

<cite>
**Referenced Files in This Document**
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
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
This document explains the HVAC mode control system for the Tab5 interface, covering cool, heat, dry, fan_only, and off modes. It details:
- The template-based button system that generates consistent UI elements for each mode with icons, labels, and colors
- The optimistic update pattern where mode changes are immediately reflected before Home Assistant confirmation
- The centralized recoloring script that updates all mode buttons simultaneously
- Error handling considerations for failed service calls
- Entity mapping configuration for climate devices
- Service call patterns for each mode
- State synchronization mechanisms between UI and Home Assistant

## Project Structure
The HVAC controls are implemented as a modal popup with three cards: MODE (left), TEMPERATURE (center), and OPTIONS (right). The MODE card uses a reusable template to generate buttons for each HVAC mode. Temperature adjustments use debounced updates to avoid flooding Home Assistant with rapid requests. A centralized recoloring script ensures consistent visual feedback across all climate-related UI elements.

```mermaid
graph TB
subgraph "UI Components"
A[climate_popup.yaml]
B[climate_hvac_mode_btn.yaml]
C[climate_card.yaml]
end
subgraph "Logic & Scripts"
D[tab5-scripts.yaml]
E[tab5-globals.yaml]
F[tab5-api-logic.yaml]
end
subgraph "Home Assistant"
G[Climate Entities]
H[Services API]
end
A --> B
A --> D
C --> D
D --> E
D --> F
B --> G
D --> H
F --> A
```

**Diagram sources**
- [climate_popup.yaml:48-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L99)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [tab5-scripts.yaml:383-499](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L499)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-api-logic.yaml:135-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L135-L199)

**Section sources**
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)

## Core Components

### Template-Based Button System
The HVAC mode buttons use a single template file that generates four identical button layouts for cool, heat, dry, and fan_only modes. Each button includes:
- Consistent styling with rounded corners and hover effects
- Dynamic icon display based on the mode
- Optimistic UI updates before Home Assistant confirmation
- Centralized recoloring through the tab5_clim_recolor script

### Optimistic Update Pattern
When a user taps an HVAC mode button, the system immediately:
1. Updates the global clim_hvac_mode variable
2. Executes the recoloring script to highlight the active mode
3. Calls the appropriate Home Assistant service
4. Waits for Home Assistant confirmation to correct any discrepancies

### Centralized Recoloring Script
The tab5_clim_recolor script manages all visual state for climate controls:
- Sets active/inactive colors for each mode button
- Updates target temperature display colors (blue for cool, red for heat, white for others)
- Manages preset mode indicators (eco/boost)
- Controls fan mode and swing mode visual states

**Section sources**
- [climate_hvac_mode_btn.yaml:13-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L25)
- [tab5-scripts.yaml:399-499](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L499)
- [tab5-globals.yaml:31-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L31-L42)

## Architecture Overview

The HVAC control system follows a client-server architecture where the Tab5 device acts as a sophisticated remote control for Home Assistant climate entities. The system maintains local state for immediate responsiveness while synchronizing with the authoritative Home Assistant state.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "HVAC Button"
participant Local as "Local State"
participant HA as "Home Assistant"
participant Climate as "Climate Entity"
User->>UI : Tap Cool Mode
UI->>Local : Set clim_hvac_mode = "cool"
UI->>UI : Execute tab5_clim_recolor
UI->>HA : Call climate.set_hvac_mode
HA->>Climate : Apply mode change
Climate-->>HA : Confirm state
HA-->>UI : State update via tab5_maj_clim
UI->>UI : Reapply colors from authoritative state
Note over UI,HA : Optimistic update provides immediate feedback<br/>while ensuring eventual consistency
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [tab5-scripts.yaml:399-499](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L499)
- [tab5-api-logic.yaml:135-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L135-L199)

## Detailed Component Analysis

### HVAC Mode Button Template
The climate_hvac_mode_btn.yaml template creates reusable buttons for each HVAC mode with consistent behavior:

```mermaid
classDiagram
class HVACModeButton {
+string suffix
+string hvac_mode
+string icon
+string label_text
+on_short_click()
-updateOptimisticState()
-executeRecolorScript()
-callHomeAssistantService()
}
class ModeButtons {
+CoolButton
+HeatButton
+DryButton
+FanOnlyButton
+OffButton
}
HVACModeButton <|-- ModeButtons
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:5-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L5-L25)
- [climate_popup.yaml:76-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L76-L99)

### Temperature Control System
Temperature adjustments use a debounced approach to prevent excessive Home Assistant calls during rapid interactions:

```mermaid
flowchart TD
Start([Temperature Change]) --> UpdateLocal["Update clim_target_temp"]
UpdateLocal --> UpdateUI["Update UI displays"]
UpdateUI --> Debounce["Start 250ms debounce timer"]
Debounce --> Timer{"Timer Complete?"}
Timer --> |No| Wait["Wait for more input"]
Wait --> Debounce
Timer --> |Yes| CallHA["Call climate.set_temperature"]
CallHA --> Complete([Complete])
```

**Diagram sources**
- [climate_card.yaml:94-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L128)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### State Synchronization Mechanism
The system maintains two layers of state:
1. **Optimistic Local State**: Immediately updated when user interacts
2. **Authoritative Remote State**: Received from Home Assistant via tab5_maj_clim service

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Optimistic : "User taps mode"
Optimistic --> Waiting : "Call HA service"
Waiting --> Confirmed : "HA confirms"
Waiting --> Optimistic : "HA rejects"
Confirmed --> Idle : "Sync complete"
Confirmed --> Optimistic : "Sync needed"
```

**Diagram sources**
- [tab5-api-logic.yaml:135-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L135-L199)
- [tab5-scripts.yaml:399-499](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L499)

**Section sources**
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_popup.yaml:76-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L76-L99)
- [climate_card.yaml:94-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L128)
- [tab5-scripts.yaml:383-499](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L499)
- [tab5-api-logic.yaml:135-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L135-L199)

## Dependency Analysis

The HVAC control system has clear dependency relationships:

```mermaid
graph LR
subgraph "UI Layer"
A[climate_popup.yaml]
B[climate_hvac_mode_btn.yaml]
C[climate_card.yaml]
end
subgraph "Logic Layer"
D[tab5-scripts.yaml]
E[tab5-globals.yaml]
end
subgraph "Integration Layer"
F[tab5-api-logic.yaml]
G[tab5-ha-controls.yaml]
end
subgraph "External Systems"
H[Home Assistant]
I[Climate Devices]
end
A --> B
A --> C
A --> D
B --> D
C --> D
D --> E
D --> F
F --> G
G --> H
H --> I
```

**Diagram sources**
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [tab5-scripts.yaml:1-1100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L1100)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-api-logic.yaml:1-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L203)
- [tab5-ha-controls.yaml:1-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L1-L266)

**Section sources**
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-api-logic.yaml:135-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L135-L199)

## Performance Considerations

The HVAC control system is designed for optimal performance:

- **Debouncing**: Temperature changes are debounced to prevent excessive Home Assistant calls during rapid interactions
- **Optimistic Updates**: UI responds immediately without waiting for network round-trips
- **Centralized Recoloring**: Single script handles all visual updates efficiently
- **Efficient State Management**: Global variables minimize memory usage and improve access speed
- **Batched Updates**: Multiple state changes are coordinated to reduce UI refresh overhead

## Troubleshooting Guide

### Common Issues and Solutions

#### Disconnected Devices
**Symptoms**: Mode changes don't take effect, UI shows incorrect state
**Solutions**:
- Check Home Assistant connectivity status
- Verify climate entity is available in Home Assistant
- Restart the climate integration if needed

#### Unsupported Modes
**Symptoms**: Mode button doesn't respond or reverts immediately
**Solutions**:
- Check climate device capabilities in Home Assistant
- Verify supported modes match expected values (cool, heat, dry, fan_only, off)
- Some devices may not support all modes

#### Network Connectivity Problems
**Symptoms**: Delayed response, intermittent failures
**Solutions**:
- Check network connection stability
- Increase timeout settings if possible
- Implement retry logic for critical operations

#### State Synchronization Issues
**Symptoms**: UI shows different state than actual device
**Solutions**:
- Force refresh by closing and reopening the climate popup
- Check tab5_maj_clim service is receiving updates
- Verify global variables are properly synchronized

#### Service Call Failures
**Symptoms**: Buttons appear to work but no actual change occurs
**Solutions**:
- Check Home Assistant logs for service call errors
- Verify entity_id configuration is correct
- Test climate services directly in Home Assistant developer tools

**Section sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:135-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L135-L199)

## Conclusion

The HVAC mode control system provides a robust, responsive interface for managing climate devices through Home Assistant. The combination of template-based UI components, optimistic updates, and centralized state management ensures both immediate user feedback and reliable device control. The system's modular design makes it easy to extend with additional modes or features while maintaining consistent behavior across all climate controls.

Key strengths include:
- **Consistent User Experience**: Template-based buttons provide uniform interaction patterns
- **Responsive Interface**: Optimistic updates eliminate perceived latency
- **Reliable State Management**: Centralized recoloring ensures visual consistency
- **Scalable Architecture**: Easy to add new modes or modify existing behavior
- **Robust Error Handling**: Graceful degradation when external dependencies fail