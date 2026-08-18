# Component Architecture

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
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
This document explains the LVGL component architecture used by the Tab5 project’s single-page dashboard. The design keeps all UI components on one page and uses modal popups for secondary flows instead of multi-screen navigation. The main page (page_main) acts as a container for functional areas: status icons, voice assistant panel, clock display, climate controls, central information card, forecast layers, and system console. It also documents the lifecycle management, gesture-based event handling, the relationship between YAML UI definitions and C++ logic, the modular include system, memory considerations, state synchronization, and performance optimizations for embedded environments.

## Project Structure
The UI is defined declaratively in YAML and composed via includes. The core layout file defines page_main with widgets, gestures, and includes for reusable components. Styles, fonts, colors, and global tokens are centralized to ensure consistency and reuse across components.

```mermaid
graph TB
A["tab5-lvgl.yaml<br/>page_main + includes"] --> B["ui_components/*.yaml<br/>reusable modules"]
A --> C["tab5-styles.yaml<br/>colors, fonts, styles"]
A --> D["tab5-ui-tokens.yaml<br/>modal geometry tokens"]
A --> E["tab5-globals.yaml<br/>shared state"]
B --> F["tab5_custom.h/.cpp<br/>C++ logic & helpers"]
F --> G["LVGL runtime<br/>animations, gestures"]
```

**Diagram sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [tab5-styles.yaml:19-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:111-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L177)

**Section sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [tab5-styles.yaml:19-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Core Components
- page_main: Single-page container that hosts status icons, voice assistant trigger, Home Assistant control buttons, moisture sensors, climate card, central info card, pagination indicators, forecast layers, and modals.
- Central Panel: Rotator showing planning, rain, alerts, info, and HA alerts; driven by a context struct and synchronized from globals.
- Forecast Layers: Hourly and daily forecast layers navigated via swipe gestures with crossfade transitions.
- Modals: Reusable popup shell with shared scrim and header; opened/closed via animation helpers.
- Clock Roller: Per-digit rolling mechanism for time updates with measured font metrics at boot.
- Gesture Handling: Swipe detection delegates to C++ to manage forecast pages and central panel rotation.

Key responsibilities:
- YAML declares structure, IDs, and events.
- C++ implements logic, animations, parsing, and LVGL updates through helper functions.
- Globals hold shared state read/written by multiple handlers.

**Section sources**
- [tab5-lvgl.yaml:14-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L14-L674)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5_custom.cpp:2078-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2078-L2261)

## Architecture Overview
The architecture follows a clear separation:
- Declarative UI in YAML with !include composition.
- Centralized styling and tokens for consistent look-and-feel.
- C++ layer encapsulating all LVGL manipulation and business logic.
- Shared globals for cross-handler state.
- Modal overlays for secondary tasks without leaving the main page.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL page_main"
participant Handler as "on_gesture handler"
participant Logic as "handle_swipe_gesture()"
participant Anim as "animate_* helpers"
participant UI as "Forecast/Central panels"
User->>LVGL : Swipe left/right
LVGL->>Handler : lv_indev_get_gesture_dir()
Handler->>Logic : handle_swipe_gesture(dir, y, index, layers, slots, fonts, pbars, title_wrap, ctx)
Logic->>UI : Update titles, visibility, data
Logic->>Anim : animate_swipe_horizontal(out_layer, in_layer, dir)
Anim-->>LVGL : Apply x/opa animations
LVGL-->>User : Smooth transition to next page
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)
- [tab5_custom.cpp:2213-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2213-L2261)

## Detailed Component Analysis

### Main Page (page_main) as Container
- Hosts top-left status icons and voice assistant trigger area.
- Contains a large clock tile with an invisible overlay button for alarm and calendar actions.
- Provides quick access to Home Assistant controls, system console, and TV remote via buttons.
- Includes moisture sensors and climate card.
- Central card rotates among planning, rain, alerts, info, and HA alerts.
- Pagination dots indicate current forecast page.
- Bottom layers include forecast daily/hourly, switches, console, and various popups.

Design notes:
- All elements live on one page; navigation is achieved via gestures and modal overlays.
- Invisible hit zones capture interactions without altering visual layout.
- Crossfade transitions avoid jarring jumps when switching between forecast and switches.

**Section sources**
- [tab5-lvgl.yaml:40-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L674)

### Modular Include System
- Reusable components are included via !include to keep page_main concise and maintainable.
- Examples: climate_card, forecast_daily, forecast_hourly, switches_card, console_sys, and multiple popups.
- Shared modal chrome is enforced by including modal_scrim and modal_header templates, ensuring consistent sizing and behavior.

Benefits:
- Consistent modal appearance and behavior across popups.
- Reduced duplication and easier maintenance.
- Centralized geometry tokens allow changing modal sizes globally.

**Section sources**
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [0009-modal-shell-header.md:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L1-L11)

### Event Handling and Gesture Recognition
- page_main.on_gesture captures LVGL gestures and delegates to handle_swipe_gesture().
- The function manages forecast page index, updates titles, toggles visibility of forecast layers, and animates transitions.
- Central panel rotation is handled via advance_central_panel_rotator and sync functions.
- Inactivity timers return users to the main forecast page or close popups after idle periods.

Patterns:
- Gesture -> C++ handler -> LVGL updates via helpers.
- Animation parameters centralized in UIAnim namespace for consistency and performance tuning.

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:111-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L177)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)
- [tab5_custom.cpp:2078-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2078-L2261)

### Relationship Between YAML UI Definitions and C++ Logic
- YAML defines widgets, IDs, styles, and event bindings (e.g., on_short_click, on_gesture).
- C++ provides helper functions to update labels, icons, and layers safely, avoiding direct LVGL calls from YAML lambdas where possible.
- Parsing bulk payloads (weather, alerts) happens in C++ to minimize heap usage and ensure robust UTF-8 handling.
- Colors and fonts are referenced by IDs from tab5-styles.yaml, keeping UI consistent.

Examples:
- Weather icon updates use update_meteo_icon with font selection based on context.
- Central panel visibility is synchronized via sync_central_ctx and sync_central_panel_visibility.
- Popup open/close uses animate_popup_open/close with shared scrim.

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:708-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L764)
- [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004)
- [tab5-styles.yaml:19-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L435)

### Lifecycle Management and State Synchronization
- Global variables store shared state such as active_page, forecast_page_index, conversation_mode, and alert flags.
- CentralPanelCtx aggregates pointers to wrappers and flags for the central rotator; it is updated before each rotation or dismissal.
- Boot-time initialization sets up button press animations and clock roller layout once LVGL layout completes.
- Inactivity tracking resets activity on user interaction or vocal pipeline events to prevent unintended closures.

Synchronization flow:
- YAML scripts set globals and call C++ helpers to update UI.
- C++ reads globals to determine visibility and content, then applies LVGL changes via helpers.

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5-styles.yaml:453-476](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L453-L476)

### Memory Management and Performance Optimization
- Avoid std::string in tight loops; use stack buffers and strtok_r for parsing to reduce heap fragmentation.
- Payload length checks prevent OOM conditions during bulk data processing.
- Animation durations and amplitudes are tuned for responsiveness and reduced repaint cost.
- Idempotent LVGL operations guard against unnecessary invalidations (e.g., show() checks flag state before updating).
- Fonts and glyphs are minimized to only what is displayed, reducing flash size and memory footprint.

Practical techniques:
- Centralize animation constants in UIAnim for easy tuning.
- Use style_definitions for reusable glassmorphism effects without duplicating properties.
- Defer heavy computations off the critical path; update UI incrementally.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.h:111-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L177)
- [tab5-styles.yaml:302-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L435)
- [pinball_game.cpp:527-560](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L527-L560)

### Central Information Card Rotator
- Displays planning, rain, alerts, info, and individual HA alerts.
- Rotation advances to the next active panel using central_panel_is_active and transition_widgets.
- Visibility is synchronized via sync_central_panel_visibility, hiding inactive wrappers and showing the active one.
- Titles for forecast pages are updated dynamically based on page index and data availability.

Flowchart:
```mermaid
flowchart TD
Start(["Advance Panel"]) --> Next["Compute next panel index"]
Next --> CheckActive{"Is next panel active?"}
CheckActive --> |No| TryNext["Try next index"]
TryNext --> CheckActive
CheckActive --> |Yes| Transition["transition_widgets(out, in)"]
Transition --> UpdateIndex["Update current_panel"]
UpdateIndex --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:722-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L736)
- [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)

**Section sources**
- [tab5_custom.cpp:680-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L764)

### Modal Popups and Scrim
- All popups share a single scrim overlay configured via modal_scrim.yaml with configurable opacity and close lambda.
- Header bar is standardized via modal_header template, ensuring consistent title placement and close behavior.
- Open/close animations use animate_popup_open/close with fade-in/out and automatic hiding at completion.
- Geometry tokens define modal card dimensions and body offsets, enabling consistent layouts across popups.

Sequence:
```mermaid
sequenceDiagram
participant User as "User"
participant Popup as "Popup Card"
participant Scrim as "Modal Scrim"
participant Anim as "animate_popup_open/close"
User->>Popup : Tap action
Popup->>Scrim : Clear hidden, set transparent
Popup->>Anim : animate_popup_open(card, scrim)
Anim->>Scrim : Fade in
Anim->>Popup : Fade in
User->>Scrim : Tap scrim
Scrim->>Anim : animate_popup_close(card, scrim)
Anim->>Popup : Fade out, hide
Anim->>Scrim : Fade out, hide
```

**Diagram sources**
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004)

**Section sources**
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004)

### Climate Controls
- Climate card displays room temperatures and target temperature within a glass-styled zone.
- Buttons adjust target temperature optimistically and debounce requests to Home Assistant.
- Clicking the target opens the climate options popup.

Behavior:
- Immediate UI feedback via update_clim_target_ui while debouncing network calls.
- Consistent styling with other interactive elements.

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)

## Dependency Analysis
The system exhibits low coupling between UI definition and logic:
- YAML depends on IDs and styles defined centrally.
- C++ depends on LVGL APIs and ESPHome components but abstracts them behind helpers.
- Globals provide a shared contract between YAML scripts and C++.

```mermaid
graph LR
YAML["YAML UI"] --> Helpers["C++ Helpers"]
Helpers --> LVGL["LVGL Runtime"]
YAML --> Globals["Shared Globals"]
Helpers --> Globals
Globals --> YAML
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)

## Performance Considerations
- Keep animations short and subtle to reduce repaint costs on embedded hardware.
- Avoid redundant LVGL updates; check flags before setting styles or text.
- Use stack buffers for parsing to minimize heap usage and fragmentation.
- Centralize animation constants for easy tuning and consistent feel.
- Minimize font glyph sets to only necessary characters to save memory.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Gestures not triggering: Ensure page_main.on_gesture is wired and handle_swipe_gesture receives correct parameters.
- Popups not closing: Verify scrim is visible and close_lambda is correctly bound; check animate_popup_close is called.
- Incorrect UTF-8 rendering: Use normalize_text_utf8 and fix_utf8_mojibake helpers before setting label text.
- Memory pressure: Monitor console diagnostics and avoid large allocations in hot paths; prefer stack buffers.

**Section sources**
- [tab5_custom.cpp:38-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L38-L101)
- [tab5_custom.cpp:1964-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2004)

## Conclusion
The Tab5 LVGL architecture leverages a single-page design with modal popups to deliver a cohesive, responsive interface optimized for embedded devices. YAML defines structure and events, while C++ encapsulates logic, animations, and state synchronization. Centralized styles, tokens, and helpers ensure consistency and maintainability. Careful attention to memory usage, animation performance, and robust error handling makes the system suitable for resource-constrained environments.