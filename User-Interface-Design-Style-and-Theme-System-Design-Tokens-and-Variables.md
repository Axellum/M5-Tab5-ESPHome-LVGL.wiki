# Design Tokens and Variables

<cite>
**Referenced Files in This Document**
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [tv_remote_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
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
This document explains the Tab5 design token system that centralizes geometric properties for consistent, responsive UI across all popups. The single source of truth is tab5-ui-tokens.yaml, which defines modal dimensions, header height, body start offsets, calendar grid placement, and assistant response positioning. These tokens are consumed by every popup to ensure uniform layout, prevent conflicts, and make global adjustments safe and predictable.

The substitution-based architecture means changing a token value once propagates consistently through all 9 popups. Where ESPHome cannot compute expressions at runtime, derived values (like assist_resp_y) are maintained manually with documented relationships to avoid overlap or misalignment.

## Project Structure
At the heart of the system:
- tab5-ui-tokens.yaml declares geometry substitutions used throughout the UI.
- modal_header.yaml and modal_scrim.yaml provide shared chrome components that consume these tokens.
- Each popup includes the shared header and scrim and uses tokens for card size, body y-offset, bottom bar offset, and feature-specific offsets.

```mermaid
graph TB
subgraph "Tokens"
T["tab5-ui-tokens.yaml"]
end
subgraph "Shared Chrome"
H["modal_header.yaml"]
S["modal_scrim.yaml"]
end
subgraph "Popups"
C["calendar_popup.yaml"]
A["assistant_popup.yaml"]
L["light_popup.yaml"]
CL["climate_popup.yaml"]
P["pots_popup.yaml"]
TV["tv_remote_popup.yaml"]
end
T --> H
T --> S
T --> C
T --> A
T --> L
T --> CL
T --> P
T --> TV
H --> C
H --> A
H --> L
H --> CL
H --> P
H --> TV
S --> C
S --> A
S --> L
S --> CL
S --> P
S --> TV
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [light_popup.yaml:29-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L29-L41)
- [climate_popup.yaml:34-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L34-L46)
- [pots_popup.yaml:26-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L38)
- [tv_remote_popup.yaml:30-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L30-L42)

**Section sources**
- [tab5-ui-tokens.yaml:1-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L1-L32)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

## Core Components
- Geometry tokens (substitutions):
  - Modal card width and height define the standard popup window size.
  - Header height defines the compact title bar; body starts below it plus intentional breathing space.
  - Bottom offset anchors action bars and legends consistently at the card’s bottom.
  - Calendar grid start position aligns the first row under the day headers.
  - Assistant response vertical offset positions the answer panel beneath the request panel.

- Shared chrome:
  - Header component enforces consistent icon/title/close layout and consumes header height token.
  - Scrim provides full-screen overlay with configurable opacity and close behavior.

- Popups:
  - All popups include the header and scrim and use tokens for card sizing and body offsets.
  - Feature-specific offsets (e.g., calendar grid, assistant response) derive from base tokens and documented spacing rules.

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

## Architecture Overview
The substitution-based architecture ensures a single point of control for geometry:
- Changing modal_card_w or modal_card_h resizes every popup uniformly.
- Changing modal_hdr_h and modal_body_y shifts the content area consistently across all popups.
- Derived offsets like cal_grid_y and assist_resp_y maintain alignment relative to the header and internal spacing rules.

```mermaid
sequenceDiagram
participant User as "User"
participant Popup as "Popup (e.g., calendar)"
participant Header as "modal_header.yaml"
participant Scrim as "modal_scrim.yaml"
participant Tokens as "tab5-ui-tokens.yaml"
User->>Popup : Open popup
Popup->>Tokens : Read modal_card_w/h, modal_hdr_h, modal_body_y
Popup->>Header : Include header with ${modal_hdr_h}
Popup->>Scrim : Include scrim with configured opacity
Popup->>Popup : Place body at ${modal_body_y}
Popup->>Popup : Place features using derived offsets (e.g., ${cal_grid_y}, ${assist_resp_y})
Popup-->>User : Rendered popup with consistent geometry
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)

## Detailed Component Analysis

### Token Definitions and Relationships
- Modal card dimensions:
  - Width and height define the popup frame, leaving margins against the screen edges.
- Header and body:
  - Header height sets the title bar size.
  - Body start y is set to place content below the header plus intentional breathing space.
- Calendar grid:
  - First row y is positioned under the day headers, maintaining consistent row spacing.
- Assistant response:
  - Vertical offset places the response panel below the request panel with required breathing space.

Mathematical relationships:
- Body start equals header height plus defined breathing gap.
- Calendar grid start equals body start plus header row height.
- Assistant response start equals request panel top plus its height plus breathing gap.

These relationships are documented in comments and enforced by explicit token values. Because ESPHome does not perform arithmetic at runtime, derived values are maintained manually to preserve alignment.

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

### Shared Header and Scrim
- Header:
  - Full-width container with fixed height consuming the header token.
  - Uses LVGL alignment to keep icon/title/close aligned without per-popup drift.
- Scrim:
  - Full-screen overlay with configurable opacity.
  - Close behavior passed via variable to each popup.

```mermaid
flowchart TD
Start(["Include Header"]) --> SetHeight["Set height to header token"]
SetHeight --> AlignElements["Align icon/title/close with LVGL"]
AlignElements --> End(["Consistent Title Bar"])
Start2(["Include Scrim"]) --> SetOpacity["Set scrim opacity"]
SetOpacity --> BindClose["Bind close lambda"]
BindClose --> End2(["Full-screen Overlay"])
```

**Diagram sources**
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

### Calendar Popup Layout
- Card uses standard modal dimensions.
- Header included with shared chrome.
- Day headers placed at body start.
- Grid rows begin at the calendar grid token, ensuring consistent cell alignment.

```mermaid
flowchart TD
Open(["Open Calendar Popup"]) --> UseCard["Use modal card dimensions"]
UseCard --> IncludeHeader["Include shared header"]
IncludeHeader --> PlaceDayHeaders["Place day headers at body start"]
PlaceDayHeaders --> PlaceGrid["Place grid starting at calendar grid token"]
PlaceGrid --> RenderCells["Render 7x6 cells with consistent spacing"]
RenderCells --> Done(["Calendar rendered consistently"])
```

**Diagram sources**
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [calendar_popup.yaml:104-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L120)

**Section sources**
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [calendar_popup.yaml:104-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L120)

### Assistant Popup Layout
- Card uses standard modal dimensions.
- Header included with shared chrome.
- Settings column starts at body start.
- Request panel placed at body start.
- Response panel placed at assistant response token to avoid overlap with request panel.

```mermaid
flowchart TD
Open(["Open Assistant Popup"]) --> UseCard["Use modal card dimensions"]
UseCard --> IncludeHeader["Include shared header"]
IncludeHeader --> PlaceSettings["Place settings column at body start"]
PlaceSettings --> PlaceRequest["Place request panel at body start"]
PlaceRequest --> PlaceResponse["Place response panel at assistant response token"]
PlaceResponse --> ActionBar["Place action bar at bottom token"]
ActionBar --> Done(["Assistant popup rendered without overlap"])
```

**Diagram sources**
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [assistant_popup.yaml:42-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L42-L47)
- [assistant_popup.yaml:235-240](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L235-L240)
- [assistant_popup.yaml:257-263](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L257-L263)
- [assistant_popup.yaml:305-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L305-L310)

**Section sources**
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [assistant_popup.yaml:42-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L42-L47)
- [assistant_popup.yaml:235-240](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L235-L240)
- [assistant_popup.yaml:257-263](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L257-L263)
- [assistant_popup.yaml:305-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L305-L310)

### Other Popups Using Tokens
- Light popup:
  - Uses standard card dimensions and header; body panels start at body token.
- Climate popup:
  - Uses standard card dimensions and header; three glass cards start at body token.
- Pots popup:
  - Uses standard card dimensions and header; detail cards laid out within the card.
- TV remote popup:
  - Uses standard card dimensions and header; main grid starts at body token; app shortcuts anchored at bottom token.

**Section sources**
- [light_popup.yaml:29-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L29-L41)
- [climate_popup.yaml:34-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L34-L46)
- [pots_popup.yaml:26-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L38)
- [tv_remote_popup.yaml:30-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L30-L42)

## Dependency Analysis
Token usage pattern across popups:
- All popups depend on modal_card_w and modal_card_h for window size.
- All popups depend on modal_hdr_h and modal_body_y for header and content placement.
- Feature-specific popups depend on additional tokens:
  - Calendar depends on cal_grid_y for grid alignment.
  - Assistant depends on assist_resp_y for response panel placement.
  - Many popups depend on modal_bottom_y for bottom-aligned action bars or legends.

```mermaid
graph LR
Tokens["tab5-ui-tokens.yaml"] --> ModalSize["modal_card_w / modal_card_h"]
Tokens --> HeaderBody["modal_hdr_h / modal_body_y"]
Tokens --> Bottom["modal_bottom_y"]
Tokens --> CalGrid["cal_grid_y"]
Tokens --> AssistY["assist_resp_y"]
ModalSize --> Popups["All Popups"]
HeaderBody --> Popups
Bottom --> Popups
CalGrid --> Calendar["calendar_popup.yaml"]
AssistY --> Assistant["assistant_popup.yaml"]
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)

## Performance Considerations
- Centralized tokens reduce redundant calculations and layout inconsistencies, improving rendering stability.
- Shared header and scrim minimize duplication and ensure consistent visual performance across popups.
- Avoiding inline scrim overrides prevents conflicting overlays and maintains expected dimming behavior.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Overlapping panels:
  - If the assistant response overlaps the request panel, verify assist_resp_y matches the documented relationship to the request panel height and breathing space.
- Misaligned calendar grid:
  - Ensure cal_grid_y accounts for the day header height and remains consistent with body start.
- Inconsistent popup sizes:
  - Confirm all popups include the shared header and use modal_card_w/h instead of hard-coded sizes.
- Scrim opacity mismatches:
  - Use modal_scrim.yaml with appropriate scrim_opa per popup context (top-level vs stacked).

Safe modification workflow:
- Change modal_card_w/h to adjust overall popup size; verify content fits within new dimensions.
- Change modal_hdr_h only if you also update modal_body_y to maintain intended breathing space.
- Update cal_grid_y when day header height changes; recalculate based on body start plus header row height.
- Update assist_resp_y when request panel height or breathing space changes; recalculate to avoid overlap.

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [calendar_popup.yaml:104-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L120)
- [assistant_popup.yaml:235-263](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L235-L263)

## Conclusion
The Tab5 design token system centralizes geometry to ensure consistent, responsive layouts across all popups. By defining modal dimensions, header height, body offsets, and feature-specific placements in one place, the system enables safe, cascading changes that maintain alignment and prevent conflicts. The substitution-based approach, combined with shared header and scrim components, provides a robust foundation for evolving the interface while preserving visual coherence.

[No sources needed since this section summarizes without analyzing specific files]