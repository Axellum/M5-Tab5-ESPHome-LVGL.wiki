# LVGL Component System

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [chess_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml)
- [chess_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
10. Appendices

## Introduction
This document explains the LVGL component system architecture used by the project. It focuses on a single-page layout that composes functional areas and modal popups instead of multi-screen navigation, and it details how reusable components are defined under ui_components/ and composed into main screens. It also documents the relationship between YAML UI definitions and C++ logic implementations, including how custom widgets extend LVGL primitives, lifecycle management, event handling patterns, data binding mechanisms, guidelines for creating new components, performance optimization, memory considerations for embedded LVGL usage, and examples of common patterns such as cards, buttons, and input controls.

## Project Structure
The UI is organized around:
- A single main page (page_main) that hosts all dashboard content and overlays.
- Reusable UI components in ui_components/ that are included into pages or other components.
- Centralized styles and tokens to ensure consistency across components.
- A C++ layer that encapsulates LVGL updates, animations, gestures, and state synchronization.

```mermaid
graph TB
A["tab5-lvgl.yaml<br/>Main page and includes"] --> B["ui_components/*.yaml<br/>Reusable components"]
A --> C["tab5-styles.yaml<br/>Global styles"]
A --> D["tab5-ui-tokens.yaml<br/>Modal geometry tokens"]
A --> E["tab5-globals.yaml<br/>Shared state"]
B --> F["C++ helpers<br/>tab5_custom.*"]
F --> G["LVGL runtime"]
```

**Diagram sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L197)

**Section sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [architecture.md:123-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L161)
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)

## Core Components
- Single-page layout: page_main contains always-visible home area, a central rotating card, and a bottom region that toggles between forecast and switches views. Modal popups overlay this page for climate, lights, TV remote, assistant, calendar, plant details, console, and alarm ring.
- Reusable components:
  - Cards: climate_card.yaml defines a compact control with glass styling and optimistic updates.
  - Forecast tiles: forecast_daily.yaml composes five daily cards using shared title/temp tabs and per-card actions.
  - Modals: modal_header.yaml and modal_scrim.yaml provide consistent header chrome and a full-screen scrim; light_popup.yaml demonstrates a three-panel modal built from these building blocks.
  - Game containers: chess_game.yaml declares empty containers; C++ builds the board, HUD, and panels at runtime.
- Styles and tokens: tab5-styles.yaml defines global LVGL styles (glassmorphism theme, cards, buttons). tab5-ui-tokens.yaml centralizes modal dimensions so changing one token updates all popups consistently.
- Shared state: tab5-globals.yaml holds cross-component state (e.g., current page index, popup visibility flags, alarm states, calendar view).

**Section sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Architecture Overview
The system follows a push-only data flow: Home Assistant pushes payloads via ESPHome API services; handlers call C++ functions that parse and update LVGL widgets. The UI is declarative in YAML, while logic, animations, and LVGL mutations live in C++.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant Cpp as "tab5_custom.cpp"
participant LV as "LVGL"
HA->>API : "Service call with payload"
API->>Cpp : "parse_and_update_*_bulk(payload)"
Cpp->>LV : "Update labels/widgets safely"
LV-->>HA : "UI reflects latest state"
```

**Diagram sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

**Section sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Detailed Component Analysis

### Single-page layout and modal composition
- page_main composes:
  - Home area (clock, sensors, quick actions, compact climate card, moisture card).
  - Central rotating card (planning/rain/alerts/info).
  - Bottom region (forecast vs switches toggle).
- Modal popups use a consistent chrome:
  - modal_scrim.yaml provides a full-screen tap-to-close scrim.
  - modal_header.yaml provides icon + title + close button with standardized geometry.
  - light_popup.yaml composes three glass cards using these building blocks.

```mermaid
flowchart TD
Start(["User taps control"]) --> OpenPopup["Open modal card"]
OpenPopup --> ShowScrim["Show scrim (full-screen backdrop)"]
ShowScrim --> RenderHeader["Render header via modal_header.yaml"]
RenderHeader --> ComposeBody["Compose body (cards, inputs)"]
ComposeBody --> Interact{"User interaction?"}
Interact --> |Yes| HandleAction["Execute action (YAML lambda / script)"]
HandleAction --> UpdateState["Update globals / LVGL via C++"]
UpdateState --> Interact
Interact --> |No| ClosePopup["Close via scrim or ×"]
ClosePopup --> End(["Return to page_main"])
```

**Diagram sources**
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)

**Section sources**
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)

### Weather forecast cards and swipe pagination
- forecast_daily.yaml defines five daily cards with shared title and temperature tabs, plus per-card actions.
- Swipe pagination is handled in C++: handle_swipe_gesture() manages transitions between hourly/daily windows and updates pagination indicators and central card title.

```mermaid
sequenceDiagram
participant User as "User"
participant Page as "page_main.on_gesture"
participant Cpp as "handle_swipe_gesture()"
participant LV as "LVGL layers"
User->>Page : "Swipe left/right"
Page->>Cpp : "Pass direction and context"
Cpp->>LV : "Animate layers, update pbars, refresh titles"
LV-->>User : "New forecast window visible"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

### Climate card: optimistic updates and debouncing
- climate_card.yaml exposes target temperature with +/- buttons that optimistically update the label immediately and debounce to send a single HA command after the gesture ends.
- C++ helper update_clim_target_ui() keeps the UI in sync with real state when HA responds.

```mermaid
flowchart TD
Tap["+/-"] --> Optimistic["Update local target temp and label"]
Optimistic --> Debounce["Debounce timer starts"]
Debounce --> GestureEnd{"Gesture ended?"}
GestureEnd --> |No| Debounce
GestureEnd --> |Yes| SendCmd["Send single HA command"]
SendCmd --> SyncUI["Sync UI on response"]
```

**Diagram sources**
- [climate_card.yaml:73-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L129)
- [tab5_custom.h:471-474](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L471-L474)

**Section sources**
- [climate_card.yaml:73-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L129)
- [tab5_custom.h:471-474](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L471-L474)

### Light popup: reusable modal pattern
- light_popup.yaml composes three glass cards (Ampoule, Luminosité, Couleurs) using modal_scrim.yaml and modal_header.yaml for consistent chrome.
- Actions target a dynamic entity via current_light_entity, enabling reuse across multiple lights without duplication.

```mermaid
classDiagram
class LightPopup {
+open(light_idx)
+sync_title()
+sync_power_icon()
+sync_brightness_arc()
}
class ModalChrome {
+scrim
+header(icon,title,close_lambda)
}
LightPopup --> ModalChrome : "uses"
```

**Diagram sources**
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)

**Section sources**
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)

### Game container pattern (chess example)
- chess_game.yaml declares only empty containers; C++ builds the board, HUD, and panel at runtime.
- chess_game.h defines the game’s UI struct and lifecycle methods (open/close/is_open), keeping games isolated from HMI state.

```mermaid
sequenceDiagram
participant YAML as "chess_game.yaml"
participant Cpp as "Chess : : open()"
participant LV as "LVGL"
YAML->>Cpp : "Provide root/board/panel handles"
Cpp->>LV : "Create pieces, HUD, panels once"
Note over Cpp,LV : "Pre-allocated pool, zero allocation in loop"
Cpp-->>YAML : "Game ready"
```

**Diagram sources**
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [chess_game.h:101-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L101-L128)

**Section sources**
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [chess_game.h:101-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L101-L128)

## Dependency Analysis
- YAML components depend on:
  - Global styles from tab5-styles.yaml (card, modal, button styles).
  - Geometry tokens from tab5-ui-tokens.yaml (modal sizes, header height, body offsets).
  - Shared state from tab5-globals.yaml (popup visibility, active panels, modes).
- C++ layer depends on:
  - LVGL runtime to mutate widgets safely.
  - ESPHome APIs to receive pushed data and trigger scripts.
- Games depend on:
  - Dedicated LVGL pages declared skip: true to avoid swipe navigation.
  - Local timers and pre-allocated pools to avoid heap pressure during gameplay.

```mermaid
graph LR
Styles["tab5-styles.yaml"] --> Comp["ui_components/*.yaml"]
Tokens["tab5-ui-tokens.yaml"] --> Comp
Globals["tab5-globals.yaml"] --> Comp
Comp --> Cpp["tab5_custom.*"]
Cpp --> LV["LVGL"]
Games["*_game.yaml"] --> GameCpp["Game C++ modules"]
GameCpp --> LV
```

**Diagram sources**
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)

**Section sources**
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)

## Performance Considerations
- Push-only updates reduce polling overhead; payloads are bulk-parsed in C++ to minimize LVGL calls and redraws.
- Global styles reduce style allocations; referencing IDs avoids per-widget style objects.
- Animations are tuned for short durations and small amplitudes to limit repaint cost.
- Games pre-allocate LVGL resources and recycle them; lv_timer runs only while open.
- UTF-8 normalization prevents reflows due to malformed strings; color mapping uses efficient lookups.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If popups do not close: verify modal_scrim.yaml close_lambda and that animate_popup_close is called; ensure no animation is already running on the same object.
- If swipe pagination misbehaves: check that gesture handler receives correct coordinates and that layers are properly hidden/shown; confirm pagination bars are updated.
- If colors/text appear garbled: ensure text is normalized via UTF-8 helpers and that recolor markup is enabled only when needed.
- If modal geometry overlaps: adjust tokens in tab5-ui-tokens.yaml rather than hardcoding positions in components.

**Section sources**
- [tab5_custom.h:153-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L153-L197)
- [tab5_custom.cpp:36-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L36-L101)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Conclusion
The LVGL component system centers on a single-page layout composed of reusable components and modals, with a clear separation between declarative YAML UI and robust C++ logic. Consistent styles and tokens ensure visual coherence, while centralized helpers manage animations, gestures, and data binding. Games follow an isolated, resource-conscious pattern. This architecture supports maintainable growth, predictable behavior, and optimized performance on embedded hardware.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Guidelines for Creating New Reusable Components
- Use ui_components/ for reusable pieces; include them where needed.
- Prefer modal_header.yaml and modal_scrim.yaml for consistent popups; define geometry via tab5-ui-tokens.yaml.
- Keep logic out of YAML lambdas; delegate to C++ helpers in tab5_custom.* for LVGL updates and complex flows.
- Bind to globals in tab5-globals.yaml for shared state; avoid static lambdas that can cause subtle bugs.
- Follow the glassmorphism theme by referencing styles from tab5-styles.yaml.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L197)

### Memory Management for Embedded LVGL
- Avoid std::string in tight loops; use stack buffers and strtok_r for parsing.
- Pre-allocate LVGL objects for games; reuse via show/hide and set_pos.
- Limit animation duration and amplitude to reduce repaint cost.
- Use global styles to minimize allocations.

**Section sources**
- [tab5_custom.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L13)
- [architecture.md:224-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L237)

### Common Component Patterns
- Cards: Use style_meteo_card or style_glass_card; compose with transparent containers and invisible hit zones for interactions.
- Buttons: Apply pressed scale via C++ helper; keep radius and glass styling consistent.
- Input controls: Use arcs/sliders with optimistic updates and debounced commands; sync back from HA responses.

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)