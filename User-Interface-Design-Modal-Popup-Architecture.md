# Modal Popup Architecture

<cite>
**Referenced Files in This Document**
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [tv_remote_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml)
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the modal popup system that provides contextual interfaces without navigating away from the current screen. It covers the modal shell (header, scrim, and content), how modals are layered and dismissed while preserving application state, and guidelines for creating new modal types with consistent transitions and interactions. It also documents touch interaction patterns, keyboard navigation considerations, and accessibility guidance for modal dialogs on this LVGL-based ESPHome UI.

## Project Structure
The modal system is composed of:
- Shared shell components: a reusable header bar and a single full-screen scrim overlay.
- Geometry tokens that centralize modal sizing and spacing.
- Popups that compose the shell with their own content (e.g., climate control, light control, calendar, assistant, TV remote, alarm, plant details).

```mermaid
graph TB
A["Modal Shell"] --> B["Header (modal_header.yaml)"]
A --> C["Scrim (modal_scrim.yaml)"]
A --> D["Content Card"]
D --> E["Climate Popup"]
D --> F["Light Popup"]
D --> G["Calendar Popup"]
D --> H["Assistant Popup"]
D --> I["TV Remote Popup"]
D --> J["Alarm Popup"]
D --> K["Pots Detail Popup"]
L["Geometry Tokens"] --> D
```

**Diagram sources**
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)
- [pots_popup.yaml:17-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L38)

**Section sources**
- [0009-modal-shell-header.md:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L32)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Core Components
- Modal header: A compact, full-width title bar with an icon, title label, and close button. Vertical alignment is handled by LVGL to prevent drift across popups.
- Scrim: A full-screen overlay button that dims background content and closes the modal on tap. Opacity is parameterized per layering context.
- Geometry tokens: Centralized variables for modal card size, header height, body start offset, bottom action bar offset, and specialized offsets used by specific popups.

Key responsibilities:
- Header standardizes chrome across all modals.
- Scrim captures user taps to dismiss and visually isolates the modal.
- Tokens ensure consistent sizing and spacing across all popups.

**Section sources**
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [0009-modal-shell-header.md:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L32)

## Architecture Overview
Each popup composes the shared shell and adds its own content:
- The scrim is included first to capture background taps.
- The modal card uses standardized width/height from tokens.
- The header is included next; content begins at the token-defined body y-offset.
- Dismissal flows through a lambda passed into the header and scrim, which calls a centralized animation helper to close the modal.

```mermaid
sequenceDiagram
participant U as "User"
participant S as "Scrim"
participant H as "Header Close"
participant M as "Popup Card"
participant A as "animate_popup_open/close"
U->>S : Tap scrim
S-->>A : Execute close_lambda
U->>H : Tap close button
H-->>A : Execute close_lambda
A-->>M : Hide and fade out card
A-->>S : Hide and fade out scrim
```

**Diagram sources**
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [tab5_custom.cpp:1939-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L1972)

## Detailed Component Analysis

### Modal Header
- Provides a consistent title area with icon, title label, and close button.
- Uses LVGL alignment to keep elements vertically centered within the header.
- Expects parameters for icon, icon color, title text, title label id, close button id, and a close lambda.

Usage pattern:
- Include the header in every popup.
- Pass a close lambda that triggers the modal’s dismissal animation.

**Section sources**
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

### Scrim Overlay
- Full-screen button with configurable opacity.
- On short click, executes the provided close lambda to close the modal.
- Single source of truth for dimming behavior across all modals.

Layering rule:
- Top-level popups use higher opacity.
- Nested sub-popups use lower opacity to stack over an already-dimmed screen.

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [0009-modal-shell-header.md:17-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L17-L18)

### Geometry Tokens
- Define modal card width/height, header height, body start y, bottom action bar offset, and specialized offsets (e.g., calendar grid, assistant response).
- Changing these values updates all popups consistently.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [0009-modal-shell-header.md:18-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L18-L20)

### Popup Examples

#### Climate Control Popup
- Composes scrim, modal card, and header.
- Content organized into three glass cards: mode selection, temperature arc control, and options (presets, fan, swing).
- Uses optimistic UI updates and debounced Home Assistant service calls.

**Section sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)

#### Light Control Popup
- Composes scrim, modal card, and header.
- Three glass cards: lamp selector/power, brightness arc with live percentage and shortcuts, and color presets.
- Shares entity references via dynamic ids to control multiple lights.

**Section sources**
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [light_popup.yaml:43-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L369)

#### Calendar Popup (with nested day detail sub-popup)
- Composes scrim, modal card, and header.
- Includes month navigation buttons aligned with the header row.
- Renders a 7x6 grid of day cells and a legend.
- Supports a nested sub-popup for day details with a lower-opacity scrim to stack over the calendar.

**Section sources**
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [calendar_popup.yaml:46-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L46-L155)
- [calendar_popup.yaml:157-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L157-L229)

#### Voice Assistant Popup
- Composes scrim, modal card, and header.
- Left column for settings (LLM pipeline, wake word, text size, mute/volume).
- Right column for request and response areas, including scrollable response content and image support.
- Bottom action bar with microphone, stop, and close actions.

**Section sources**
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [assistant_popup.yaml:39-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L39-L363)

#### TV Remote Popup
- Composes scrim, modal card, and header.
- Three-column layout: left controls, center directional ring with transport row below, right volume rocker with mute.
- Bottom app shortcut row invoking a Home Assistant script to launch apps.

**Section sources**
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [tv_remote_popup.yaml:44-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L44-L528)

#### Alarm Settings Popup
- Composes scrim, modal card, and header.
- Two-column layout: activation/time/day/mode/lead windows on the left; next alarm info, sound, repetition, announcements on the right.
- Bottom action bar includes test, stop, and close.

**Section sources**
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)
- [alarm_popup.yaml:46-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L772)

#### Plant Details Popup
- Composes scrim, modal card, and header.
- Displays five fixed plant detail cards with metrics and status.

**Section sources**
- [pots_popup.yaml:17-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L46)

### Layering and State Management
- Each popup defines its own root object with hidden/invisible styles until shown.
- Opening/closing uses a centralized animation helper that fades both scrim and card.
- Nested modals (e.g., calendar day detail) use a lower scrim opacity to stack visually without re-dimming the entire screen.

```mermaid
flowchart TD
Start(["Open Modal"]) --> ShowScrim["Show scrim with configured opacity"]
ShowScrim --> ShowCard["Show modal card"]
ShowCard --> Interact{"User interaction?"}
Interact --> |Tap scrim or close| CloseFlow["Execute close_lambda"]
CloseFlow --> AnimateClose["Fade out card and scrim"]
AnimateClose --> End(["Modal closed"])
Interact --> |Action| DoAction["Perform action (e.g., HA service)"]
DoAction --> Interact
```

**Diagram sources**
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [tab5_custom.cpp:1939-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L1972)

**Section sources**
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [tab5_custom.cpp:1939-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L1972)

## Dependency Analysis
- All popups depend on the shared header and scrim includes.
- All popups depend on geometry tokens for consistent sizing.
- Dismissal depends on a close lambda wired to a centralized animation routine.

```mermaid
graph LR
T["tab5-ui-tokens.yaml"] --> P1["climate_popup.yaml"]
T --> P2["light_popup.yaml"]
T --> P3["calendar_popup.yaml"]
T --> P4["assistant_popup.yaml"]
T --> P5["tv_remote_popup.yaml"]
T --> P6["alarm_popup.yaml"]
T --> P7["pots_popup.yaml"]
H["modal_header.yaml"] --> P1
H --> P2
H --> P3
H --> P4
H --> P5
H --> P6
H --> P7
S["modal_scrim.yaml"] --> P1
S --> P2
S --> P3
S --> P4
S --> P5
S --> P6
S --> P7
A["tab5_custom.cpp<br/>animate_popup_*"] --> P1
A --> P2
A --> P3
A --> P4
A --> P5
A --> P6
A --> P7
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)
- [pots_popup.yaml:17-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L38)
- [tab5_custom.cpp:1939-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L1972)

**Section sources**
- [0009-modal-shell-header.md:24-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L24-L32)

## Performance Considerations
- Use the shared header and scrim to avoid redundant rendering and maintain consistent performance across modals.
- Prefer optimistic UI updates where possible (e.g., immediate local state changes before network calls) to reduce perceived latency.
- Debounce rapid inputs (e.g., brightness or temperature adjustments) to limit excessive service calls.
- Keep animations short and perceptible; the open/close animation duration is tuned for responsiveness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Inconsistent header alignment: Ensure you include the shared header and do not override vertical positioning manually.
- Scrim not closing modal: Verify the close lambda is correctly wired in both the scrim and header.
- Misaligned content: Confirm you use the token-defined body y-offset for content placement.
- Nested modal stacking: For sub-popups, use the lower scrim opacity so it stacks over an already-dimmed screen.

Validation checklist:
- Every popup includes the shared header and scrim.
- No inline scrim overrides exist outside the shared component.
- Card dimensions come from tokens, not hard-coded values.
- Close lambdas call the centralized animation helper.

**Section sources**
- [0009-modal-shell-header.md:24-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L24-L32)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Conclusion
The modal system standardizes the user experience across diverse features by centralizing chrome and geometry. Popups remain focused on domain-specific content while relying on shared components for consistent appearance, reliable dismissal, and smooth transitions. Following the guidelines ensures maintainability, consistency, and a predictable interaction model.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a New Modal Type
Steps:
1. Create a new popup file under ui_components.
2. Include the scrim with appropriate scrim_opa (85 for top-level, 60 for nested).
3. Add a modal card using token-defined width/height.
4. Include the header with required vars (icon, icon_color, title, title_id, close_btn_id, close_lambda).
5. Place content starting at the token-defined body y-offset.
6. Wire close actions to the centralized animation helper via close_lambda.

Guidelines:
- Keep the header unchanged; add sibling controls only if they align with the header row.
- Avoid inline scrims; reuse the shared scrim.
- Use tokens for all geometry-sensitive values.

**Section sources**
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

### Managing Modal Stacks
- Top-level modals use higher scrim opacity.
- Nested modals use lower scrim opacity to stack visually.
- Dismissal should cascade appropriately (e.g., closing a nested modal returns focus to the parent).

**Section sources**
- [calendar_popup.yaml:190-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L229)
- [0009-modal-shell-header.md:17-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L17-L18)

### Touch Interaction Patterns
- Scrim tap closes the modal.
- Header close button closes the modal.
- Buttons use short clicks for actions; arcs and sliders provide continuous input with debouncing where applicable.

**Section sources**
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)

### Keyboard Navigation Support
- LVGL supports focus traversal and key events; ensure interactive widgets have logical order and visible focus indicators.
- Map common keys (Enter/OK, Back/Esc) to confirm actions and close modals respectively.

[No sources needed since this section provides general guidance]

### Accessibility Considerations
- Provide clear titles and icons in the header for context.
- Ensure sufficient contrast for text and icons.
- Make actionable elements large enough for touch targets.
- Announce modal open/close states when integrated with voice feedback systems.

[No sources needed since this section provides general guidance]