# Color System and Status Indicators

<cite>
**Referenced Files in This Document**
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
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
This document explains the Tab5 color system that provides consistent visual feedback across the interface. It covers how colors are defined and managed, semantic naming conventions, theme-aware assignments, dynamic status coloring (especially for moisture sensors), temperature-based color mapping in weather displays, accessibility considerations, and guidelines for adding new color states while maintaining consistency.

## Project Structure
The color system is centered around a single style definition file that declares semantic tokens and LVGL styles. UI components reference these tokens rather than hard-coded colors. Dynamic logic in C++ maps sensor values to colors at runtime.

```mermaid
graph TB
A["tab5-styles.yaml<br/>Color tokens + LVGL styles"] --> B["Forecast daily/hourly cards<br/>(forecast_daily.yaml, forecast_hourly.yaml)"]
A --> C["Moisture sensors card<br/>(moisture_sensors.yaml)"]
D["tab5_custom.cpp<br/>get_temperature_color()<br/>get_humidity_color()"] --> B
D --> C
E["tab5-ui-tokens.yaml<br/>UI geometry tokens"] -.-> B
E -.-> C
```

**Diagram sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Core Components
- Semantic color tokens: Centralized definitions for surfaces, text, accents, and state colors (success, warning, error, info). These tokens ensure consistent theming and avoid hard-coded hex values in UI components.
- LVGL style definitions: Glassmorphism-style containers and reusable styles that apply token colors with opacity and gradients for depth and readability.
- Dynamic color mappers: Functions that compute colors from numeric inputs (temperature, humidity) to provide immediate, intuitive feedback.
- UI components: Forecast cards and moisture slots that consume tokens and dynamic colors via C++ update functions.

Key responsibilities:
- tab5-styles.yaml: Declares all color tokens and LVGL styles used by components.
- tab5_custom.cpp: Implements get_temperature_color and get_humidity_color; applies computed colors to labels and widgets during updates.
- forecast_* YAMLs: Define layout and where icons/text/colors are updated by C++.
- moisture_sensors.yaml: Defines slots that receive dynamic content and colors from C++.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)

## Architecture Overview
Colors flow from centralized tokens into UI components, with dynamic mappings applied at runtime based on sensor data.

```mermaid
sequenceDiagram
participant Sensor as "Sensors"
participant Logic as "tab5_custom.cpp"
participant UI as "LVGL UI"
participant Styles as "tab5-styles.yaml"
Sensor-->>Logic : "Temperature/Humidity values"
Logic->>Logic : "get_temperature_color(t)"
Logic->>Logic : "get_humidity_color(h)"
Logic->>UI : "Apply computed color to label/widget"
UI->>Styles : "Use tokens/styles for backgrounds/borders"
UI-->>User : "Status-colored indicators"
```

**Diagram sources**
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)

## Detailed Component Analysis

### Color Tokens and Theme-Aware Assignments
- Surface and text tokens define base contrast (background, card background, borders, primary and dimmed text).
- State tokens standardize meaning: success, warning, error, info, gold, inactive.
- Accent tokens provide brand highlights and pill/chip styling.
- Glass tokens create layered, semi-transparent surfaces with subtle rims and shadows for depth.
- Game-specific tokens mirror C++ constants for consistent visuals across embedded games.

These tokens are referenced by LVGL styles and UI components, ensuring a single source of truth for appearance and theme behavior.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)

### Dynamic Moisture Sensor Color Coding
- The moisture sensors component defines four slots that are dynamically filled by sorting sensor values and updating icons/values/colors in C++.
- Colors are computed by a dedicated mapper that:
  - Returns an alert color for very low moisture.
  - Returns a wet color for high moisture.
  - Interpolates intermediate ranges to show gradual transitions.
  - Handles invalid/missing values with a neutral indicator.
- The UI does not set colors directly; it relies on C++ to assign colors based on current sensor readings.

```mermaid
flowchart TD
Start(["Sensor value received"]) --> CheckNaN{"Value valid?"}
CheckNaN --> |No| ReturnNaN["Return NaN color"]
CheckNaN --> |Yes| Low{"<= threshold?"}
Low --> |Yes| Alert["Return alert color"]
Low --> |No| High{">= wet threshold?"}
High --> |Yes| Wet["Return wet color"]
High --> |No| Interp["Interpolate range"]
Interp --> Apply["Apply to slot widget"]
Alert --> Apply
Wet --> Apply
ReturnNaN --> Apply
```

**Diagram sources**
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)

**Section sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [tab5_custom.cpp:290-311](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L311)

### Temperature-Based Color Mapping in Weather Displays
- Daily and hourly forecast cards display min/max temperatures and current conditions.
- Temperature colors are computed using a piecewise function that:
  - Maps extreme cold to an alert color.
  - Interpolates through cool, mild, warm, and hot ranges with smooth transitions.
  - Uses distinct hues per range to make temperature changes immediately recognizable.
- The daily temperature tab uses semantic tokens for max/min labels, while computed colors are applied to the actual numeric values during refresh.

```mermaid
flowchart TD
TStart(["Temperature t"]) --> Cold{"t <= -12?"}
Cold --> |Yes| RedAlert["Return alert red"]
Cold --> |No| Freezing{"t <= 0?"}
Freezing --> |Yes| BlueMix["Interpolate blue tones"]
Freezing --> |No| Mild{"t <= 14?"}
Mild --> |Yes| CyanMix["Interpolate cyan tones"]
Mild --> |No| Warm{"t <= 24?"}
Warm --> |Yes| GreenMix["Interpolate green tones"]
Warm --> |No| Hot["Interpolate towards red"]
RedAlert --> ApplyT["Apply to temp labels"]
BlueMix --> ApplyT
CyanMix --> ApplyT
GreenMix --> ApplyT
Hot --> ApplyT
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

### Weather Icons and Contextual Colors
- Weather condition strings map to icon layers and contextual colors (e.g., celestial vs precipitation vs thunder).
- The update function sets icon glyphs, relative positioning, and colors based on the condition, supporting both main and card-sized contexts.

```mermaid
sequenceDiagram
participant Data as "Forecast Data"
participant Mapper as "update_meteo_icon()"
participant LV as "LVGL Labels"
Data-->>Mapper : "Condition string"
Mapper->>Mapper : "Select icon(s) and colors"
Mapper->>LV : "Set glyph, color, position"
LV-->>User : "Contextual weather icon"
```

**Diagram sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)

### Accessibility and Contrast Guidelines
- Use semantic tokens for text and backgrounds to maintain consistent contrast ratios across the interface.
- Prefer tokens like primary text over dimmed text for important information; reserve dimmed for secondary or disabled states.
- Ensure state colors (success, warning, error, info) meet contrast requirements against their respective backgrounds.
- For temperature and moisture indicators, rely on the built-in mappers which choose perceptually distinct hues; supplement with non-color cues (icons, patterns) when possible.
- Validate contrast for any custom additions using standard contrast tools; adjust token brightness if needed.

[No sources needed since this section provides general guidance]

### Guidelines for Adding New Color States
- Define a new semantic token in the central style file under the appropriate category (surface, text, state, accent).
- Reference the token in LVGL styles or UI components; never hard-code hex values in YAML or C++.
- If the new state requires dynamic mapping:
  - Extend the relevant mapper function with clear thresholds and interpolation rules.
  - Align thresholds with existing ranges to avoid visual jumps.
  - Add comments explaining the semantics and expected user perception.
- Update documentation and tests to reflect the new state’s usage and accessibility checks.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)

## Dependency Analysis
- UI components depend on tokens and styles from the central style file.
- Dynamic color logic depends on sensor data and applies colors to specific UI elements via helper functions.
- Geometry tokens influence layout but do not affect color semantics.

```mermaid
graph LR
Styles["tab5-styles.yaml"] --> Cards["forecast_daily.yaml / forecast_hourly.yaml"]
Styles --> Moisture["moisture_sensors.yaml"]
Custom["tab5_custom.cpp"] --> Cards
Custom --> Moisture
Tokens["tab5-ui-tokens.yaml"] --> Cards
Tokens --> Moisture
```

**Diagram sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)

## Performance Considerations
- Avoid unnecessary repaints: The code caches previous icon conditions to prevent redundant redraws when data has not changed.
- Use stack buffers for parsing payloads to minimize heap fragmentation on constrained memory.
- Keep color computations lightweight; the mappers use simple arithmetic and branching.
- Reuse LVGL styles and tokens to reduce style recomputation.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Troubleshooting Guide
- Unexpected colors: Verify the input value reaches the correct mapper and check threshold boundaries.
- Missing icons: Confirm the condition string matches expected values and that the update function is invoked during refresh.
- Contrast issues: Ensure tokens used for text and backgrounds meet contrast requirements; consider switching to higher-contrast tokens if needed.
- Layout overlap: Adjust geometry tokens only if necessary; verify dependent positions remain valid.

**Section sources**
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)

## Conclusion
The Tab5 color system centralizes semantic tokens and LVGL styles to ensure consistent theming, while dynamic mappers provide intuitive, real-time feedback for temperature and moisture. By referencing tokens instead of hard-coded colors and following accessibility guidelines, the interface remains coherent, accessible, and easy to extend.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Token Categories Summary
- Surfaces and text: Backgrounds, card backgrounds, borders, primary and dimmed text.
- State colors: Success, warning, error, info, gold, inactive.
- Accents and glass: Primary/secondary accents, glass gradients and rims, shadows.
- Game-specific: Void/floor/HUD backgrounds mirroring C++ constants.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)