# Global Style Objects

<cite>
**Referenced Files in This Document**
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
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
This document explains the global style object system built on LVGL for the Tab5 project, optimized for ESP32-P4. Styles are declared once in a central YAML file and reused across the interface by attaching them to components via their IDs. This approach avoids inline styles, reduces memory usage, improves consistency, and simplifies maintenance. It also implements a glass card design pattern using semi-transparent backgrounds, vertical gradients, subtle borders, and shadows to simulate frosted glass without hardware blur support.

## Project Structure
The styling system is organized into:
- Central style definitions (colors, fonts, LVGL style objects)
- UI layout files that reuse those styles by name
- Shared UI components that encapsulate common patterns (e.g., modal header, scrim)
- Geometry tokens for consistent sizing across modals and popups

```mermaid
graph TB
A["tab5-styles.yaml<br/>Colors, Fonts, LVGL Styles"] --> B["tab5-lvgl.yaml<br/>Pages & Widgets"]
A --> C["ui_components/*.yaml<br/>Reusable UI Blocks"]
D["tab5-ui-tokens.yaml<br/>Geometry Tokens"] --> C
C --> B
```

**Diagram sources**
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Core Components
- Color tokens: semantic and theme colors defined centrally, referenced by ID throughout the UI.
- Font tokens: reusable fonts with minimal glyph sets to save memory.
- LVGL style objects: named styles (e.g., glass cards, buttons, containers) applied by reference.
- UI tokens: geometry substitutions for consistent modal sizes and spacing.

Key responsibilities:
- tab5-styles.yaml: defines all color tokens, fonts, and LVGL style objects used globally.
- tab5-lvgl.yaml: composes pages and widgets, reusing styles by name.
- ui_components: modular blocks (e.g., modal header, scrim) that apply shared styles consistently.
- tab5-ui-tokens.yaml: centralizes geometry values to avoid duplication and drift.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Architecture Overview
The system follows a declarative, token-driven architecture:
- Define tokens and styles once.
- Reference them by ID in UI layouts and components.
- Reuse components to ensure consistency and reduce duplication.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Styles as "tab5-styles.yaml"
participant Layout as "tab5-lvgl.yaml"
participant Comp as "ui_components/*.yaml"
participant LVGL as "LVGL Runtime"
Dev->>Styles : Define color/font/style tokens
Dev->>Layout : Compose pages/widgets referencing tokens
Layout->>Comp : Include reusable blocks
Comp-->>Layout : Apply shared styles via IDs
Layout->>LVGL : Render UI with shared style objects
```

**Diagram sources**
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

## Detailed Component Analysis

### Glass Card Design Pattern
The glass card pattern simulates frosted glass on ESP32-P4 without hardware blur:
- Semi-transparent background with vertical gradient (light top to dark bottom).
- Thin luminous border to suggest edge highlights.
- Optional shadow for depth and floating effect.
- Consistent radii and padding for visual harmony.

Core style objects:
- style_glass_card: generic reusable glass container.
- style_modal_card: elevated floating modal with stronger border and opacity.
- style_meteo_card: smaller glass tile for dashboard elements.
- style_clim_btn: small glass pill button.

Usage examples:
- Forecast daily tiles use style_meteo_card for each day’s body.
- Climate control uses style_meteo_card around temperature controls.
- Modals use style_modal_card for floating panels.

```mermaid
flowchart TD
Start(["Create Glass Container"]) --> SetBg["Set bg_color + bg_grad_color<br/>bg_grad_dir = VER"]
SetBg --> Opacity["Set bg_opa for translucency"]
Opacity --> Border["Set border_width + border_color<br/>border_opa for edge highlight"]
Border --> Radius["Set radius for rounded corners"]
Radius --> Shadow["Optionally set shadow_width for depth"]
Shadow --> End(["Apply to component via styles: id"])
```

**Diagram sources**
- [tab5-styles.yaml:322-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L436)

**Section sources**
- [tab5-styles.yaml:322-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L436)
- [forecast_daily.yaml:28-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L61)
- [climate_card.yaml:57-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L57-L64)

### Attaching Styles by Name
Components attach styles by referencing the style ID:
- In layouts: widgets declare styles: style_name to apply predefined appearance.
- In components: reusable blocks apply consistent styling across screens.

Examples:
- Buttons and tiles in the main page reference style_clim_btn or style_meteo_card.
- Modal headers and scrim use shared styles to maintain consistency.

```mermaid
classDiagram
class LVGLComponent {
+id : string
+styles : string[]
+widgets : Component[]
}
class StyleObject {
+id : string
+bg_color : string
+bg_grad_color : string
+bg_opa : string
+border_* : ...
+radius : number
+shadow_width : number
}
LVGLComponent --> StyleObject : "references by id"
```

**Diagram sources**
- [tab5-lvgl.yaml:59-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L90)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [tab5-styles.yaml:322-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L436)

**Section sources**
- [tab5-lvgl.yaml:59-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L90)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

### Inheritance Within the Style Hierarchy
While LVGL supports style inheritance at the engine level, this project primarily achieves composition through:
- Reusing base style objects (e.g., style_meteo_card as a foundation for tiles).
- Overriding specific properties where needed via inline state (e.g., pressed states).
- Encapsulating repeated patterns in components (e.g., modal header) to propagate consistent behavior.

Best practice:
- Prefer creating new style objects that extend existing ones conceptually (by copying base properties and adjusting only what differs).
- Keep overrides minimal and localized to preserve clarity and performance.

**Section sources**
- [tab5-styles.yaml:344-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L344-L436)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)

### Creating New Reusable Styles
To add a new reusable style:
- Define a new style object in the central styles file with clear purpose and naming.
- Use tokens for colors and fonts to keep themes consistent.
- Apply the style by ID in layouts and components wherever it fits semantically.
- If you need variant states (e.g., pressed), define them inline or as separate styles to avoid complexity.

Guidelines:
- Keep style objects focused (e.g., one for cards, one for buttons).
- Avoid duplicating complex property sets; prefer composition.
- Test on target hardware to validate performance and memory impact.

**Section sources**
- [tab5-styles.yaml:322-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L446)
- [tab5-lvgl.yaml:59-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L59-L90)

### Best Practices for Organizing Style Definitions
- Centralize all tokens and styles in one place to simplify updates and audits.
- Group related styles logically (cards, buttons, containers).
- Use descriptive IDs to communicate intent (e.g., style_glass_card vs style_1).
- Keep geometry in a dedicated tokens file to avoid hard-coded sizes.
- Reuse components to enforce consistent patterns across the UI.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Dependency Analysis
The UI depends on centralized style definitions and shared components:
- tab5-lvgl.yaml includes multiple ui_components that rely on styles from tab5-styles.yaml.
- Geometry tokens in tab5-ui-tokens.yaml influence component dimensions and positioning.

```mermaid
graph LR
Styles["tab5-styles.yaml"] --> Layout["tab5-lvgl.yaml"]
Styles --> Components["ui_components/*.yaml"]
Tokens["tab5-ui-tokens.yaml"] --> Components
Components --> Layout
```

**Diagram sources**
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Performance Considerations
- Reuse style objects instead of defining inline styles per widget to minimize memory footprint and improve rendering efficiency on ESP32-P4.
- Limit the number of unique styles to reduce LVGL style table size.
- Use minimal glyph sets for fonts to conserve flash and RAM.
- Prefer translucent backgrounds and gradients over heavy image-based effects to avoid large assets.
- Disable unnecessary features like scrollbars on static containers to reduce overhead.
- Batch UI updates and avoid frequent invalidations in hot paths.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing style ID errors: Ensure the style is defined in the central styles file before referencing it in layouts or components.
- Unexpected visuals: Verify that the correct style is attached and that no inline overrides conflict with the intended look.
- Modal overlay inconsistencies: Use the single scrim component and pass opacity via variables to avoid duplicate overlays.
- Geometry misalignment: Adjust values in the geometry tokens file rather than hard-coding sizes in components.

**Section sources**
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Conclusion
The global style object system centralizes appearance and behavior, enabling consistent, maintainable, and memory-efficient UIs on ESP32-P4. By declaring styles once and reusing them by name, the project achieves a cohesive glass card aesthetic while optimizing performance. Following best practices for organization, inheritance, and performance ensures scalability and ease of evolution as the interface grows.