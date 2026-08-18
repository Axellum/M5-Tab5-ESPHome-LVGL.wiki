# Style and Theme System

<cite>
**Referenced Files in This Document**
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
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
10. [Appendices](#appendices)

## Introduction
This document explains the global style system built on LVGL for the Tab5 project, optimized for ESP32-P4. The approach uses shared style objects instead of inline styles to reduce memory fragmentation and improve rendering efficiency. A token-based design system defines colors, spacing, typography, and visual properties, while a central styles file declares reusable LVGL styles that are attached by name across the interface. The glass card pattern is implemented via gradients, opacity, borders, and shadows to simulate frosted glass without hardware blur. Dynamic color coding supports status indication, and the layout targets 1280×720 resolution with responsive considerations. Guidelines for consistent themes, style inheritance, performance optimization, and accessibility (contrast ratios and touch target sizing) are included.

## Project Structure
The styling system spans three primary files:
- Token definitions for geometry and layout tokens
- Global style definitions for colors, fonts, and LVGL styles
- UI layout where styles are applied by ID

```mermaid
graph TB
Tokens["tab5-ui-tokens.yaml<br/>Geometry tokens"] --> Styles["tab5-styles.yaml<br/>Colors, Fonts, LVGL styles"]
Styles --> Layout["tab5-lvgl.yaml<br/>Pages, widgets, includes"]
Layout --> Components["ui_components/*.yaml<br/>Cards, popups, headers"]
Components --> ModalHeader["modal_header.yaml"]
Components --> ClimateCard["climate_card.yaml"]
Components --> ModalScrim["modal_scrim.yaml"]
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

## Core Components
- Token layer: Centralized geometric tokens for modal dimensions, header height, body offsets, calendar grid origin, and assistant response positioning. These ensure consistent popup geometry and prevent drift across components.
- Style layer: Global color palette, fonts, and LVGL style definitions implementing a “Dark Mode Slate” glassmorphism theme. Includes base panels, cards, buttons, modals, accent chips, and transparent containers.
- Layout layer: Declarative LVGL pages and widgets that reference styles by ID; no inline style properties used.

Key responsibilities:
- Memory efficiency: Shared style objects reduce PSRAM fragmentation compared to per-widget inline styles.
- Consistency: Single source of truth for colors, fonts, and visual patterns.
- Maintainability: Changing a token or style updates all references automatically.

**Section sources**
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [architecture.md:104-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L110)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)

## Architecture Overview
The system follows a layered architecture:
- Tokens define geometry and layout constraints.
- Styles define visual identity (colors, fonts, LVGL styles).
- Layout composes UI using tokens and styles.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Tokens as "tab5-ui-tokens.yaml"
participant Styles as "tab5-styles.yaml"
participant Layout as "tab5-lvgl.yaml"
participant Widget as "UI Component"
Dev->>Tokens : Define modal/card geometry tokens
Dev->>Styles : Define colors, fonts, LVGL styles
Layout->>Styles : Reference style IDs (e.g., style_meteo_card)
Layout->>Widget : Apply styles by name
Widget-->>Layout : Rendered with shared style object
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)
- [tab5-lvgl.yaml:59-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L329)

## Detailed Component Analysis

### Token-Based Design System
- Geometry tokens include modal card width/height, header height, body offset, bottom margin, calendar grid Y, and assistant response Y.
- These tokens are referenced throughout UI components to maintain consistent spacing and alignment.
- Changing a token updates all dependent components, ensuring consistency and reducing maintenance overhead.

```mermaid
flowchart TD
Start(["Token Definition"]) --> ModalW["modal_card_w/h"]
Start --> HeaderH["modal_hdr_h"]
Start --> BodyY["modal_body_y"]
Start --> BottomY["modal_bottom_y"]
Start --> CalGridY["cal_grid_y"]
Start --> AssistRespY["assist_resp_y"]
ModalW --> Popups["Popups use tokens"]
HeaderH --> Headers["Headers use tokens"]
BodyY --> Content["Content offset from header"]
BottomY --> Actions["Action bars aligned at bottom"]
CalGridY --> Calendar["Calendar grid starts at token Y"]
AssistRespY --> Assistant["Assistant response positioned below request"]
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)

### Global Style Declarations
- Colors: Semantic tokens for surfaces, text, accents, states (success, warning, error, info), console, and game-specific backgrounds.
- Fonts: Roboto variants and Material Design Icons with selective glyph sets for memory efficiency.
- LVGL styles: Reusable styles for panels, cards, buttons, modals, and accent chips.

Key styles:
- style_card: Full-frame panel with gradient and rim.
- style_meteo_card: Glass card for weather tiles with rounded corners.
- style_clim_btn: Glass button for climate controls.
- style_modal_card: Floating modal card with strong border and gradient.
- style_glass_card: Generic reusable glass card.
- style_pill_accent: Accent chip with rounded edges.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-styles.yaml:129-282](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L282)
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)

### Glass Card Design Pattern
The glass card pattern simulates frosted glass using:
- Semi-transparent backgrounds with vertical gradients (light top to dark bottom).
- Thin luminous borders to simulate glass edges.
- Soft shadows for depth and floating effect.
- Rounded corners for modern appearance.

Implementation examples:
- Weather cards use style_meteo_card with 58% opacity and 18px radius.
- Climate control buttons use style_clim_btn with similar glass effects.
- Modals use style_modal_card with stronger border and higher opacity.

```mermaid
classDiagram
class GlassCard {
+bg_color : color_glass_hi
+bg_grad_color : color_glass_lo
+bg_grad_dir : VER
+bg_opa : 58%-88%
+border_width : 1-2
+border_color : color_glass_rim
+border_opa : 35%-60%
+radius : 18-24
+shadow_width : 0
}
class MeteoCard {
<<inherits GlassCard>>
+radius : 18
+pad_all : 0
+scrollbar_mode : OFF
}
class ClimBtn {
<<inherits GlassCard>>
+radius : 18
+shadow_width : 0
+outline_width : 0
}
class ModalCard {
<<inherits GlassCard>>
+bg_main_stop : 20
+bg_grad_stop : 245
+bg_opa : 88%
+border_width : 2
+border_opa : 60%
+radius : 24
}
GlassCard <|-- MeteoCard
GlassCard <|-- ClimBtn
GlassCard <|-- ModalCard
```

**Diagram sources**
- [tab5-styles.yaml:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L339-L435)

**Section sources**
- [tab5-styles.yaml:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L339-L435)
- [climate_card.yaml:57-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L57-L64)

### Dynamic Color Coding for Status Indication
- Semantic colors support status indication: success (green), warning (amber), error (rose), info (sky).
- Temperature displays use dynamic colors based on thresholds (blue below 18°C, green 18–24°C, orange above 24°C).
- Calendar events use dynamic colors matching external sources (e.g., Google Calendar).
- Implementation leverages LVGL’s inline color tags in label text strings, parsed and rendered without additional code.

**Section sources**
- [tab5-styles.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L41-L53)
- [ui_design.md:56-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L56-L67)

### Responsive Layout Considerations for 1280×720 Resolution
- All layouts are designed for 1280×720 resolution with fixed pixel positions and sizes.
- Modal popups use token-based dimensions to ensure consistent sizing across different screens.
- Touch targets are sized appropriately for finger interaction (minimum 44×44px recommended, many buttons exceed this).
- Layout uses absolute positioning with careful spacing to avoid overlap and ensure readability.

**Section sources**
- [tab5-ui-tokens.yaml:14-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L14-L32)
- [tab5-lvgl.yaml:44-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L44-L329)

### Style Inheritance and Reusability
- Base glass card style provides common properties (gradient, border, opacity).
- Specialized styles inherit from base concepts through composition rather than direct inheritance.
- Transparent containers provide functional structure without visual impact.
- Accent chips provide reusable pill-shaped elements for status indicators.

**Section sources**
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)

## Dependency Analysis
The styling system has clear dependencies between layers:

```mermaid
graph LR
subgraph "Token Layer"
T1["modal_card_w/h"]
T2["modal_hdr_h"]
T3["modal_body_y"]
T4["cal_grid_y"]
end
subgraph "Style Layer"
S1["Color Palette"]
S2["Fonts"]
S3["LVGL Styles"]
end
subgraph "Layout Layer"
L1["Main Page"]
L2["Components"]
L3["Popups"]
end
T1 --> L2
T2 --> L3
T3 --> L3
T4 --> L2
S1 --> S3
S2 --> S3
S3 --> L1
S3 --> L2
S3 --> L3
```

**Diagram sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

## Performance Considerations
- **Memory Efficiency**: Shared style objects reduce PSRAM fragmentation. Moving from inline to global styles freed approximately 40 KB of PSRAM.
- **Rendering Optimization**: Avoid rounded corners on transparent objects to prevent unnecessary clipping mask calculations.
- **CPU Constraints**: Minimize padding on structural containers to reduce collision detection passes.
- **Selective Updates**: Invalidate only changed areas instead of full-screen redraws.
- **Font Optimization**: Use bpp: 1 for icons to reduce RAM footprint and CPU rendering cost.

**Section sources**
- [ui_design.md:47-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L47-L53)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)

## Troubleshooting Guide
Common issues and solutions:
- **Black screen after reboot**: Ensure display reset pin timing is correct with proper delays.
- **PNG crashes**: Use font glyphs instead of PNG images to avoid memory issues.
- **Connection problems**: Check ESPHome native API slot availability.
- **Text encoding issues**: Normalize UTF-8 strings from Home Assistant to prevent mojibake.
- **Style conflicts**: Verify that style IDs are correctly defined and referenced.

**Section sources**
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)
- [architecture.md:100-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L100-L101)

## Conclusion
The Tab5 styling system provides a robust, memory-efficient foundation for creating consistent visual themes on embedded devices. By using shared style objects, token-based geometry, and glassmorphism techniques, the system achieves both aesthetic appeal and performance optimization. The modular architecture allows for easy maintenance and extension while ensuring compatibility with ESP32-P4 constraints.

## Appendices

### Accessibility Guidelines
- **Contrast Ratios**: Ensure sufficient contrast between text and background colors for readability.
- **Touch Targets**: Minimum 44×44px for interactive elements to accommodate finger input.
- **Color Independence**: Don't rely solely on color to convey information; use shapes and labels as well.
- **Focus States**: Provide clear visual feedback for focused and pressed states.

### Theme Management Best Practices
- **Centralize Colors**: Keep all color definitions in the token/style layer.
- **Use Semantic Names**: Name colors based on purpose (success, warning) rather than appearance.
- **Maintain Consistency**: Use predefined styles for common UI patterns.
- **Test Across Devices**: Verify appearance on different screen types and lighting conditions.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-lvgl.yaml:59-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L329)