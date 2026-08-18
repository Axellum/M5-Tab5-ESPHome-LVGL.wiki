# Color Management System

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains the color management system used by the Tab5 light control popup. It covers:
- Three named white presets (warmwhite, navajowhite, white) and their place on the color temperature spectrum from warm to cool whites.
- The 12 round color swatches arranged in a 4x3 grid and how they are implemented via a reusable component.
- How colors map to Home Assistant light services using color_name.
- Visual feedback mechanisms for selection and interaction.
- How colors are applied to the currently selected light entity.
- Color ordering logic across the palette.
- Accessibility considerations for contrast and readability.
- Extensibility guidance for adding custom color presets.

## Project Structure
The color management UI is centered around a modal popup that groups three glass cards:
- AMPOULE (left): selects one of three lights and toggles power or turns all off.
- LUMINOSITÉ (center): brightness arc with live percentage and shortcuts.
- COULEURS (right): three named whites and a 4x3 grid of 12 round color swatches.

```mermaid
graph TB
A["Light Popup<br/>light_popup.yaml"] --> B["AMPOULE Card<br/>Selection + Power"]
A --> C["LUMINOSITÉ Card<br/>Arc + % + Shortcuts"]
A --> D["COULEURS Card<br/>Whites + 4x3 Swatches"]
D --> E["Reusable Button<br/>light_color_preset_btn.yaml"]
E --> F["Home Assistant Service<br/>light.turn_on with color_name"]
```

**Diagram sources**
- [light_popup.yaml:273-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:1-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L19)
- [screens.md:207-216](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L207-L216)

## Core Components
- Named white presets: warmwhite, navajowhite, white. These are sent as color_name to Home Assistant’s light.turn_on service to set the light’s color temperature.
- Reusable color preset button: a 78px round button template that renders a colored swatch and calls light.turn_on with a given color_name against the current light entity.
- 4x3 grid of 12 color swatches: gold, orange, orangered, red, deeppink, magenta, blueviolet, purple, blue, cyan, springgreen, green. Each swatch includes a visible icon_color for UI contrast and a color_name for the actual light effect.

Key behaviors:
- All actions target id(current_light_entity), which is set when opening the popup so the same UI controls any of the three lights without hardcoding entities.
- The popup synchronizes title, selector highlight, power icon, and brightness arc via script.tab5_light_popup_show.

**Section sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-globals.yaml:76-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L76)
- [tab5-scripts.yaml:546-547](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L546-L547)

## Architecture Overview
The color flow from user interaction to light change:

```mermaid
sequenceDiagram
participant User as "User"
participant Popup as "Light Popup<br/>light_popup.yaml"
participant Btn as "Preset Button<br/>light_color_preset_btn.yaml"
participant HA as "Home Assistant"
participant Light as "Light Entity"
User->>Popup : Tap color swatch or white preset
Popup->>Btn : Include preset with color_name and icon_color
Btn->>HA : Call light.turn_on(entity_id=current_light_entity, color_name=...)
HA-->>Light : Apply color_name to light
Note over Popup,Btn : Visual feedback via pressed state and border changes
```

**Diagram sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)
- [light_color_preset_btn.yaml:20-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L26)

## Detailed Component Analysis

### Named White Presets (Warm to Cool Spectrum)
- warmwhite: Warm white preset mapped to Home Assistant color_name.
- navajowhite: Mid-warm white preset mapped to Home Assistant color_name.
- white: Cool white preset mapped to Home Assistant color_name.

These three buttons sit at the top of the COULEURS card and provide quick access to common color temperatures. They use the same pattern as other controls: call light.turn_on with color_name against the current light entity.

```mermaid
flowchart TD
Start(["Open COULEURS Card"]) --> Warm["Tap 'Chaud' (warmwhite)"]
Start --> Cream["Tap 'Crème' (navajowhite)"]
Start --> Cool["Tap 'Froid' (white)"]
Warm --> HA["Home Assistant light.turn_on(color_name='warmwhite')"]
Cream --> HA2["Home Assistant light.turn_on(color_name='navajowhite')"]
Cool --> HA3["Home Assistant light.turn_on(color_name='white')"]
HA --> Light["Apply to current_light_entity"]
HA2 --> Light
HA3 --> Light
```

**Diagram sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)

**Section sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)

### 12 Round Color Swatches (4x3 Grid)
- Layout: Flex layout wrapping rows with even spacing; each row contains four swatches.
- Swatches: gold, orange, orangered, red, deeppink, magenta, blueviolet, purple, blue, cyan, springgreen, green.
- Each swatch is an instance of the reusable preset button with two variables:
  - color_name: the Home Assistant color name applied to the light.
  - icon_color: the hex color used for the UI swatch to ensure visibility and contrast on the dark background.

Ordering rationale:
- The sequence moves from warm hues through reds and pinks into purples/blues, then to cyan/greens, providing a perceptually smooth transition across the hue wheel. This supports intuitive exploration from warm to cool tones.

```mermaid
flowchart TD
Row1["Row 1: Gold → Orange → OrangeRed → Red"]
Row2["Row 2: DeepPink → Magenta → BlueViolet → Purple"]
Row3["Row 3: Blue → Cyan → SpringGreen → Green"]
Grid["4x3 Grid Layout"]
Grid --> Row1
Grid --> Row2
Grid --> Row3
```

**Diagram sources**
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)

**Section sources**
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)

### Reusable light_color_preset_btn Component
- Dimensions: 78x78 px with radius 39 px to form a perfect circle.
- Background: Uses icon_color for the swatch fill.
- Border: Glass-style rim with opacity for subtle contrast.
- Pressed state: Reduces background opacity and switches border color to text color for clear visual feedback.
- Action: Calls homeassistant.service light.turn_on with entity_id resolved from current_light_entity and data.color_name set to the provided color_name.

This component centralizes styling and behavior, enabling consistent swatches across the grid and easy maintenance.

```mermaid
classDiagram
class LightColorPresetButton {
+width : 78
+height : 78
+radius : 39
+bg_color : icon_color
+border_width : 2
+border_color : color_glass_rim
+pressed.bg_opa : 55%
+pressed.border_color : color_text
+on_short_click()
}
class LightPopup {
+includes LightColorPresetButton x12
}
LightPopup --> LightColorPresetButton : "reuses via !include"
```

**Diagram sources**
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)

**Section sources**
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### HSV Color Space Implementation Notes
- The UI does not implement HSV conversion directly in YAML. Instead, it uses Home Assistant’s color_name parameter to apply named colors to lights.
- The icon_color values are chosen for UI contrast and do not need to match the exact light output color; they serve as visual indicators.
- For advanced HSV-based palettes, you would typically compute HSV values in C++ or a script and pass corresponding color_name or RGB values to Home Assistant. In this implementation, the palette is curated as a fixed set of names and display colors.

[No sources needed since this section provides conceptual guidance]

### Applying Colors to Selected Lights
- The current light entity is stored in a global variable and set when the popup opens.
- All color actions target this dynamic entity, ensuring the correct light receives the command regardless of which light was selected.

```mermaid
sequenceDiagram
participant User as "User"
participant Script as "script.tab5_light_popup_show"
participant Globals as "current_light_entity"
participant Popup as "Light Popup"
participant HA as "Home Assistant"
User->>Script : Open popup with light_idx
Script->>Globals : Set current_light_entity
Popup->>HA : light.turn_on(entity_id=current_light_entity, color_name=...)
HA-->>Popup : Light updates
```

**Diagram sources**
- [tab5-scripts.yaml:546-547](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L546-L547)
- [tab5-globals.yaml:76-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L76)
- [light_popup.yaml:11-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L11-L15)

**Section sources**
- [tab5-scripts.yaml:546-547](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L546-L547)
- [tab5-globals.yaml:76-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L76)
- [light_popup.yaml:11-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L11-L15)

### Visual Feedback Mechanisms
- Swatch pressed state reduces background opacity and changes border color to improve affordance.
- Selector highlights and power icon recoloring are managed by sensors and scripts to reflect real-time states.
- Brightness arc updates percentage label live during interaction and debounces service calls.

**Section sources**
- [light_color_preset_btn.yaml:16-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L16-L19)
- [tab5-sensors-domotique.yaml:130-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L130-L187)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)

### Color Ordering Logic
- The 12 swatches follow a hue progression from warm to cool:
  - Warm start: gold, orange, orangered, red
  - Transition: deeppink, magenta, blueviolet, purple
  - Cool end: blue, cyan, springgreen, green
- This order supports intuitive navigation and predictable discovery of color families.

**Section sources**
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)

### Accessibility Considerations
- Contrast: icon_color values are chosen to remain legible on the dark background; borders use a glass-style rim with opacity to enhance visibility.
- Text labels: secondary labels use a dimmed text token for hierarchy while maintaining readability.
- State feedback: pressed states adjust opacity and border color to clearly indicate interaction.
- Tokens: semantic color tokens (e.g., color_text, color_text_dim, color_glass_rim) ensure consistent contrast across the UI.

**Section sources**
- [light_color_preset_btn.yaml:10-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L10-L19)
- [tab5-styles.yaml:23-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L62)

### Extensibility: Adding Custom Color Presets
To add a new preset:
- Add a new !include line in the COULEURS card with a new color_name and an appropriate icon_color for UI contrast.
- Ensure the color_name is supported by your Home Assistant light integration.
- Optionally, insert the new swatch into the ordered sequence to maintain a logical hue progression.

Example steps:
- Insert a new swatch entry in the grid section of the COULEURS card.
- Choose a color_name recognized by your lights.
- Pick an icon_color that contrasts well with the dark background.

**Section sources**
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)

## Dependency Analysis
The color system depends on several components working together:

```mermaid
graph LR
Styles["tab5-styles.yaml<br/>Tokens & Colors"] --> Popup["light_popup.yaml<br/>UI Layout"]
Popup --> PresetBtn["light_color_preset_btn.yaml<br/>Reusable Button"]
Popup --> Globals["tab5-globals.yaml<br/>current_light_entity"]
Popup --> Scripts["tab5-scripts.yaml<br/>popup show & sync"]
Popup --> Sensors["tab5-sensors-domotique.yaml<br/>state sync & icons"]
PresetBtn --> HA["Home Assistant<br/>light.turn_on"]
```

**Diagram sources**
- [tab5-styles.yaml:23-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L62)
- [light_popup.yaml:273-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-globals.yaml:76-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L76)
- [tab5-scripts.yaml:546-547](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L546-L547)
- [tab5-sensors-domotique.yaml:130-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L130-L187)

**Section sources**
- [tab5-styles.yaml:23-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L62)
- [light_popup.yaml:273-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-globals.yaml:76-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L76)
- [tab5-scripts.yaml:546-547](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L546-L547)
- [tab5-sensors-domotique.yaml:130-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L130-L187)

## Performance Considerations
- Debounced brightness updates prevent excessive service calls during drag interactions.
- Using a single reusable button component reduces duplication and simplifies rendering.
- Targeting a dynamic entity avoids repeated entity resolution in each swatch.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and checks:
- Wrong light receiving color: Verify current_light_entity is set correctly when opening the popup.
- Color not applied: Ensure the color_name is supported by the light integration.
- Poor visibility: Adjust icon_color for better contrast against the dark background; verify border and pressed states are configured.
- State mismatch: Confirm sensors update power icon and selector highlights based on light state.

**Section sources**
- [tab5-globals.yaml:76-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L76)
- [tab5-scripts.yaml:546-547](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L546-L547)
- [light_color_preset_btn.yaml:10-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L10-L19)
- [tab5-sensors-domotique.yaml:130-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L130-L187)

## Conclusion
The color management system provides a clean, reusable interface for selecting named whites and a curated palette of 12 colors. It leverages Home Assistant’s color_name to apply effects to the currently selected light, with strong visual feedback and accessible design. The modular component approach makes it straightforward to extend the palette and maintain consistency across the UI.

## Appendices

### Color Name Mapping Summary
- Named whites: warmwhite, navajowhite, white.
- Palette: gold, orange, orangered, red, deeppink, magenta, blueviolet, purple, blue, cyan, springgreen, green.
- All map to Home Assistant light.turn_on via color_name.

**Section sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)