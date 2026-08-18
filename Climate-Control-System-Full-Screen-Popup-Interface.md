# Full-Screen Popup Interface

<cite>
**Referenced Files in This Document**
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [0007-climate-popup-not-factorized.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
This document explains the near-fullscreen climate control popup interface on the Tab5 (1280×720). It covers the three-panel glass card layout:
- Mode panel (left): stacked HVAC mode buttons and an Off button
- Temperature panel (center): arc thermostat with target display, ± controls, and room temperature readout
- Options panel (right): presets (Eco/Away, Boost), quiet fan mode, and airflow controls (Oscillation, WindNice/Breeze)

It also documents the modal shell (scrim overlay, header with close button), smooth animation transitions, responsive design for the Tab5 display, touch interaction patterns, keyboard accessibility considerations, popup lifecycle management, state persistence across sessions, integration with the modal shell system, and performance optimizations for smooth scrolling and efficient rendering.

## Project Structure
The popup is composed from reusable UI components and shared tokens:
- The popup container composes a scrim, a modal header, and three glass cards
- Shared geometry tokens define the 1250×690 modal card size and body offsets for the 1280×720 screen
- Reusable templates parameterize repeated buttons (HVAC modes, presets)
- Scripts provide debounced actions and centralized recoloring logic

```mermaid
graph TB
A["climate_popup.yaml"] --> B["modal_scrim.yaml"]
A --> C["modal_header.yaml"]
A --> D["Mode Panel<br/>HVAC buttons + Off"]
A --> E["Temperature Panel<br/>Arc + targets + ±"]
A --> F["Options Panel<br/>Presets + Fan + Airflow"]
D --> G["climate_hvac_mode_btn.yaml"]
F --> H["climate_preset_toggle_btn.yaml"]
A --> I["tab5-ui-tokens.yaml"]
A --> J["tab5-scripts.yaml"]
```

**Diagram sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)

**Section sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)

## Core Components
- Scrim overlay: full-screen clickable backdrop that closes the popup when tapped; supports different opacities via a variable
- Modal header: compact title bar with icon, title label, and close button; standardized across all popups
- Three glass cards:
  - Mode panel: four HVAC modes via a template plus an Off button with a distinct service call
  - Temperature panel: adjustable arc (16–30 °C), optimistic target updates, ± buttons with debounced set_temperature calls, and room temperature readout
  - Options panel: preset toggles (Eco/Away, Boost), quiet fan toggle, and airflow toggles (Oscillation, WindNice)
- Shared geometry tokens: modal card width/height and body y-offset tuned for 1280×720
- Scripts: debounce for temperature changes and centralized recoloring of icons based on current state

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_popup.yaml:48-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L309)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)

## Architecture Overview
The popup integrates tightly with the modal shell system and the push-only data flow used by the device:
- Opening: tapping the climate card target triggers an animated open and brings the popup to the foreground
- Display: the popup uses a scrim, a shared header, and three glass cards laid out at fixed positions relative to the modal body
- State synchronization: user interactions update local globals immediately (optimistic UI), then call Home Assistant services; incoming HA pushes re-color and refresh UI via centralized scripts
- Closing: tap the scrim or header close button to animate the popup closed

```mermaid
sequenceDiagram
participant User as "User"
participant Card as "Climate Card"
participant Popup as "Climate Popup"
participant Shell as "Modal Shell"
participant Scripts as "Scripts"
participant HA as "Home Assistant"
User->>Card : Tap target
Card->>Shell : animate_popup_open(clim_options_popup)
Shell-->>Popup : Show scrim + header + cards
User->>Popup : Adjust arc / press ±
Popup->>Popup : Update globals + optimistic UI
Popup->>Scripts : tab5_debounce_clim_temp
Scripts->>HA : climate.set_temperature (debounced)
HA-->>Scripts : State change
Scripts->>Popup : tab5_clim_recolor (icons/target color)
User->>Popup : Tap scrim/close
Popup->>Shell : animate_popup_close()
```

**Diagram sources**
- [climate_card.yaml:73-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L83)
- [climate_popup.yaml:34-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L34-L46)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)

## Detailed Component Analysis

### Modal Shell: Scrim and Header
- Scrim: a full-screen button with configurable opacity; tapping it executes a provided close lambda
- Header: a compact 52 px bar with icon, title, and close button; vertical alignment is handled by LVGL so there is no per-popup drift; the close button executes a provided close lambda

```mermaid
classDiagram
class ModalScrim {
+width : 100%
+height : 100%
+bg_opa : ${scrim_opa}%
+on_short_click(close_lambda)
}
class ModalHeader {
+icon : string
+title : string
+title_id : string
+close_btn_id : string
+close_lambda : string
}
ModalScrim <.. ModalHeader : "used together in popups"
```

**Diagram sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [0009-modal-shell-header.md:1-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L1-L32)

### Mode Panel: Stacked HVAC Buttons
- Four HVAC modes are rendered via a single templated button component; each sets the mode globally, triggers recoloring, and calls the appropriate Home Assistant service
- An Off button has its own handler because it invokes a different service (turn off) and requires specific logic

```mermaid
flowchart TD
Start(["HVAC Button Press"]) --> SetGlobal["Set clim_hvac_mode global"]
SetGlobal --> Recolor["Execute tab5_clim_recolor"]
Recolor --> CallHA["Call climate.set_hvac_mode"]
CallHA --> End(["Done"])
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [tab5-scripts.yaml:399-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L479)

**Section sources**
- [climate_popup.yaml:48-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L99)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [0007-climate-popup-not-factorized.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md#L1-L18)

### Temperature Panel: Arc Thermostat and Controls
- Arc range: 16–30 °C; adjusting the arc updates the target optimistically and schedules a debounced set_temperature call
- ± buttons adjust the target in 0.5 °C steps with clamping and debouncing
- Room temperature is displayed at the bottom and updated by pushes from Home Assistant

```mermaid
flowchart TD
TStart(["Arc or ± Interaction"]) --> UpdateLocal["Update clim_target_temp + UI"]
UpdateLocal --> Debounce["Execute tab5_debounce_clim_temp"]
Debounce --> SetTemp["Call climate.set_temperature (after delay)"]
SetTemp --> WaitPush{"HA push received?"}
WaitPush -- Yes --> Recolor["Recolor target + icons"]
WaitPush -- No --> Idle["Wait for next interaction"]
Recolor --> Idle
```

**Diagram sources**
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### Options Panel: Presets and Airflow Controls
- Presets: toggle behavior; if the current preset equals the pressed one, it resets to none; otherwise it sets the selected preset
- Quiet fan mode: toggles between auto and quiet; updates global and calls set_fan_mode
- Airflow: two toggles for swing modes; updates global and calls set_swing_mode

```mermaid
flowchart TD
OStart(["Preset/Fan/Swing Button"]) --> ToggleGlobal["Toggle or set clim_* global"]
ToggleGlobal --> Recolor["Execute tab5_clim_recolor"]
Recolor --> CallService["Call appropriate climate.set_* service"]
CallService --> OEnd(["Done"])
```

**Diagram sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [tab5-scripts.yaml:399-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L479)

**Section sources**
- [climate_popup.yaml:212-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L309)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### Responsive Design for 1280×720
- Modal card dimensions and body offset are defined in a single token file to ensure consistent sizing and spacing across popups
- The header is compact (52 px) and leaves 20 px breathing space before the body starts at y=72
- All panels use fixed widths and positions within the 1250×690 card to fit the Tab5’s 1280×720 display without clipping

**Section sources**
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

### Touch Interaction Patterns
- Opening: tap the climate card target to open the popup and bring it to the foreground
- Scrim: tap anywhere on the dark overlay to close the popup
- Header close: tap the close button in the header to close the popup
- Arc and ±: immediate visual feedback with debounced network calls to avoid spamming Home Assistant
- Buttons: pressed state dimming for tactile feedback; each button performs optimistic UI updates before calling Home Assistant

**Section sources**
- [climate_card.yaml:73-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L83)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)

### Keyboard Accessibility Considerations
- The UI is primarily touch-driven; keyboard navigation is not explicitly implemented in the referenced files
- For keyboard users, consider adding focusable elements and key handlers in future iterations to support arrow keys for arc adjustment and Enter/Space for button activation

[No sources needed since this section provides general guidance]

### Popup Lifecycle Management
- Open: triggered from the climate card; the popup is animated into view and moved to the foreground
- Close: triggered by tapping the scrim or the header close button; the popup animates out
- Animation functions are invoked via lambdas passed to the modal shell components

**Section sources**
- [climate_card.yaml:73-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L83)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)

### State Persistence Across Sessions
- Current state snapshots (including climate-related globals) are maintained in shared globals and refreshed by push updates from Home Assistant
- The device uses a push-only model: Home Assistant detects changes and calls ESPHome API services to update the UI; the firmware parses payloads and applies them atomically

**Section sources**
- [architecture.md:11-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L15)
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)
- [tab5-scripts.yaml:399-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L479)

### Integration with the Modal Shell System
- The popup composes the shared scrim and header via includes, ensuring consistent chrome across all popups
- Geometry tokens centralize sizing and offsets, preventing drift and simplifying maintenance
- The decision record enforces a single scrim and compact header for all popups

**Section sources**
- [0009-modal-shell-header.md:1-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L1-L32)
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)

## Dependency Analysis
The popup depends on:
- UI components: modal_scrim, modal_header, and templated buttons
- Tokens: modal dimensions and offsets
- Scripts: debounced temperature updates and centralized recoloring
- Home Assistant: services for HVAC mode, preset, fan, swing, and temperature

```mermaid
graph LR
Popup["climate_popup.yaml"] --> Scrim["modal_scrim.yaml"]
Popup --> Header["modal_header.yaml"]
Popup --> HVACTpl["climate_hvac_mode_btn.yaml"]
Popup --> PresetTpl["climate_preset_toggle_btn.yaml"]
Popup --> Tokens["tab5-ui-tokens.yaml"]
Popup --> Scripts["tab5-scripts.yaml"]
Scripts --> HA["Home Assistant Services"]
```

**Diagram sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)

**Section sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)

## Performance Considerations
- Optimistic UI: immediate local updates reduce perceived latency; debounced network calls prevent flooding Home Assistant during rapid interactions
- Centralized recoloring: a single script updates all relevant icons and target colors, minimizing redundant style operations
- Push-only updates: Home Assistant pushes changes atomically, avoiding polling and reducing CPU/network overhead
- Fixed layouts and non-scrollable panels: scrollable disabled ensures predictable rendering and avoids expensive scroll calculations
- Tokenized geometry: changing sizes in one place prevents inconsistent layouts and reduces reflow costs

**Section sources**
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)
- [architecture.md:191-207](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L207)

## Troubleshooting Guide
- Popup does not open: verify the climate card target click triggers the open animation and that the popup object is not hidden
- Target not updating: check that the arc value is within 16–30 °C and that debounced set_temperature is called; confirm HA entity responds
- Icons not highlighting: ensure tab5_clim_recolor runs after setting globals; verify globals reflect current state
- Header close not working: confirm close_lambda is correctly passed to modal_header and modal_scrim
- Layout issues: validate modal_card_w/h and modal_body_y tokens; ensure header height and body offsets remain consistent

**Section sources**
- [climate_card.yaml:73-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L83)
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [tab5-scripts.yaml:383-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L479)
- [tab5-ui-tokens.yaml:13-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L24)

## Conclusion
The near-fullscreen climate control popup delivers a clear, responsive three-panel experience optimized for the Tab5’s 1280×720 display. By combining a shared modal shell, tokenized geometry, optimistic UI updates, debounced interactions, and centralized recoloring, it achieves smooth performance and consistent behavior. The design adheres to project decisions for modal chrome and factorization, while remaining extensible for future enhancements such as keyboard accessibility and additional airflow options.