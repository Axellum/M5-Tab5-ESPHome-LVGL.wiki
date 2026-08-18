# Responsive Layout and Spacing

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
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
This document explains the responsive layout system designed for the 1280×720 display, focusing on how spacing, modals, grids, touch targets, and visual hierarchy are consistently applied across the interface. It provides practical guidance for creating new responsive layouts that align with existing patterns and considers performance constraints on embedded hardware.

## Project Structure
The UI is built with LVGL and organized into:
- Global styles and tokens (colors, fonts, modal geometry)
- A single main page with layered widgets and overlays
- Reusable UI components (modals, headers, grid cells, forecast cards)
- Documentation describing design decisions and behavior

```mermaid
graph TB
A["tab5-lvgl.yaml<br/>Main page & layers"] --> B["tab5-styles.yaml<br/>Styles & colors"]
A --> C["tab5-ui-tokens.yaml<br/>Modal & grid tokens"]
A --> D["ui_components/*.yaml<br/>Reusable parts"]
D --> E["modal_scrim.yaml<br/>Scrim overlay"]
D --> F["modal_header.yaml<br/>Header bar"]
D --> G["calendar_popup.yaml<br/>Calendar grid"]
D --> H["forecast_daily.yaml / forecast_hourly.yaml<br/>Forecast rows"]
D --> I["climate_popup.yaml<br/>Climate controls"]
B --> J["fonts & glassmorphism styles"]
C --> K["modal_card_w/h, hdr_h, body_y, cal_grid_y"]
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [calendar_popup.yaml:1-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L1-L229)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [ui_design.md:7-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L7-L53)
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)

## Core Components
- Modal geometry tokens define a consistent 15px edge margin around the screen for near-fullscreen popups.
- Glassmorphism style set provides reusable card, modal, and button visuals.
- Header and scrim components standardize popup chrome and background dimming.
- Forecast and calendar grids use fixed cell sizes and spacing to maintain alignment and readability.
- Touch targets are sized for comfortable finger interaction and layered invisibly over content where needed.

Key token values:
- Modal card size and margins: width 1250, height 690, leaving 15px edges on a 1280×720 screen.
- Header height and body start offset ensure breathing space between title and content.
- Calendar grid row spacing and column widths produce a stable 7-column layout.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [calendar_popup.yaml:104-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L155)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)

## Architecture Overview
The layout architecture centers on a single main page with layered regions and overlays:
- Home area always visible (clock, sensors, quick actions).
- Central rotating panel (alerts, rain, planning, info).
- Bottom region toggles between weather forecast and switch cards.
- Popups and overlays use a shared modal frame with consistent margins and header.

```mermaid
sequenceDiagram
participant User as "User"
participant Page as "page_main"
participant Popup as "Modal Card"
participant Scrim as "Scrim Overlay"
participant Header as "Modal Header"
User->>Page : Tap action or long press
Page->>Popup : Open modal (width 1250, height 690)
Page->>Scrim : Show full-screen dim layer
Popup->>Header : Include header bar (height 52)
Popup->>Popup : Content starts at y=72 (header + 20px gap)
User->>Scrim : Tap scrim to close
Scrim-->>Popup : Close animation
```

**Diagram sources**
- [tab5-lvgl.yaml:14-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L14-L674)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

## Detailed Component Analysis

### Modal System and 15px Edge Margins
- All near-fullscreen popups use a centered card sized to leave 15px margins on all sides of the 1280×720 screen.
- The header bar has a compact height; content begins below it with a 20px breathing gap.
- A single scrim component provides consistent dimming and tap-to-close behavior.

```mermaid
flowchart TD
Start(["Open Popup"]) --> Size["Set card width=1250, height=690"]
Size --> Margin{"Screen 1280x720"}
Margin --> |Centered| Edges["Leaves 15px margins left/right/top/bottom"]
Edges --> Header["Include header bar (height 52)"]
Header --> BodyY["Content starts at y=72 (header + 20px gap)"]
BodyY --> Scrim["Show scrim overlay (tap closes)"]
Scrim --> End(["Popup Active"])
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [calendar_popup.yaml:34-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L34-L44)
- [climate_popup.yaml:36-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L36-L46)

### Calendar Grid Layout
- The monthly calendar uses a 7-column grid with fixed cell dimensions and consistent vertical spacing.
- Column positions and row spacing create predictable alignment for day numbers, work hours, and event dots.
- Each cell includes an invisible button covering the full cell area for reliable touch interaction.

```mermaid
flowchart TD
Init(["Render Month"]) --> ColX["Columns at x = 25 + c*172"]
ColX --> RowY["Rows at y = 102 + r*90"]
RowY --> Cell["Cell size: width 168, height 86"]
Cell --> Touch["Invisible button covers entire cell"]
Touch --> Detail["Tap opens day detail sub-popup"]
```

**Diagram sources**
- [calendar_popup.yaml:104-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L155)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)

**Section sources**
- [calendar_popup.yaml:104-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L155)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)

### Forecast Grids (Daily and Hourly)
- Daily and hourly forecasts share a bottom region with five cards per window.
- Cards are positioned with fixed horizontal offsets and consistent heights to maintain alignment during swipe navigation.
- Each card contains weather icons and an invisible action button overlaid for quick actions without disrupting visual data.

```mermaid
graph LR
L["layer_forecast_daily<br/>y=430, h=290"] --> C1["Card 0 x=25"]
L --> C2["Card 1 x=275"]
L --> C3["Card 2 x=525"]
L --> C4["Card 3 x=775"]
L --> C5["Card 4 x=1025"]
H["layer_forecast_hourly<br/>y=430, h=290"] --> HC1["Hour card x=25"]
H --> HC2["Hour card x=275"]
H --> HC3["Hour card x=525"]
H --> HC4["Hour card x=775"]
H --> HC5["Hour card x=1025"]
```

**Diagram sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)

### Climate Popup Controls
- The climate popup uses three glass cards: Mode, Temperature, Options.
- The temperature arc spans a defined range with large central target text and +/- buttons sized for easy tapping.
- Buttons and arcs follow consistent padding and radius rules for visual harmony.

```mermaid
classDiagram
class ClimatePopup {
+ModeCard
+TemperatureCard
+OptionsCard
+ArcThermostat
+ButtonsMinusPlus
}
class GlassCard {
+bg_gradient
+border_opa
+radius
}
ClimatePopup --> GlassCard : "uses"
```

**Diagram sources**
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)

**Section sources**
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)

### Touch Targets and Visual Hierarchy
- Invisible buttons cover interactive areas (e.g., calendar cells, forecast icons) to ensure reliable touch response while preserving visual clarity.
- Button sizes and radii follow consistent patterns; pressed states reduce opacity for feedback.
- Spacing between elements creates clear visual hierarchy: headers, titles, content, legends.

Examples:
- Calendar cell touch area matches cell dimensions.
- Forecast cards include invisible action buttons over icon areas.
- Modal headers provide a dedicated close button with adequate size.

**Section sources**
- [cal_day_cell.yaml:35-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L35-L45)
- [forecast_daily.yaml:48-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L48-L61)
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)

## Dependency Analysis
- tab5-lvgl.yaml composes pages and includes UI components.
- tab5-styles.yaml defines global styles referenced by components.
- tab5-ui-tokens.yaml centralizes modal and grid geometry substitutions used by multiple components.
- Components depend on shared styles and tokens to maintain consistency.

```mermaid
graph TB
Styles["tab5-styles.yaml"] --> Components["ui_components/*.yaml"]
Tokens["tab5-ui-tokens.yaml"] --> Components
Main["tab5-lvgl.yaml"] --> Components
Components --> Pages["page_main & overlays"]
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Performance Considerations
- Use global style objects instead of inline styles to reduce memory allocations and improve rendering efficiency.
- Avoid rounded corners on transparent containers to prevent unnecessary clipping computations.
- Minimize padding on structural containers to reduce collision detection overhead.
- Invalidate only changed widgets rather than full-screen repaints to maintain smooth performance on embedded hardware.

Guidance:
- Prefer shared styles for repeated elements (cards, buttons, modals).
- Keep transparent containers free of radius when not visually required.
- Update specific labels or bars instead of invalidating the entire screen.

**Section sources**
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)

## Troubleshooting Guide
Common issues and resolutions:
- Modal content overlaps header: Ensure content starts at y=72 (header height plus 20px gap).
- Calendar misalignment: Verify column x positions and row y positions match the grid tokens.
- Touch not registering: Confirm invisible buttons cover intended areas and have correct dimensions.
- Inconsistent styling: Use global styles from tab5-styles.yaml rather than inline properties.

Checklist:
- Validate modal_card_w/h and modal_body_y usage in new popups.
- Check that modal_header is included and variables are passed correctly.
- Ensure scrim_opa is set appropriately for nested popups.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [calendar_popup.yaml:104-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L155)

## Conclusion
The responsive layout system for the 1280×720 display relies on centralized tokens, reusable styles, and consistent spacing to deliver a cohesive user experience. Modals maintain 15px edge margins, grids use fixed cell sizes and spacing, and touch targets are sized for reliable interaction. Following these patterns ensures visual consistency, usability, and performance on embedded hardware.

## Appendices

### Guidelines for Creating New Responsive Layouts
- Define geometry using tokens in tab5-ui-tokens.yaml (modal sizes, header height, grid offsets).
- Apply global styles from tab5-styles.yaml for backgrounds, borders, and radii.
- Use modal_header.yaml and modal_scrim.yaml for consistent popup chrome and background.
- Maintain consistent spacing: header height plus 20px gap before content; fixed gaps between grid rows/columns.
- Add invisible buttons over interactive areas to ensure touch responsiveness without altering visuals.
- Test on the actual 1280×720 display to verify margins, alignment, and touch accuracy.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)