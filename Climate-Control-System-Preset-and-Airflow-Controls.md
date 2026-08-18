# Preset and Airflow Controls

<cite>
**Referenced Files in This Document**
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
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
This document explains the preset and airflow control system for HVAC devices, focusing on:
- Toggle-based presets (eco/boost) that return to none when re-tapped
- Fan mode toggling between quiet and auto states
- Airflow controls for swing stop/oscillation and Daikin windnice integration
- Optimistic UI updates that reflect state changes immediately
- Centralized recoloring to keep all controls visually consistent
- Device-specific adaptations (e.g., Daikin Onecta mapping)
- Service call patterns, error handling considerations, and fallback mechanisms
- Configuration examples and troubleshooting guidance for manufacturer-specific quirks

## Project Structure
The climate UI is composed of a popup with three cards: Mode, Temperature, and Options. The Options card hosts presets, ventilation, and airflow controls. State is managed via globals and updated optimistically before sending Home Assistant service calls. A centralized script handles icon recoloring based on current state.

```mermaid
graph TB
UI["Climate Popup UI<br/>climate_popup.yaml"]
PresetBtn["Preset Toggle Button<br/>climate_preset_toggle_btn.yaml"]
HVACBtn["HVAC Mode Button<br/>climate_hvac_mode_btn.yaml"]
TempCard["Temperature Card<br/>climate_card.yaml"]
Scripts["Central Recolor Script<br/>tab5-scripts.yaml"]
API["Clim State Update API<br/>tab5-api-logic.yaml"]
HA["Home Assistant Climate Entity"]
UI --> PresetBtn
UI --> HVACBtn
UI --> TempCard
PresetBtn --> Scripts
HVACBtn --> Scripts
TempCard --> Scripts
UI --> HA
HA --> API
API --> Scripts
```

**Diagram sources**
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)

## Core Components
- Preset toggle button: Implements a toggle that sets the preset to a named value or resets to "none" when tapped again. It updates a global, triggers centralized recoloring, then calls the Home Assistant preset service.
- HVAC mode button: Sets the HVAC mode optimistically, recolors icons immediately, then calls the set_hvac_mode service.
- Temperature card: Provides +/- buttons and an arc to adjust target temperature with optimistic UI updates and debounced service calls.
- Centralized recoloring script: Reads globals for mode, preset, fan, and swing; applies active/inactive colors to all relevant icons consistently.
- Climate state update API: Receives authoritative state from Home Assistant, updates globals, and delegates to the recolor script.

**Section sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Architecture Overview
The control flow combines optimistic UI updates with authoritative state reconciliation:

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Climate Popup UI"
participant Script as "Recolor Script"
participant HA as "Home Assistant Climate"
participant API as "tab5_maj_clim"
User->>UI : Tap Preset / Fan / Swing / Windnice
UI->>UI : Update global clim_* optimistically
UI->>Script : Execute tab5_clim_recolor
UI->>HA : Call climate.set_* service
HA-->>API : Push new state (target/current/mode/preset/fan/swing)
API->>UI : Update globals and labels
API->>Script : Execute tab5_clim_recolor
Script-->>UI : Apply consistent active/inactive colors
```

**Diagram sources**
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Detailed Component Analysis

### Preset System (Eco/Boost)
- Behavior: Tapping a preset toggles it on; tapping again returns to "none". For Daikin, "eco" maps to "away".
- Implementation: Each preset button updates a global, executes the centralized recolor script, then calls climate.set_preset_mode.
- Visual feedback: Icons are colored immediately; authoritative state later reconciles any discrepancies.

```mermaid
flowchart TD
Start(["Preset Button Pressed"]) --> CheckCurrent["Read current preset global"]
CheckCurrent --> IsSame{"Is current == preset?"}
IsSame -- Yes --> SetNone["Set preset to 'none'"]
IsSame -- No --> SetPreset["Set preset to selected value"]
SetNone --> Recolor["Execute tab5_clim_recolor"]
SetPreset --> Recolor
Recolor --> CallService["Call climate.set_preset_mode"]
CallService --> End(["Done"])
```

**Diagram sources**
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_popup.yaml:229-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L229-L231)
- [tab5-scripts.yaml:456-468](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L456-L468)

**Section sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [climate_popup.yaml:212-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L231)
- [tab5-scripts.yaml:456-468](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L456-L468)

### Fan Mode (Quiet/Auto)
- Behavior: Toggling the fan mode switches between quiet and auto.
- Implementation: Updates the fan global, triggers recoloring, then calls climate.set_fan_mode.
- Visual feedback: Icon highlights when quiet; otherwise inactive.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Fan Button"
participant Script as "Recolor Script"
participant HA as "Home Assistant"
User->>UI : Tap Quiet/Auto
UI->>UI : Toggle clim_fan_mode between "quiet" and "auto"
UI->>Script : Execute tab5_clim_recolor
UI->>HA : Call climate.set_fan_mode
HA-->>UI : Future state push via tab5_maj_clim
```

**Diagram sources**
- [climate_popup.yaml:233-258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L258)
- [tab5-scripts.yaml:470-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L470-L475)

**Section sources**
- [climate_popup.yaml:233-258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L233-L258)
- [tab5-scripts.yaml:470-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L470-L475)

### Airflow Controls (Swing Stop/Oscillation/Windnice)
- Behavior: Two separate controls:
  - Oscillation toggles between swing and stop.
  - Windnice toggles between windnice and stop.
- Implementation: Each control updates the swing global accordingly, triggers recoloring, and calls climate.set_swing_mode.
- Manufacturer adaptation: Windnice is specific to Daikin Onecta; other manufacturers may not support it.

```mermaid
flowchart TD
Start(["Airflow Button Pressed"]) --> Type{"Control Type"}
Type -- Oscillation --> ToggleSwing["Toggle swing <-> stop"]
Type -- Windnice --> ToggleWindnice["Toggle windnice <-> stop"]
ToggleSwing --> Recolor["Execute tab5_clim_recolor"]
ToggleWindnice --> Recolor
Recolor --> CallService["Call climate.set_swing_mode"]
CallService --> End(["Done"])
```

**Diagram sources**
- [climate_popup.yaml:260-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L260-L309)
- [tab5-scripts.yaml:477-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L477-L489)

**Section sources**
- [climate_popup.yaml:260-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L260-L309)
- [tab5-scripts.yaml:477-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L477-L489)

### Optimistic UI Updates
- Pattern: On every user action, the UI first updates the relevant global (clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode), then executes the centralized recolor script to highlight the active control immediately. Only after that does it send the Home Assistant service call.
- Benefit: Immediate visual feedback even if the cloud/device response is delayed.

```mermaid
sequenceDiagram
participant UI as "UI Control"
participant Global as "Global clim_*"
participant Script as "Recolor Script"
participant HA as "Home Assistant"
UI->>Global : Update optimistic state
UI->>Script : Recolor icons now
UI->>HA : Send service call
Note over UI,HA : UI reflects intent instantly; authoritative state arrives later
```

**Diagram sources**
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

**Section sources**
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)

### Centralized Recoloring Mechanism
- Purpose: Single source of truth for icon colors across all climate controls.
- Inputs: Current values of clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode.
- Outputs: Active/inactive colors applied to each control’s icon; target temperature color adapts to mode (cool/heat/off).

```mermaid
classDiagram
class RecolorScript {
+mode string
+preset string
+fan string
+swing string
+applyColors() void
}
class UIControls {
+ModeIcons
+PresetIcons
+FanIcon
+SwingIcon
+WindniceIcon
}
RecolorScript --> UIControls : "sets active/inactive colors"
```

**Diagram sources**
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

**Section sources**
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

### Authoritative State Reconciliation
- Source: Home Assistant pushes climate state via tab5_maj_clim.
- Action: Updates globals (target, current, mode, preset, fan, swing), refreshes labels, and triggers the centralized recolor script to ensure UI matches device reality.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "tab5_maj_clim"
participant UI as "Climate UI"
participant Script as "Recolor Script"
HA->>API : Push {target, current, mode, preset, fan, swing}
API->>UI : Update globals and labels
API->>Script : Execute tab5_clim_recolor
Script-->>UI : Apply consistent colors
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### Device-Specific Adaptations
- Daikin Onecta:
  - Eco preset mapped to "away".
  - Windnice supported as a swing mode; separate control from general oscillation.
- Other manufacturers:
  - May not support windnice; the UI still works by toggling swing modes like "swing"/"stop".
  - Fan mode names may vary; recolor logic accounts for multiple variants (e.g., "low", "quiet", "Silence").

**Section sources**
- [climate_popup.yaml:229-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L229-L231)
- [climate_popup.yaml:260-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L260-L309)
- [tab5-scripts.yaml:470-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L470-L489)

## Dependency Analysis
- UI components depend on:
  - Globals for optimistic state (clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode)
  - Centralized recolor script for consistent visuals
  - Home Assistant services for actual device control
- Back-end depends on:
  - tab5_maj_clim to reconcile authoritative state
  - Climate entity capabilities (may vary by manufacturer)

```mermaid
graph LR
UI["UI Controls"] --> G["Globals clim_*"]
UI --> S["tab5_clim_recolor"]
UI --> HA["Home Assistant Services"]
HA --> API["tab5_maj_clim"]
API --> G
API --> S
```

**Diagram sources**
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Performance Considerations
- Optimistic updates reduce perceived latency by updating UI immediately.
- Debounced temperature adjustments group rapid taps into a single service call to avoid flooding the backend.
- Centralized recoloring minimizes redundant UI updates by applying colors in one pass.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If a control appears unresponsive:
  - Verify the Home Assistant climate entity supports the requested mode/preset/fan/swing.
  - Check that tab5_maj_clim is receiving and pushing state back to the device.
- Manufacturer-specific issues:
  - Windnice may not be available on non-Daikikin devices; use generic swing modes instead.
  - Fan mode names can differ; ensure your device exposes values recognized by the recolor logic (e.g., "low", "quiet", "Silence").
- Fallback behavior:
  - If a service call fails or is unsupported, the UI will still show the optimistic change until the authoritative state reconciles. If the device rejects the command, the next state push will revert the UI to the real state.

**Section sources**
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [tab5-scripts.yaml:470-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L470-L489)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Conclusion
The climate control system uses a robust pattern of optimistic UI updates combined with centralized recoloring and authoritative state reconciliation. This ensures immediate responsiveness while maintaining consistency with the actual device state. Manufacturer-specific adaptations (like Daikin’s windnice and eco mapping) are handled gracefully, and the design allows easy extension for additional controls or device types.

[No sources needed since this section summarizes without analyzing specific files]