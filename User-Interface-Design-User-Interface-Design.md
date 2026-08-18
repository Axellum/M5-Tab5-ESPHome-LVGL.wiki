# User Interface Design

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
- [0002-single-page-swipe-navigation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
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
This document describes the LVGL-based user interface for the Tab5 device. The interface is a single 1280×720 page with functional areas and modal popups instead of multi-screen navigation. It explains the component system under ui_components/, the centralized style definitions in tab5-styles.yaml, and the dimensional tokens in tab5-ui-tokens.yaml. It also covers the glass card design pattern, vector font usage replacing images, dynamic color coding for status indication, responsive layout considerations for 1280×720, modal popup architecture (header, scrim, content), guidelines for creating new components, maintaining consistent styling, optimizing rendering performance, accessibility and touch interaction patterns, visual feedback mechanisms, and the relationship between YAML UI definitions and C++ logic implementations.

## Project Structure
The UI is organized around:
- A single main page (page_main) that hosts always-visible home content, a rotating central card, and a bottom region that toggles between weather forecast and switch controls.
- Modal popups for detailed tasks (climate, lights, assistant, calendar, console, TV remote, plant details).
- Reusable UI components in ui_components/ (modals, headers, scims, cards, game pages).
- Centralized styles and tokens in tab5-styles.yaml and tab5-ui-tokens.yaml.
- C++ logic in tab5_custom.cpp (not shown here) invoked from YAML lambdas to handle gestures, data parsing, and LVGL updates.

```mermaid
graph TB
A["page_main (1280x720)"] --> B["Home area<br/>clock, sensors, quick actions"]
A --> C["Central card<br/>planning/rain/alerts/info"]
A --> D["Bottom region<br/>forecast or switches"]
A --> E["Popups<br/>climate/light/assistant/calendar/console/tv/pots"]
E --> F["modal_header.yaml"]
E --> G["modal_scrim.yaml"]
H["tab5-styles.yaml"] --> A
I["tab5-ui-tokens.yaml"] --> E
```

**Diagram sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)

## Core Components
- Single-page dashboard: page_main contains the home area, central rotating card, and bottom region. Swipe gestures navigate forecast windows; a dedicated button opens the system console.
- Glass cards: Reusable glassmorphism style applied to cards and buttons using gradients, semi-transparent backgrounds, subtle borders, and shadows.
- Vector icons: Material Design Icons rendered as TTF fonts; weather glyphs via a custom icon font. No bitmap images for icons.
- Dynamic colors: Semantic colors for temperature, moisture, alerts, and status; computed on the Home Assistant side and pushed to the device.
- Modal popups: Standardized header, scrim, and content; geometry controlled by tokens.

Key implementation anchors:
- Page layout and gesture handling: [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- Style definitions and fonts: [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- Dimensional tokens: [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- Push-only data flow and C++ integration: [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)

**Section sources**
- [tab5-lvgl.yaml:12-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L674)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)
- [ui_design.md:56-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L56-L67)
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)

## Architecture Overview
The UI follows a push-only model: Home Assistant detects state changes and calls ESPHome API services; the firmware parses payloads and updates LVGL widgets directly. The dashboard is one page; overlays are modals. Games use separate LVGL pages outside the dashboard flow.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant CPP as "C++ Logic"
participant LV as "LVGL UI"
HA->>ESP : "Service call (e.g., tab5_maj_previsions_jours_bulk)"
ESP->>CPP : "Lambda handler invokes parser"
CPP->>LV : "Update labels/cards (targeted invalidation)"
LV-->>HA : "No polling; last known state remains on screen"
```

**Diagram sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

**Section sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

## Detailed Component Analysis

### Main Page Layout and Navigation
- Home area: Always visible clock, indoor sensors, quick actions, compact climate card, plant moisture card.
- Central card: Rotates among planning, rain, alerts, info; paused when off default forecast window.
- Bottom region: Toggle between forecast (swipe left/right) and switches; swipe zone limited to lower band.
- Gesture handling delegated to C++ via lambda in YAML.

```mermaid
flowchart TD
Start(["User Interaction"]) --> CheckZone{"Gesture zone?"}
CheckZone --> |Lower band y≥333| Swipe["handle_swipe_gesture()"]
CheckZone --> |Top-left buttons| Actions["Open popups / toggle views"]
Swipe --> ForecastPages["Cycle forecast windows"]
Actions --> Console["Open console overlay"]
Actions --> ClimatePopup["Open climate popup"]
Actions --> LightPopup["Open light popup"]
Actions --> AssistantPopup["Open assistant popup"]
Actions --> CalendarPopup["Open calendar popup"]
Actions --> PotsPopup["Open plant details popup"]
ForecastPages --> End(["Render updated layers"])
Console --> End
ClimatePopup --> End
LightPopup --> End
AssistantPopup --> End
CalendarPopup --> End
PotsPopup --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [architecture.md:155-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L163)

**Section sources**
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [architecture.md:155-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L163)

### Glass Card Design Pattern
- Glassmorphism achieved via vertical gradient, semi-transparent background, thin luminous border, and soft shadow.
- Reusable styles: style_meteo_card, style_clim_btn, style_glass_card, style_modal_card.
- Applied consistently across cards, buttons, and modals.

```mermaid
classDiagram
class Styles {
+style_meteo_card
+style_clim_btn
+style_glass_card
+style_modal_card
}
class Cards {
+ClimateCard
+ForecastCards
+SwitchesCard
}
class Modals {
+ClimatePopup
+LightPopup
+ConsoleSys
}
Styles --> Cards : "applied"
Styles --> Modals : "applied"
```

**Diagram sources**
- [tab5-styles.yaml:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L339-L435)
- [climate_card.yaml:56-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L64)
- [console_sys.yaml:47-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L47-L53)

**Section sources**
- [tab5-styles.yaml:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L339-L435)
- [climate_card.yaml:56-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L64)
- [console_sys.yaml:47-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L47-L53)

### Vector Fonts Instead of Images
- Icons are rendered from TTF fonts (Material Design Icons and custom weather glyphs).
- Benefits: smaller footprint, free scaling, reduced RAM usage at 1 bpp.

**Section sources**
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)

### Dynamic Color Coding for Status Indication
- Colors map temperatures, moisture, alerts, and microphone states.
- Computed on Home Assistant side and embedded into label strings or applied via LVGL updates.

**Section sources**
- [ui_design.md:56-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L56-L67)
- [screens.md:229-249](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L229-L249)
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)

### Responsive Layout for 1280×720
- All popups sized via tokens (modal_card_w/h, modal_body_y, modal_bottom_y).
- Consistent spacing and alignment ensure readability and touch targets.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

### Modal Popup Architecture
- Header: Shared title bar with icon, title, and close button; vertical alignment handled by LVGL to prevent drift.
- Scrim: Full-screen dark overlay with configurable opacity; tap closes the popup.
- Content: Glass card with structured sections; scroll disabled to avoid accidental scrolling during interactions.

```mermaid
sequenceDiagram
participant U as "User"
participant P as "Popup (YAML)"
participant H as "Header"
participant S as "Scrim"
participant L as "LVGL Layer"
U->>P : "Tap action"
P->>L : "animate_popup_open(id, nullptr)"
P->>H : "!include modal_header.yaml"
P->>S : "!include modal_scrim.yaml"
U->>S : "Tap scrim"
S->>P : "close_lambda"
P->>L : "animate_popup_close(id, nullptr)"
```

**Diagram sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

### Relationship Between YAML UI Definitions and C++ Logic
- YAML declares widgets, includes components, and binds events to lambdas.
- Lambdas invoke C++ functions for parsing, state transitions, and LVGL updates.
- Push-only paradigm ensures minimal network overhead and robust offline behavior.

```mermaid
flowchart TD
Y["YAML Event Handler"] --> L["Lambda (C++)"]
L --> P["Parser / State Machine"]
P --> V["LVGL Update Functions"]
V --> R["Rendered UI Changes"]
```

**Diagram sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [architecture.md:177-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L177-L187)

**Section sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [architecture.md:177-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L177-L187)

## Dependency Analysis
- UI components depend on shared styles and tokens.
- Popups include modal_header and modal_scrim for consistent chrome.
- Game pages are isolated and not part of the dashboard flow.

```mermaid
graph LR
Tokens["tab5-ui-tokens.yaml"] --> Popups["Popups"]
Styles["tab5-styles.yaml"] --> Popups
Styles --> Cards["Cards"]
Popups --> Header["modal_header.yaml"]
Popups --> Scrim["modal_scrim.yaml"]
Dashboard["page_main"] --> Cards
Dashboard --> Popups
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [0002-single-page-swipe-navigation.md:19-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L19-L29)

## Performance Considerations
- Avoid rounded corners on transparent containers to reduce clipping computations.
- Use zero padding on structural containers to minimize collision detection overhead.
- Invalidate only changed widgets rather than full-screen redraws.
- Prefer global style objects over inline styles to reduce PSRAM allocations.
- Keep fonts at 1 bpp for icons to balance quality and CPU/RAM cost.

**Section sources**
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)

## Troubleshooting Guide
- If popups misalign, verify token values (modal_card_w/h, modal_body_y) and ensure includes are used consistently.
- For flickering or unexpected scrolling, confirm scrollable flags are set to false on modal cards and sub-cards.
- When console diagnostics show stale values, open the console via its dedicated button to refresh status immediately.
- If swipe gestures do not paginate forecasts, ensure the bottom region is in forecast mode and the gesture zone is respected.

**Section sources**
- [console_sys.yaml:16-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L16-L23)
- [tab5-lvgl.yaml:282-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L282-L309)
- [architecture.md:155-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L163)

## Conclusion
The Tab5 UI is a cohesive, single-page dashboard with standardized modal popups, reusable glass cards, vector icons, and dynamic color coding. Centralized styles and tokens ensure consistency and maintainability. The push-only architecture and targeted LVGL updates deliver smooth performance on constrained hardware. Following the guidelines for new components, styling, and performance will keep the interface responsive and accessible.

## Appendices

### Guidelines for Creating New UI Components
- Use modal_header.yaml and modal_scrim.yaml for consistent chrome; pass variables for icon, title, close button id, and close lambda.
- Size popups using tokens from tab5-ui-tokens.yaml; avoid hard-coded dimensions.
- Apply glass styles from tab5-styles.yaml; prefer style_glass_card for content panels and style_clim_btn for interactive elements.
- Keep scrollable false on modal cards to prevent accidental scrolling during interactions.
- Bind events to lambdas that call C++ helpers for parsing and LVGL updates; avoid heavy logic in YAML.

**Section sources**
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-styles.yaml:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L339-L435)
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)

### Accessibility and Touch Interaction Patterns
- Provide clear visual feedback via pressed states (bg_opa changes) and semantic colors.
- Ensure touch targets are large enough (e.g., 80×44 header close button, 96×64 modal × buttons).
- Use consistent gestures: short tap for actions, long press for deeper features (calendar, assistant).
- Maintain stable layouts when elements are inactive; recolor opacity instead of hiding to preserve geometry.

**Section sources**
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)
- [assistant_popup.yaml:305-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L305-L363)
- [ui_design.md:70-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L70-L82)

### Optimizing Rendering Performance
- Minimize full invalidations; update specific widgets.
- Avoid unnecessary radius on transparent containers.
- Use global styles and shared components to reduce allocations.
- Leverage push-only updates to keep the UI responsive even under network variability.

**Section sources**
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)