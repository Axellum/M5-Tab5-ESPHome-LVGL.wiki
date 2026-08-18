# Vector Icons and Fonts

<cite>
**Referenced Files in This Document**
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [Tab5/README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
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
This document explains the vector font system used to replace bitmap images for icons and symbols across the Tab5 interface. It covers why Material Design Icons (MDI) rendered as TTF fonts are preferred over PNG/JPG bitmaps, how fonts are configured with anti-aliasing at 1 bpp for optimal performance on embedded hardware, and how a secondary weather-specific icon font (IconeMeteo.ttf) is integrated. It also documents font loading and caching behavior via LVGL, rendering optimizations, guidelines for selecting appropriate icon sizes, managing font resources, maintaining visual consistency, and best practices for different UI contexts.

## Project Structure
The vector font system is defined declaratively in ESPHome/LVGL configuration and consumed by UI components:
- Font declarations and glyph subsets live in the styles file.
- UI screens reference these fonts by id when placing labels that render icons.
- Documentation explains the rationale and performance characteristics.

```mermaid
graph TB
A["LVGL UI Layout<br/>tab5-lvgl.yaml"] --> B["Font Declarations<br/>tab5-styles.yaml"]
B --> C["Material Design Icons TTF<br/>materialdesignicons-webfont.ttf"]
B --> D["Weather Icon Font<br/>IconeMeteo.ttf"]
A --> E["Labels / Buttons<br/>render glyphs from fonts"]
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)

## Core Components
- Primary icon font: Material Design Icons (MDI), loaded as TTF and sliced into multiple size-specific sub-fonts with minimal glyph sets per use case.
- Secondary weather icon font: IconeMeteo.ttf, providing weather glyphs not available in MDI.
- Text fonts: Roboto variants for readable text; chess pieces use a dedicated subset font.
- Glyph subsets: Each font entry declares only the glyphs actually used, minimizing flash and RAM usage.
- Anti-aliasing: MDI icon fonts use 1 bpp to reduce memory footprint and CPU cost; specialized or detailed glyphs may use higher bpp where necessary.

Key implementation highlights:
- Multiple MDI font entries define distinct sizes and glyph subsets optimized for specific UI areas (status bar, alerts, assistant popup).
- Weather icon font entries define sizes for main cards and small variants, using higher bpp for smoother curves.
- Chess pieces use a custom font with precise sizing and bpp to ensure crisp outlines.

**Section sources**
- [tab5-styles.yaml:182-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L182-L298)
- [Tab5/README.md:51-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L51-L58)

## Architecture Overview
The rendering pipeline uses LVGL’s font engine to rasterize glyphs on demand from TTF files. Glyphs are cached by LVGL internally based on their requested size and metrics. The UI references fonts by id, ensuring consistent appearance and efficient reuse.

```mermaid
sequenceDiagram
participant UI as "LVGL UI<br/>tab5-lvgl.yaml"
participant LV as "LVGL Engine"
participant F as "Font Loader<br/>tab5-styles.yaml"
participant TTF as "TTF File<br/>MDI / IconeMeteo"
UI->>F : "Reference font id (size + glyphs)"
F-->>UI : "Font handle"
UI->>LV : "Render label with glyph codepoint"
LV->>TTF : "Rasterize glyph at requested size"
TTF-->>LV : "Glyph bitmap"
LV-->>UI : "Drawn icon"
```

**Diagram sources**
- [tab5-lvgl.yaml:40-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L125)
- [tab5-styles.yaml:182-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L182-L298)

## Detailed Component Analysis

### Material Design Icons (MDI) Sub-fonts
- Purpose: Provide scalable, lightweight icons for status indicators, buttons, alerts, and assistant UI elements.
- Configuration: Multiple font entries define sizes (e.g., 26, 32, 45, 56, 60, 70/80, 120) and include only the glyphs required for each context.
- Anti-aliasing: Set to 1 bpp to minimize memory and CPU overhead while keeping visual quality acceptable at typical viewing distances.
- Usage: UI labels set text to specific Unicode codepoints and apply the corresponding font id.

Benefits:
- Memory efficiency: Glyphs stored once in TTF; only needed glyphs included per font entry.
- Scaling: Same glyph renders cleanly at multiple sizes without separate assets.
- Consistency: Centralized style definitions ensure uniform icon sizing and color usage.

**Section sources**
- [tab5-styles.yaml:182-257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L182-L257)
- [tab5-lvgl.yaml:40-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L125)
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)

### Weather Icon Font (IconeMeteo.ttf)
- Purpose: Supply weather-specific glyphs missing from MDI, used prominently in forecast cards and central panels.
- Configuration: Multiple font entries define sizes for main display and card views, with smaller variants for compact layouts.
- Anti-aliasing: Uses higher bpp to preserve smooth curves and detail at larger sizes.
- Integration: Referenced by UI components for weather condition icons and alert indicators.

Guidelines:
- Choose the smallest font entry that fits the layout to conserve memory.
- Use the appropriate glyph set for the context (main vs card vs small).
- Maintain consistent icon sizing across related UI sections.

**Section sources**
- [tab5-styles.yaml:259-281](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L259-L281)
- [tab5-lvgl.yaml:397-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L419)

### Chess Pieces Font (ChessPieces.ttf)
- Purpose: Render chess pieces with crisp outlines using a dedicated subset font.
- Configuration: Size and bpp chosen to balance clarity and memory; includes both filled and outlined glyphs for layered rendering.
- Rendering technique: Two-layer approach overlays filled body with outlined contour for white pieces to ensure visibility on light backgrounds.

Best practices:
- Keep glyph set minimal to reduce flash/RAM.
- Use bpp that preserves fine details (outlines, crowns).
- Ensure layering order matches design intent.

**Section sources**
- [tab5-styles.yaml:283-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L283-L298)
- [Tab5/README.md:772-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L772-L800)

### UI Label-to-Font Mapping
- Labels in the UI specify a font id and a Unicode codepoint to render an icon.
- Example patterns:
  - Status icons (PC, phone, Wi-Fi) use a small MDI font entry.
  - Assistant microphone and controls use larger MDI entries.
  - Weather icons use the weather font entries sized for the card or main view.

Guidelines:
- Always reference a predeclared font id; never hardcode paths in UI widgets.
- Match icon size to the intended visual hierarchy (small status vs large hero icons).
- Keep glyph lists tight to avoid unused bloat.

**Section sources**
- [tab5-lvgl.yaml:40-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L125)
- [tab5-lvgl.yaml:232-242](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L242)
- [tab5-lvgl.yaml:397-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L397-L419)

## Dependency Analysis
Fonts depend on LVGL’s font subsystem and are referenced by UI components. The dependency chain ensures that only declared glyphs are loaded and rendered, reducing memory pressure and improving startup time.

```mermaid
graph LR
UI["UI Widgets<br/>tab5-lvgl.yaml"] --> FD["Font Definitions<br/>tab5-styles.yaml"]
FD --> MDI["MDI TTF"]
FD --> WEATHER["IconeMeteo TTF"]
FD --> CHESS["ChessPieces TTF"]
UI --> RENDER["LVGL Rasterizer"]
RENDER --> MDI
RENDER --> WEATHER
RENDER --> CHESS
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)

## Performance Considerations
- Bitmap vs vector: Replacing PNG/JPG icons with TTF glyphs reduces flash storage and runtime RAM because glyphs are rasterized on demand and scaled without extra assets.
- Anti-aliasing trade-offs: Using 1 bpp for MDI icons halves RAM footprint and lowers CPU cost per frame; higher bpp is reserved for detailed glyphs where visual fidelity matters.
- Glyph subsets: Declaring only needed glyphs minimizes font cache size and improves load times.
- LVGL caching: LVGL caches glyph bitmaps per size; reusing the same font id and size avoids redundant rasterization.
- CPU constraints: Avoid unnecessary full-screen invalidations; prefer targeted updates to reduce redraw costs.

Practical tips:
- Prefer smaller font entries for status icons; reserve larger entries for prominent visuals.
- Keep glyph lists minimal and aligned with actual usage.
- Monitor PSRAM usage when adding new fonts or expanding glyph sets.

**Section sources**
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)
- [README.md:151-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L151-L158)
- [tab5-styles.yaml:182-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L182-L298)

## Troubleshooting Guide
Common issues and resolutions:
- Missing icon display: If an icon does not appear, verify that its Unicode codepoint is included in the font entry’s glyph list.
- Incorrect size or blur: Ensure the correct font id (matching the intended size) is applied to the label; mismatched sizes can cause unexpected scaling or blurriness.
- Excessive memory usage: Review glyph lists and remove unused glyphs; consider splitting into smaller font entries if necessary.
- Weather icon quality: For weather glyphs requiring smooth curves, confirm the appropriate bpp setting is used to avoid jagged edges.

Diagnostic steps:
- Check the font declaration for the relevant id and verify the glyph list contains the expected codepoints.
- Confirm the UI label references the correct font id and color token.
- Validate that LVGL is rendering at the expected size and that no unintended full-screen invalidations occur.

**Section sources**
- [tab5-styles.yaml:182-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L182-L298)
- [tab5-lvgl.yaml:40-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L125)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)

## Conclusion
The Tab5 interface replaces bitmap icons with vector fonts to achieve memory efficiency, scalable rendering, and consistent visual design. Material Design Icons provide a broad, modern icon set rendered as TTF glyphs with carefully chosen sizes and glyph subsets. A secondary weather-specific font fills gaps for meteorological symbols. By configuring anti-aliasing appropriately and leveraging LVGL’s font caching, the system maintains high performance on embedded hardware while delivering crisp, scalable icons across all UI contexts. Following the guidelines for font selection, resource management, and rendering optimization ensures a responsive, visually coherent experience.