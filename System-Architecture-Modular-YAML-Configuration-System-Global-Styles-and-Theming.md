# Global Styles and Theming

<cite>
**Referenced Files in This Document**
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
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
This document explains the global styles and theming system for the Tab5 interface, centered on LVGL style definitions, color tokens, typography, and visual consistency patterns. It covers how styles are organized, how they are applied to UI components, and how the design maintains a consistent “Dark Mode Slate” glassmorphism theme across screens and popups. It also documents accessibility considerations, contrast guidance, responsive behavior, and guidelines for adding new styles while preserving visual consistency.

## Project Structure
The styling system is split across three primary files:
- Color palette and LVGL style definitions live in tab5-styles.yaml.
- Layout geometry tokens (modal sizes, header heights, spacing offsets) live in tab5-ui-tokens.yaml.
- The main LVGL layout applies these styles to widgets in tab5-lvgl.yaml, with reusable pieces included from ui_components/*.yaml.

```mermaid
graph TB
A["tab5-styles.yaml<br/>Color tokens + LVGL styles"] --> B["tab5-lvgl.yaml<br/>Pages & widgets"]
C["tab5-ui-tokens.yaml<br/>Geometry substitutions"] --> B
B --> D["ui_components/*.yaml<br/>Reusable UI parts"]
```

**Diagram sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

**Section sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

## Core Components
- Color tokens: Centralized semantic and surface colors used consistently across the UI.
- Typography: Font families and sizes for text and icons, optimized for performance.
- LVGL style objects: Reusable visual definitions for cards, buttons, modals, and accents.
- Geometry tokens: Shared dimensions for modals and headers to ensure consistent layouts.

Key responsibilities:
- tab5-styles.yaml defines the theme’s color palette and LVGL style objects.
- tab5-ui-tokens.yaml centralizes modal and header geometry substitutions.
- tab5-lvgl.yaml composes pages and widgets using the defined styles and tokens.
- ui_components provide reusable building blocks that consume the shared styles.

**Section sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

## Architecture Overview
The theming architecture follows a token-driven approach:
- Colors are declared as tokens and referenced by name throughout the UI.
- LVGL style objects encapsulate repeated visual properties (background gradients, borders, radii).
- Geometry tokens standardize modal and header sizing, ensuring consistent spacing.
- UI components include and apply these styles to achieve a cohesive look.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Styles as "tab5-styles.yaml"
participant Tokens as "tab5-ui-tokens.yaml"
participant Layout as "tab5-lvgl.yaml"
participant Comp as "ui_components/*.yaml"
Dev->>Styles : Define color tokens and LVGL styles
Dev->>Tokens : Define modal/header geometry
Layout->>Styles : Reference color tokens and styles
Layout->>Tokens : Use substitutions for sizes/spacing
Layout->>Comp : Include reusable components
Comp-->>Layout : Render with shared styles
```

**Diagram sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

## Detailed Component Analysis

### Color Palette and Theme
- Base surfaces: Deep slate background, card fallbacks, borders, and text colors establish the dark theme.
- Semantic states: Success, warning, error, info, gold, inactive, and reboot colors convey status.
- Glassmorphism tokens: Accent colors, glass gradient stops, rim highlights, shadows, and modal scrim create the frosted glass effect.
- Game-specific backgrounds: Dedicated tokens for marble, arkanoid, trivia, and pinball games keep each game visually distinct while aligned with the theme.

Guidelines:
- Always reference color tokens instead of hardcoding hex values in UI YAML.
- Keep semantic meanings consistent (e.g., success = green, error = pink/red).
- Use accent tokens sparingly for highlights and badges.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)

### Typography
- Roboto fonts at multiple sizes and weights for headings, body text, and numeric displays.
- Monospace variants for assistant responses and tables to maintain alignment.
- Icon fonts: Material Design Icons and weather-specific glyphs, configured with low bpp for performance.

Guidelines:
- Choose font size based on hierarchy (large for titles, medium for labels, small for secondary text).
- Prefer icon fonts over bitmaps to reduce memory usage and enable scalable rendering.
- Keep glyph sets minimal to fit only what is displayed.

**Section sources**
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)

### LVGL Style Objects
- Card styles: Full-frame panels, weather tiles, and generic glass cards use vertical gradients, subtle borders, and controlled opacity to simulate glass.
- Button styles: Climate control buttons and other interactive elements share a glassy pill-like appearance with rounded corners and border highlights.
- Modal styles: Floating modal cards have stronger borders and higher opacity for emphasis; scrim overlays dim the background.
- Transparent/invisible containers: Structural containers avoid unnecessary padding and borders to minimize CPU overhead.

Application examples:
- Buttons in the main page apply style_clim_btn for consistent glassy interaction feedback.
- Weather tiles and tabs reuse style_meteo_card for uniform visuals.
- Modals use style_modal_card and a dedicated scrim overlay for focus.

**Section sources**
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)
- [tab5-lvgl.yaml:59-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L139)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)

### Geometry Tokens and Responsive Behavior
- Modal dimensions: Width and height are centralized so changing one value updates all popups.
- Header height and body offset: Ensures consistent spacing between title bars and content.
- Calendar grid positioning: Predictable y-offsets for grid rows under headers.
- Assistant response placement: Calculated offsets relative to header and breathing space.

Responsive considerations:
- Fixed screen size (1280×720) drives absolute positioning and fixed modal sizes.
- Components rely on flex layouts within containers to align children without recalculating positions.
- Avoid dynamic resizing; instead, adjust tokens when layout changes are needed.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

### Style Inheritance and Application
- Global style objects are attached to widgets by name in the layout YAML.
- Widgets inherit base properties from their assigned style and can override via pressed states or inline adjustments.
- Transparent containers serve purely structural roles and do not add visual overhead.

Example flow:
- A button uses style_clim_btn for base appearance.
- On press, bg_opa is reduced to provide tactile feedback.
- Labels inside use color tokens for text and icons.

**Section sources**
- [tab5-lvgl.yaml:59-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L139)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)

### Accessibility and Contrast
- Dark theme with high-contrast text against deep backgrounds improves readability.
- Semantic colors are chosen for clear state signaling (success, warning, error).
- Dimmed text and inactive states communicate disabled or non-interactive elements without hiding layout structure.
- Dynamic color tags allow contextual coloring (e.g., temperature ranges), but must maintain sufficient contrast.

Guidelines:
- Ensure foreground/background combinations meet minimum contrast ratios for legibility.
- Use semantic colors consistently to aid recognition.
- Avoid relying solely on color to convey meaning; pair with icons or labels where possible.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [ui_design.md:56-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L56-L83)

### Theme Switching Capabilities
- Current implementation focuses on a single “Dark Mode Slate” theme.
- No explicit light mode toggle is present in the analyzed files.
- To support theme switching in the future:
  - Define parallel color tokens for light themes.
  - Create alternative LVGL style objects or override properties dynamically.
  - Centralize theme selection logic in a script or C++ module to swap tokens/styles at runtime.

[No sources needed since this section provides general guidance]

## Dependency Analysis
The following diagram shows how styles and tokens are consumed across the UI:

```mermaid
graph LR
Styles["tab5-styles.yaml<br/>Colors + LVGL styles"] --> Layout["tab5-lvgl.yaml<br/>Pages & widgets"]
Tokens["tab5-ui-tokens.yaml<br/>Geometry substitutions"] --> Layout
Layout --> ModalHeader["modal_header.yaml"]
Layout --> ClimateCard["climate_card.yaml"]
ModalHeader --> |uses| Styles
ClimateCard --> |uses| Styles
```

**Diagram sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)

**Section sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)

## Performance Considerations
- Global style objects reduce memory fragmentation compared to inline styles per widget.
- Fonts are configured with minimal bpp to lower RAM usage and CPU cost during rendering.
- Transparent containers should avoid rounded corners and padding to prevent unnecessary clipping calculations.
- Prefer targeted invalidation of changed widgets rather than full-screen repaints.

These practices help maintain smooth performance on constrained hardware.

**Section sources**
- [ui_design.md:38-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L94)

## Troubleshooting Guide
Common issues and resolutions:
- Missing color or style IDs: Ensure all referenced tokens exist in tab5-styles.yaml before use in UI components.
- Modal overlap: Verify modal_body_y and related offsets in tab5-ui-tokens.yaml match header height and breathing space.
- Inactive element visibility: Use recolor opacity to dim elements instead of hiding them to preserve layout symmetry.
- Excessive CPU usage: Remove unused padding and avoid rounding transparent containers; invalidate only changed areas.

**Section sources**
- [tab5-styles.yaml:19-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [ui_design.md:70-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L70-L94)

## Conclusion
The Tab5 theming system relies on a centralized, token-driven approach to ensure visual consistency and performance. By defining colors, typography, and LVGL styles globally and applying them through reusable components, the interface achieves a cohesive “Dark Mode Slate” glassmorphism aesthetic. Adhering to the provided guidelines will help maintain accessibility, responsiveness, and efficiency as the UI evolves.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Guidelines for Adding New Styles
- Add new color tokens to tab5-styles.yaml with clear semantic names.
- Create LVGL style objects for reusable visual patterns (cards, buttons, pills).
- Update tab5-ui-tokens.yaml if new geometry is required for modals or headers.
- Apply styles in tab5-lvgl.yaml or relevant ui_components by referencing token IDs and style IDs.
- Test contrast and readability, especially for new semantic colors.
- Validate performance impact by avoiding excessive rounding and padding on transparent containers.

[No sources needed since this section provides general guidance]