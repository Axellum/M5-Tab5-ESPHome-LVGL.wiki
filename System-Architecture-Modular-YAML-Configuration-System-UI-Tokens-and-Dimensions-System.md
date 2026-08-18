# UI Tokens and Dimensions System

<cite>
**Referenced Files in This Document**
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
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
10. Appendices

## Introduction
This document explains the UI tokens and dimensions system that centralizes all dimensional constants, spacing values, font sizes, and layout parameters used throughout the LVGL interface. The core token set is defined in a single package file and consumed by UI components via ESPHome substitutions. This approach ensures consistent visual measurements across screens and components, simplifies responsive adjustments, and reduces drift caused by ad-hoc pixel values scattered across the codebase.

The system focuses on:
- Centralized geometry tokens for modal windows, headers, grids, and bottom bars
- Consistent usage patterns across popups and pages
- Clear naming conventions to make tokens self-describing
- A design that supports responsive changes through a single source of truth

## Project Structure
At a high level, the UI tokens are defined once and referenced widely:
- Token definitions live in a dedicated YAML package
- UI components include shared templates (header, scrim) and reference tokens directly
- Styles and fonts are centralized separately but work together with tokens to produce a cohesive look-and-feel
- The main LVGL page includes component files and orchestrates layout behavior

```mermaid
graph TB
subgraph "Tokens"
T["tab5-ui-tokens.yaml"]
end
subgraph "Styles & Fonts"
S["tab5-styles.yaml"]
end
subgraph "UI Components"
MH["modal_header.yaml"]
MS["modal_scrim.yaml"]
CP["calendar_popup.yaml"]
AP["assistant_popup.yaml"]
CLP["climate_popup.yaml"]
CS["console_sys.yaml"]
end
subgraph "Main Layout"
LV["tab5-lvgl.yaml"]
end
T --> MH
T --> CP
T --> AP
T --> CLP
T --> CS
S --> MH
S --> MS
S --> CP
S --> AP
S --> CLP
S --> CS
LV --> MH
LV --> CP
LV --> AP
LV --> CLP
LV --> CS
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [modal_scrim.yaml:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L16)
- [calendar_popup.yaml:34-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L34-L44)
- [assistant_popup.yaml:27-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L27-L46)
- [climate_popup.yaml:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L36-L52)
- [console_sys.yaml:45-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L45-L59)
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)

## Core Components
The token system defines a small, focused set of geometric substitutions that drive consistent layout across modals and related components:

- Modal card dimensions: width and height for all popups
- Header height: compact title bar height
- Body start offset: where content begins below the header
- Bottom alignment: standard offset for action bars or legends at the bottom
- Calendar grid start: first row position for calendar grids
- Assistant response offset: vertical placement for assistant response area

These tokens are consumed by:
- Shared header template
- All modal popups (calendar, climate, console, assistant, etc.)
- Grid-based layouts (calendar)
- Bottom-aligned elements (legends, action bars)

Naming conventions:
- Prefix indicates scope: modal_ for window chrome, cal_ for calendar-specific, assist_ for assistant-specific
- Suffix indicates purpose: _w/_h for dimensions, _y for vertical offsets, _bottom_y for bottom alignment
- Values are quoted strings to ensure safe substitution in flow mappings

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

## Architecture Overview
The architecture uses a single source of truth for geometry, combined with shared templates for chrome and styles for visuals.

```mermaid
sequenceDiagram
participant User as "User"
participant Page as "tab5-lvgl.yaml"
participant Popup as "Popup (e.g., calendar)"
participant Header as "modal_header.yaml"
participant Scrim as "modal_scrim.yaml"
participant Tokens as "tab5-ui-tokens.yaml"
User->>Page : Open popup
Page->>Popup : Include popup definition
Popup->>Tokens : Read modal_card_w/h, modal_body_y, etc.
Popup->>Header : Include shared header using ${modal_hdr_h}
Popup->>Scrim : Include shared scrim with opacity var
Popup->>Popup : Render body starting at ${modal_body_y}
Popup-->>User : Display consistent modal UI
```

**Diagram sources**
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)
- [calendar_popup.yaml:34-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L34-L44)
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)

## Detailed Component Analysis

### Modal Chrome and Header
The shared header template enforces consistent positioning and sizing:
- Full-width container with fixed height from tokens
- Vertical alignment handled by LVGL to prevent drift
- Close button aligned to the right with consistent sizing
- Content starts at a token-defined offset below the header

```mermaid
flowchart TD
Start(["Include modal_header"]) --> Height["Set height = ${modal_hdr_h}"]
Height --> Align["Align icon/title/close vertically"]
Align --> BodyStart["Body starts at ${modal_body_y}"]
BodyStart --> End(["Consistent header across popups"])
```

**Diagram sources**
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [tab5-ui-tokens.yaml:17-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L17-L22)

**Section sources**
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [tab5-ui-tokens.yaml:17-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L17-L22)

### Calendar Popup Grid
The calendar popup demonstrates how tokens coordinate complex layouts:
- Modal card uses token-defined width and height
- Header included via shared template
- Day labels positioned at token-defined body start
- Grid rows use a token-derived starting Y for the first row
- Legend aligned to bottom using token-defined offset

```mermaid
flowchart TD
Card["Modal card ${modal_card_w}x${modal_card_h}"] --> Header["Include header (${modal_hdr_h})"]
Header --> BodyY["Content starts at ${modal_body_y}"]
BodyY --> DayLabels["Day labels at ${modal_body_y}"]
DayLabels --> GridY["Grid first row at ${cal_grid_y}"]
GridY --> Rows["Subsequent rows at fixed intervals"]
Rows --> Legend["Legend at ${modal_bottom_y}"]
```

**Diagram sources**
- [calendar_popup.yaml:34-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L34-L44)
- [calendar_popup.yaml:104-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L111)
- [calendar_popup.yaml:114-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L114-L155)
- [calendar_popup.yaml:157-169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L157-L169)
- [tab5-ui-tokens.yaml:24-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L24-L26)

**Section sources**
- [calendar_popup.yaml:34-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L34-L44)
- [calendar_popup.yaml:104-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L111)
- [calendar_popup.yaml:114-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L114-L155)
- [calendar_popup.yaml:157-169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L157-L169)
- [tab5-ui-tokens.yaml:24-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L24-L26)

### Assistant Popup
The assistant popup shows how tokens support multi-panel layouts:
- Uses standard modal dimensions
- Settings panel starts at token-defined body offset
- Response area uses a token-derived vertical position
- Action bar aligns to bottom using token-defined offset

```mermaid
flowchart TD
Modal["Standard modal ${modal_card_w}x${modal_card_h}"] --> Header["Shared header"]
Header --> Settings["Settings panel at ${modal_body_y}"]
Settings --> Response["Response area at ${assist_resp_y}"]
Response --> Actions["Action bar at ${modal_bottom_y}"]
```

**Diagram sources**
- [assistant_popup.yaml:27-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L27-L46)
- [assistant_popup.yaml:225-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L225-L295)
- [tab5-ui-tokens.yaml:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L27-L32)

**Section sources**
- [assistant_popup.yaml:27-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L27-L46)
- [assistant_popup.yaml:225-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L225-L295)
- [tab5-ui-tokens.yaml:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L27-L32)

### Climate Popup
The climate popup illustrates consistent panel alignment:
- Standard modal dimensions
- Multiple glass cards aligned at token-defined body offset
- Consistent spacing between panels and elements

**Section sources**
- [climate_popup.yaml:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L36-L52)
- [climate_popup.yaml:100-107](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L100-L107)
- [tab5-ui-tokens.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L22)

### Console Sys Popup
The console popup follows the same pattern:
- Standard modal dimensions
- Content aligned to token-defined offsets
- Consistent header and body structure

**Section sources**
- [console_sys.yaml:45-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L45-L59)
- [tab5-ui-tokens.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L22)

## Dependency Analysis
The token system creates clear dependencies:
- UI components depend on token definitions for layout
- Shared templates depend on both tokens and styles
- Main layout includes components that consume tokens
- Styles provide visual consistency while tokens handle geometry

```mermaid
graph LR
Tokens["tab5-ui-tokens.yaml"] --> Components["UI Components"]
Styles["tab5-styles.yaml"] --> Components
Components --> Main["tab5-lvgl.yaml"]
Templates["modal_header.yaml<br/>modal_scrim.yaml"] --> Components
Components --> Popups["Popups"]
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [modal_header.yaml:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L29)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)

## Performance Considerations
- Centralized tokens reduce memory usage by avoiding duplicate constant definitions
- Shared templates minimize code duplication and improve maintainability
- Consistent layout calculations enable predictable rendering performance
- Quoted token values ensure reliable substitution without parsing errors

## Troubleshooting Guide
Common issues and solutions:

1. **Misaligned content**: Ensure ${modal_body_y} matches ${modal_hdr_h} plus desired spacing
2. **Overlapping elements**: Verify that ${cal_grid_y} and other derived positions are correctly calculated
3. **Inconsistent popups**: Use shared templates instead of inline implementations
4. **Broken substitutions**: Always quote token references in flow mappings

Best practices:
- Never hardcode pixel values when tokens exist
- Update tokens in one place rather than multiple components
- Test changes across all affected popups
- Use shared templates for common UI patterns

**Section sources**
- [modal_header.yaml:6-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L6-L12)
- [tab5-ui-tokens.yaml:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L27-L32)
- [0009-modal-shell-header.md:18-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L18-L20)

## Conclusion
The UI tokens and dimensions system provides a robust foundation for consistent LVGL interface design. By centralizing geometric constants in a single location and enforcing their use through shared templates, the system ensures visual consistency across all screens and components. The token naming conventions make the system intuitive and maintainable, while the architecture supports responsive design changes through a single source of truth.

Key benefits:
- Single source of truth for layout dimensions
- Consistent visual appearance across all popups
- Easy maintenance and updates
- Reduced risk of layout drift
- Support for responsive design patterns

## Appendices

### Token Reference
- modal_card_w: Modal card width
- modal_card_h: Modal card height  
- modal_hdr_h: Header height
- modal_body_y: Body start offset
- modal_bottom_y: Bottom alignment offset
- cal_grid_y: Calendar grid start position
- assist_resp_y: Assistant response area offset

### Usage Examples
- Modal popups: calendar_popup.yaml, climate_popup.yaml, assistant_popup.yaml, console_sys.yaml
- Shared templates: modal_header.yaml, modal_scrim.yaml
- Main layout: tab5-lvgl.yaml

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [calendar_popup.yaml:34-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L34-L44)
- [climate_popup.yaml:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L36-L52)
- [assistant_popup.yaml:27-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L27-L46)
- [console_sys.yaml:45-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L45-L59)