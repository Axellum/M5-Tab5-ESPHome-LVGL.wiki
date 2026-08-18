# Climate Control Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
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
This document explains the climate control service tab5_maj_clim and how it keeps the Tab5 UI consistent with Home Assistant HVAC entities. It covers:
- How target temperature, current temperature, HVAC mode, presets, fan settings, and swing configurations are parsed and applied to the UI
- The optimistic UI update pattern used by user interactions (buttons and sliders)
- The centralized recoloring script that drives icon colors based on the current climate state
- How the system maintains consistency between Home Assistant entity states and device display through authoritative push updates

## Project Structure
The climate control feature spans UI components, global state, scripts, and an API service handler:
- UI components define the compact card and full-screen popup for climate controls
- Global variables store the current climate state shared across UI and logic
- Scripts implement debounce and centralized recoloring
- The API service handler processes incoming state from Home Assistant and updates the UI

```mermaid
graph TB
subgraph "UI"
CC["climate_card.yaml"]
CP["climate_popup.yaml"]
HVB["climate_hvac_mode_btn.yaml"]
PTB["climate_preset_toggle_btn.yaml"]
end
subgraph "State"
G["tab5-globals.yaml"]
end
subgraph "Logic"
S["tab5-scripts.yaml"]
A["tab5-api-logic.yaml"]
end
CC --> |updates clim_target_temp| G
CP --> |updates clim_target_temp| G
HVB --> |sets clim_hvac_mode| G
PTB --> |sets clim_preset_mode| G
CP --> |calls set_fan_mode/set_swing_mode| S
S --> |debounce temp| A
A --> |pushes state| CC
A --> |pushes state| CP
A --> |executes recolor| S
```

**Diagram sources**
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Core Components
- Service handler tab5_maj_clim: Receives target temperature, current temperature, HVAC mode, preset, fan, and swing as strings; parses floats; updates globals; refreshes labels and arc; then delegates color updates to a centralized script.
- Centralized recolor script tab5_clim_recolor: Reads the four climate globals and applies active/inactive colors to all relevant icons and target text.
- Debounce script tab5_debounce_clim_temp: Groups rapid ± taps into a single set_temperature call to avoid spamming Home Assistant.
- UI components: Compact card and popup provide interactive controls and display areas bound to the same globals.

Key responsibilities:
- Parsing and applying state: Converts string payloads to numeric values and sets LVGL widgets accordingly.
- Optimistic UI: Updates globals and UI immediately on user actions before waiting for HA confirmation.
- Authoritative sync: When HA pushes updated state via tab5_maj_clim, the UI is refreshed and re-colored consistently.

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)

## Architecture Overview
The climate control flow combines optimistic user interactions with authoritative state synchronization:

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Climate UI"
participant Script as "Debounce/Recolor Scripts"
participant HA as "Home Assistant"
participant API as "tab5_maj_clim"
User->>UI : Tap +/- or adjust arc
UI->>Script : Update clim_target_temp + execute debounce
Script->>HA : climate.set_temperature (after delay)
Note over UI,HA : UI shows optimistic value immediately
HA-->>API : Push state (target, current, mode, preset, fan, swing)
API->>UI : Update labels, arc, and globals
API->>Script : Execute centralized recolor
Script->>UI : Apply active/inactive colors to icons and target
```

**Diagram sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_card.yaml:92-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L126)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

## Detailed Component Analysis

### Service Handler: tab5_maj_clim
Responsibilities:
- Parse incoming string parameters for target and current temperatures into floats
- Update the global clim_target_temp and write formatted strings to UI labels
- Set the arc indicator value to the target temperature
- Update the current room temperature label
- Write HVAC mode, preset, fan, and swing modes into globals
- Trigger centralized recoloring to reflect the new state visually

Temperature parsing and formatting:
- Target and current are converted from strings to floats
- Target is written to both compact card and popup target labels and the arc
- Current is formatted with degree symbol and unit for display

Mode propagation:
- Mode, preset, fan, and swing are stored in globals and later consumed by the recolor script to determine which icons should be highlighted

Centralized recoloring:
- After updating globals, the handler executes the recolor script so all visual indicators are synchronized to the authoritative state

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### Centralized Recoloring: tab5_clim_recolor
Purpose:
- Single source of truth for coloring climate icons and target text based on the current globals
- Ensures consistent appearance across all climate UI elements

Behavior:
- Reads clim_hvac_mode, clim_preset_mode, clim_fan_mode, and clim_swing_mode
- Applies active colors to the currently selected mode, preset, fan quiet, swing, and windnice options
- Applies inactive colors to other options
- Colors the target text based on mode (cool = blue, heat = red, otherwise default)
- Guards against missing UI objects to prevent errors during transitions

Integration points:
- Called by tab5_maj_clim after authoritative state updates
- Called optimistically by UI buttons before HA round-trip to provide immediate feedback

**Section sources**
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

### Temperature Debounce: tab5_debounce_clim_temp
Purpose:
- Group rapid ± taps or arc adjustments into a single climate.set_temperature call
- Prevents excessive requests to Home Assistant while maintaining responsive UI

Behavior:
- Waits briefly after each change
- Sends climate.set_temperature once with the latest clim_target_temp
- Ensures hvac_mode is not off when sending temperature (defaults to cool if off)

Optimistic UI:
- UI updates immediately via update functions and globals, so users see changes without waiting for HA response

**Section sources**
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### UI Components: Compact Card and Popup
Compact card:
- Displays current room temperatures and a central target temperature area
- Provides ± buttons that update clim_target_temp optimistically and trigger debounce
- Opens the climate popup when tapping the target

Popup:
- Full-screen interface with three sections: Mode, Temperature, Options
- Mode section uses templated buttons for HVAC modes; Off button calls turn_off
- Temperature section includes an adjustable arc and ± buttons; displays current room temperature
- Options section includes preset toggles, quiet fan toggle, and swing/windnice toggles
- All interactions update globals and call the recolor script before invoking Home Assistant services

Consistency mechanisms:
- Each interaction sets the appropriate global first, then calls the recolor script, ensuring UI reflects intent immediately
- Authoritative updates from tab5_maj_clim correct any discrepancies after HA round-trip

**Section sources**
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### Data Flow and State Synchronization
```mermaid
flowchart TD
Start(["User Interaction"]) --> OptUpdate["Update clim_* globals<br/>and UI immediately"]
OptUpdate --> Debounce{"Temperature change?"}
Debounce --> |Yes| DebounceTemp["Execute tab5_debounce_clim_temp"]
Debounce --> |No| CallService["Call Home Assistant service"]
DebounceTemp --> CallService
CallService --> WaitHA["Wait for HA response"]
WaitHA --> PushState["Home Assistant pushes state via tab5_maj_clim"]
PushState --> ApplyState["Parse and apply target/current/mode/preset/fan/swing"]
ApplyState --> Recolor["Execute tab5_clim_recolor"]
Recolor --> End(["UI Consistent"])
```

**Diagram sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_card.yaml:92-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L92-L126)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

## Dependency Analysis
- UI components depend on globals for state and on scripts for behavior
- Scripts depend on LVGL widget IDs and Home Assistant services
- The API service handler depends on globals and scripts to update UI and colors
- Centralized recoloring depends on all four climate globals to compute active/inactive states

```mermaid
graph LR
UI["UI Components"] --> G["Globals"]
UI --> S["Scripts"]
S --> HA["Home Assistant Services"]
API["tab5_maj_clim"] --> G
API --> S
S --> UI
```

**Diagram sources**
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Performance Considerations
- Debouncing temperature changes reduces network traffic and prevents HA overload during rapid interactions
- Centralized recoloring avoids duplicated logic and ensures consistent performance across all climate UI elements
- Optimistic UI updates improve perceived responsiveness by avoiding delays caused by HA round-trips
- Guard checks in recoloring prevent unnecessary operations when UI objects are not yet initialized

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Icons not reflecting state: Ensure tab5_clim_recolor is executed after updating globals; verify that UI object IDs exist before recoloring
- Temperature not updating: Check that debounced set_temperature is called and that tab5_maj_clim receives the authoritative state
- Inconsistent UI after HA push: Confirm that tab5_maj_clim updates globals and triggers recoloring; verify that labels and arc are set correctly
- Popup not opening: Verify that the target click handler invokes the popup open function and moves it to foreground

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)
- [climate_popup.yaml:73-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L73-L83)

## Conclusion
The climate control service tab5_maj_clim provides robust synchronization between Home Assistant HVAC entities and the Tab5 UI. Through optimistic updates and authoritative pushes, it ensures immediate feedback and long-term consistency. The centralized recoloring script guarantees uniform visual state across all climate controls, while debouncing optimizes performance and reduces unnecessary network calls. Together, these components deliver a responsive and reliable climate control experience.

[No sources needed since this section summarizes without analyzing specific files]