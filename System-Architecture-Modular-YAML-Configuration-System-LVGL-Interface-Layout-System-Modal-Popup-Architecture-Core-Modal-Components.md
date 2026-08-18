# Core Modal Components

<cite>
**Referenced Files in This Document**
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the core modal components that power the popup system: a standardized modal header and a unified scrim overlay. It covers geometry, icon/title/close behavior, z-index and touch handling for dismiss actions, background dimming, consistent styling, animation transitions, memory optimization techniques, and how popups compose these building blocks into reusable templates.

## Project Structure
The modal foundation is implemented as two reusable includes plus shared tokens and styles:
- Header template: Tab5/ui_components/modal_header.yaml
- Scrim template: Tab5/ui_components/modal_scrim.yaml
- Geometry tokens: Tab5/tab5-ui-tokens.yaml
- Visual styles: Tab5/tab5-styles.yaml
- Example popups composing the templates: climate_popup.yaml, light_popup.yaml, calendar_popup.yaml
- Decision record: docs/decisions/0009-modal-shell-header.md
- Animation helpers (C++): Tab5/tab5_custom.cpp

```mermaid
graph TB
A["modal_header.yaml"] --> C["Popups<br/>climate_popup.yaml / light_popup.yaml / calendar_popup.yaml"]
B["modal_scrim.yaml"] --> C
D["tab5-ui-tokens.yaml"] --> C
E["tab5-styles.yaml"] --> C
F["tab5_custom.cpp"] --> C
```

**Diagram sources**
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)

**Section sources**
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [0009-modal-shell-header.md:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L1-L20)

## Core Components
- Modal header: A full-width, compact title bar with left-aligned icon and title, and a right-aligned close button. Vertical alignment is handled by LVGL to prevent drift across popups.
- Modal scrim: A full-screen overlay button that dims the background and closes the popup on tap. Opacity is parameterized per use case.

Key behaviors:
- Standardized geometry via tokens ensures all popups share the same header height and body start offset.
- Consistent visual style via glassmorphism tokens and predefined LVGL styles.
- Unified dismissal flow through a lambda contract passed to both header and scrim.

**Section sources**
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)
- [tab5-styles.yaml:388-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L388-L435)

## Architecture Overview
Popups are built by including the header and scrim templates and placing content below the header at a token-defined y-offset. The scrim sits behind the popup card but above the main screen, providing a dismiss surface. Dismissal triggers an animation sequence that fades out both scrim and card before hiding them.

```mermaid
sequenceDiagram
participant U as "User"
participant S as "Scrim Button"
participant H as "Header Close Button"
participant P as "Popup Card"
participant A as "Animation Helpers<br/>tab5_custom.cpp"
U->>S : Tap scrim
S-->>A : Execute close_lambda
A->>P : animate_popup_close(card, scrim)
A-->>U : Fade out + hide
U->>H : Tap close
H-->>A : Execute close_lambda
A->>P : animate_popup_close(card, scrim)
A-->>U : Fade out + hide
```

**Diagram sources**
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)

## Detailed Component Analysis

### Modal Header
Responsibilities:
- Provides a compact, full-width header bar with fixed height defined by tokens.
- Displays an icon (MDI glyph), a title label, and a close button aligned using LVGL’s relative positioning to avoid manual y offsets.
- Accepts variables for icon, icon color, title text, title label id, close button id, and a close lambda.

Geometry:
- Container width is 100% and height equals the token for header height.
- Body starts at a token-defined y value that accounts for header height plus breathing space.

Interaction:
- Close button executes a provided lambda on short click, enabling consistent dismissal logic across popups.

Styling:
- Uses transparent container style and consistent fonts/colors from shared tokens/styles.

Composition example:
- Popups include the header and pass required variables; sibling header options (e.g., calendar navigation) align to the header’s row.

**Section sources**
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [tab5-ui-tokens.yaml:17-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L17-L22)
- [calendar_popup.yaml:43-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L43-L44)

### Modal Scrim Overlay
Responsibilities:
- Full-screen overlay button that dims the background and handles dismiss via a single tap.
- Opacity is parameterized to support top-level popups and stacked sub-popups.

Z-index and layering:
- Scrim is placed first within the popup object so it renders behind the popup card but above the main screen.
- Sub-popups can stack additional scims with lower opacity to maintain visibility hierarchy.

Touch event handling:
- Short click invokes the provided close lambda, which calls the centralized animation helper to close the popup(s).

Background dimming:
- Uses a dedicated scrim color token and configurable opacity to achieve consistent dimming.

**Section sources**
- [modal_scrim.yaml:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L16)
- [climate_popup.yaml:34-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L34-L34)
- [calendar_popup.yaml:191-201](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L191-L201)
- [tab5-styles.yaml:82-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L82-L83)

### Composition Patterns in Popups
All popups follow the same composition pattern:
- Include the scrim with appropriate opacity and close lambda.
- Include the header with icon, title, and close lambda.
- Place content starting at the token-defined body y offset.

Examples:
- Climate popup: uses top-level scrim (higher opacity) and header; content begins at token body y.
- Light popup: identical pattern with different icon/title and content.
- Calendar popup: uses top-level scrim and header; also demonstrates a nested sub-popup with a secondary scrim of lower opacity.

**Section sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [calendar_popup.yaml:191-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L191-L211)

### Styling and Tokens
- Geometry tokens centralize popup dimensions and spacing, ensuring consistency and easy resizing.
- Styles define glassmorphism surfaces, borders, and shadows used by modals and cards.
- Colors are tokenized to avoid hard-coded values and to keep theme changes simple.

Key tokens and styles:
- Popup card size and body start offsets.
- Glass-style definitions for modal cards and inner cards.
- Scrim color token for consistent dimming.

**Section sources**
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)
- [tab5-styles.yaml:388-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L388-L435)
- [tab5-styles.yaml:82-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L82-L83)

### Animation Transitions and Memory Optimization
- Opening/closing animations are centralized in C++ helpers that fade scrim and card with ease curves and then hide them when done.
- Animations cancel any in-flight animations to avoid race conditions during rapid interactions.
- Hidden state is set after animations complete to free resources and prevent accidental rendering.

Flow of closing:
- User taps scrim or header close.
- Lambda calls the animation helper with both card and scrim references.
- Helper animates opacity to transparent and hides objects upon completion.

```mermaid
flowchart TD
Start(["Close Trigger"]) --> CallAnim["Call animate_popup_close(card, scrim)"]
CallAnim --> AnimateScrim["Fade scrim COVER -> TRANSPARENT"]
CallAnim --> AnimateCard["Fade card COVER -> TRANSPARENT"]
AnimateScrim --> HideScrim["On ready: set hidden"]
AnimateCard --> HideCard["On ready: set hidden"]
HideScrim --> End(["Done"])
HideCard --> End
```

**Diagram sources**
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)

**Section sources**
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)

## Dependency Analysis
The modal system has clear boundaries and minimal coupling:
- Popups depend only on the header and scrim templates and shared tokens/styles.
- Dismissal logic is decoupled via a lambda contract, allowing each popup to specify its own close behavior while reusing the same UI primitives.
- Animation helpers are independent C++ utilities invoked by the lambda.

```mermaid
graph LR
T["tab5-ui-tokens.yaml"] --> H["modal_header.yaml"]
T --> S["modal_scrim.yaml"]
ST["tab5-styles.yaml"] --> H
ST --> S
H --> P1["climate_popup.yaml"]
H --> P2["light_popup.yaml"]
H --> P3["calendar_popup.yaml"]
S --> P1
S --> P2
S --> P3
P1 --> A["tab5_custom.cpp"]
P2 --> A
P3 --> A
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)
- [tab5-styles.yaml:388-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L388-L435)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)

**Section sources**
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)
- [tab5-styles.yaml:388-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L388-L435)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)

## Performance Considerations
- Centralized animations reduce duplication and ensure consistent timing and easing across popups.
- Using a single scrim template avoids redundant overlays and simplifies z-order management.
- Token-driven geometry minimizes layout recalculations and prevents drift caused by per-popup offsets.
- Glassmorphism styles rely on pre-defined tokens and gradients to balance visual depth with rendering efficiency on embedded displays.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Title misalignment: Ensure you do not override header vertical alignment manually; rely on LVGL alignment and token-based body y.
- Scrim not dismissing: Verify the close lambda is correctly passed to both header and scrim and that it calls the animation helper with the correct card reference.
- Stacked popups overlapping: Use the scrim opacity variable appropriately—higher for top-level popups and lower for nested sub-popups to preserve context.
- Inconsistent popup sizes: Adjust modal_card_w/h and modal_body_y in the tokens file rather than editing individual popups.

**Section sources**
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [modal_scrim.yaml:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L16)
- [calendar_popup.yaml:191-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L191-L211)
- [tab5-ui-tokens.yaml:13-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L26)

## Conclusion
The modal system is built around two highly reusable components—a standardized header and a unified scrim—that enforce consistent geometry, styling, and interaction patterns across all popups. By centralizing animation and dismissal logic and driving layout with tokens, the system achieves maintainability, performance, and visual coherence. Composing popups with these building blocks yields predictable, accessible interfaces with minimal duplication.

[No sources needed since this section summarizes without analyzing specific files]