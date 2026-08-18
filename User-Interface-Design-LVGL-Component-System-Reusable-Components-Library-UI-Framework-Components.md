# UI Framework Components

<cite>
**Referenced Files in This Document**
- [switches_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml)
- [switch_card_state_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml)
- [switch_card_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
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
This document explains the core UI framework components that power reusable card layouts and state-driven interactions across the dashboard:
- switches_card: a container that groups related controls into five cards (e.g., PC, shutter, lights, LEDs).
- switch_card_title_tab: a reusable title header for each card.
- switch_card_state_tab: a reusable state label area for each card.

It covers the card composition pattern, how tab-like headers and states are structured, how to manage card state transitions, and how consistent styling is applied via shared styles and tokens. It also provides guidelines for building reusable card layouts, maintaining visual consistency, and composing complex dashboards using these base components.

## Project Structure
The relevant files live under Tab5/ui_components for declarative LVGL widgets and under Tab5 for global styles, layout orchestration, and C++ helpers:
- Declarative card templates:
  - switches_card.yaml composes five cards using the title and state templates.
  - switch_card_title_tab.yaml defines the card title header.
  - switch_card_state_tab.yaml defines the card state label area.
- Shared styling and tokens:
  - tab5-styles.yaml defines color tokens, fonts, and LVGL style definitions used by cards and tabs.
  - tab5-ui-tokens.yaml defines geometry substitutions used across popups and panels.
- Layout orchestration:
  - tab5-lvgl.yaml includes the switches layer and coordinates crossfade transitions between forecast layers and the switches layer.
  - tab5-globals.yaml holds shared state such as show_switches and light-related globals.
- State synchronization:
  - tab5-sensors-domotique.yaml updates card icons and labels when Home Assistant entities change.
  - tab5_custom.h declares update_light_card_ui and other UI helpers used to keep card visuals in sync with backend state.

```mermaid
graph TB
subgraph "Declarative UI"
SC["switches_card.yaml"]
STT["switch_card_title_tab.yaml"]
SST["switch_card_state_tab.yaml"]
end
subgraph "Styling & Tokens"
STY["tab5-styles.yaml"]
TOK["tab5-ui-tokens.yaml"]
end
subgraph "Layout & Orchestration"
LVL["tab5-lvgl.yaml"]
GLB["tab5-globals.yaml"]
end
subgraph "State Sync"
SEN["tab5-sensors-domotique.yaml"]
HLP["tab5_custom.h"]
end
SC --> STT
SC --> SST
SC --> STY
SC --> TOK
LVL --> SC
LVL --> GLB
SEN --> HLP
HLP --> SC
```

**Diagram sources**
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switch_card_state_tab.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml#L1-L12)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-globals.yaml:71-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L71-L74)
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)

**Section sources**
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switch_card_state_tab.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml#L1-L12)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-globals.yaml:71-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L71-L74)
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)

## Core Components
- switches_card.yaml
  - Defines a layer containing five cards arranged horizontally.
  - Each card includes a title tab and a state tab via parameterized includes.
  - Each card has an action button wired to a different Home Assistant service or script.
  - The layer is hidden by default and toggled via a global flag during crossfade transitions.

- switch_card_title_tab.yaml
  - A small, reusable header bar with centered text and glassmorphism styling.
  - Uses a static title passed via include variables; intended to remain unchanged after boot.

- switch_card_state_tab.yaml
  - A small, reusable status bar at the bottom of each card.
  - Displays a state label whose text and color are updated dynamically by C++ functions triggered by sensor events.

These three files implement a consistent “card” pattern:
- Title at top
- Content body (custom per card)
- State indicator at bottom

**Section sources**
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switch_card_state_tab.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml#L1-L12)

## Architecture Overview
The dashboard uses a layered approach:
- Forecast pages and the switches layer share the same screen region.
- A control button triggers a crossfade transition controlled by C++ helpers, toggling visibility and animating between layers.
- Card state is synchronized from Home Assistant entity changes through lambdas that call centralized UI update functions.

```mermaid
sequenceDiagram
participant User as "User"
participant Btn as "Control Button<br/>tab5-lvgl.yaml"
participant Layer as "Switches Layer<br/>switches_card.yaml"
participant Fore as "Forecast Layers<br/>tab5-lvgl.yaml"
participant Cpp as "C++ Helpers<br/>tab5_custom.h"
participant HA as "Home Assistant"
User->>Btn : Tap "HA"
Btn->>Cpp : animate_crossfade_layers(...)
Cpp-->>Fore : Hide/adjust previous layer
Cpp-->>Layer : Show target layer
Note over Btn,Layer : Crossfade between forecast and switches
HA-->>Cpp : Entity state change (lights)
Cpp->>Layer : update_light_card_ui(...)
Cpp-->>Layer : Update icon + state label colors/text
```

**Diagram sources**
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)

## Detailed Component Analysis

### Card Composition Pattern
- Title tab:
  - Centered label with bold font and theme color.
  - Styled with the shared meteo tab style for visual consistency.
- State tab:
  - Bottom-aligned label showing current state.
  - Text and color are updated by C++ logic on entity changes.
- Body:
  - Custom per card (icons, buttons, actions).
  - Uses the shared meteo card style for background and borders.

Guidelines:
- Always include both title and state tabs for uniformity.
- Keep titles static; use state tabs for dynamic content.
- Use shared styles to ensure consistent look and feel.

**Section sources**
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switch_card_state_tab.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml#L1-L12)
- [switches_card.yaml:27-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L27-L210)
- [tab5-styles.yaml:344-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L344-L419)

### State Management for Tab Switching
- Global flag show_switches determines which layer is visible.
- Control button toggles the flag and calls a crossfade animation function to swap between forecast and switches layers.
- The inactive layer is reset and hidden to avoid residual animations affecting future displays.

```mermaid
flowchart TD
Start(["Tap 'HA'"]) --> Toggle["Toggle show_switches"]
Toggle --> Decide{"show_switches?"}
Decide --> |Yes| FadeToSwitches["animate_crossfade_layers(forecast -> switches)"]
Decide --> |No| FadeToForecast["animate_crossfade_layers(switches -> forecast)"]
FadeToSwitches --> End(["Done"])
FadeToForecast --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-globals.yaml:71-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L71-L74)

**Section sources**
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-globals.yaml:71-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L71-L74)

### Title Bar Interactions
- Titles are static labels; they do not handle user input directly.
- Interactions occur via card-specific action buttons in the body.
- For example, one card opens a TV remote popup on long press; others trigger Home Assistant services on short click.

Best practices:
- Keep title bars simple and consistent.
- Place all interactions in the card body to maintain clarity and reusability.

**Section sources**
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switches_card.yaml:46-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L46-L61)
- [switches_card.yaml:81-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L81-L112)
- [switches_card.yaml:133-178](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L133-L178)
- [switches_card.yaml:199-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L199-L210)

### Consistent Styling Application
- All cards and tabs use shared styles defined in tab5-styles.yaml:
  - style_meteo_card for card bodies.
  - style_meteo_tab for title and state tabs.
  - style_transparent and style_invisible for containers and hit areas.
- Colors come from centralized tokens to ensure a unified theme.

Guidelines:
- Reference style IDs rather than inline colors.
- Use shared tokens for text, borders, and backgrounds to maintain consistency.

**Section sources**
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [switches_card.yaml:27-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L27-L210)

### Reusable Card Layouts
To create new cards:
- Include switch_card_title_tab.yaml with a title variable.
- Include switch_card_state_tab.yaml with idx and initial state_text.
- Add a body object with style_meteo_card and your custom widgets.
- Wire action buttons to appropriate Home Assistant services or scripts.

Tips:
- Keep dimensions aligned with existing cards for grid consistency.
- Use unique IDs for labels and buttons to enable targeted updates.

**Section sources**
- [switches_card.yaml:27-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L27-L210)
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switch_card_state_tab.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml#L1-L12)

### Managing Card State Transitions
- When a Home Assistant entity changes, lambdas call update_light_card_ui to update:
  - Card shoulder icons (forecast tiles).
  - Card switch icon and state label.
  - Popup power icon if applicable.
- This centralizes color and text updates, ensuring consistency across multiple cards.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Sensor as "Entity Listener<br/>tab5-sensors-domotique.yaml"
participant Helper as "update_light_card_ui<br/>tab5_custom.h"
participant Card as "Card Widgets<br/>switches_card.yaml"
HA-->>Sensor : State change (on/off)
Sensor->>Helper : update_light_card_ui(...)
Helper->>Card : Update icon colors and state label text
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)
- [switches_card.yaml:46-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L46-L61)

**Section sources**
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)

### Building Complex Dashboard Layouts
- The main page includes multiple layers: forecast daily/hourly, switches, console, and various popups.
- Use the control button to toggle between forecast and switches views with smooth crossfade transitions.
- Central panel wrappers rotate alerts, rain info, planning, and info messages; similar patterns can be extended for additional content.

Recommendations:
- Keep each feature as a separate layer or popup for modularity.
- Use shared styles and tokens to unify appearance.
- Centralize state updates via C++ helpers to avoid duplication.

**Section sources**
- [tab5-lvgl.yaml:655-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L655-L674)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)

## Dependency Analysis
Key dependencies and relationships:
- switches_card depends on:
  - switch_card_title_tab and switch_card_state_tab for consistent headers and states.
  - Shared styles from tab5-styles.yaml for visual consistency.
- tab5-lvgl orchestrates:
  - Inclusion of the switches layer.
  - Crossfade transitions controlled by C++ helpers.
- State synchronization flows:
  - Home Assistant entity changes trigger lambdas in tab5-sensors-domotique.yaml.
  - Lambdas call update_light_card_ui in tab5_custom.h to update card visuals.

```mermaid
graph LR
HA["Home Assistant Entities"] --> SEN["tab5-sensors-domotique.yaml"]
SEN --> HLP["tab5_custom.h"]
HLP --> CARD["switches_card.yaml"]
CARD --> STY["tab5-styles.yaml"]
LVL["tab5-lvgl.yaml"] --> CARD
LVL --> GLB["tab5-globals.yaml"]
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)
- [switches_card.yaml:27-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L27-L210)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-globals.yaml:71-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L71-L74)

**Section sources**
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)
- [switches_card.yaml:27-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L27-L210)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-globals.yaml:71-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L71-L74)

## Performance Considerations
- Prefer shared styles and tokens to minimize redundant styling code.
- Use parameterized includes to reduce duplication across cards.
- Centralize UI updates in C++ helpers to avoid repeated LVGL calls from multiple YAML handlers.
- Keep animations short and purposeful to reduce repaint overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- State not updating:
  - Ensure the entity listener calls update_light_card_ui with correct widget IDs and entity references.
  - Verify that the card’s label IDs match those expected by the helper.
- Visual inconsistency:
  - Confirm that cards use style_meteo_card and style_meteo_tab.
  - Check that colors are sourced from shared tokens rather than hardcoded values.
- Layer switching glitches:
  - Ensure the inactive layer is hidden and reset before crossfading.
  - Validate that the global flag is toggled correctly.

**Section sources**
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)
- [tab5_custom.h:456-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L461)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)

## Conclusion
The switches_card, switch_card_title_tab, and switch_card_state_tab components form a robust foundation for consistent, reusable card layouts. By leveraging shared styles, parameterized includes, and centralized C++ helpers, the dashboard achieves visual coherence and maintainable state management. Following the guidelines in this document will help you build scalable, consistent interfaces and compose complex dashboards efficiently.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Creating a New Card
Steps:
- Include the title tab with a descriptive title.
- Include the state tab with a unique index and initial state text.
- Add a body object styled with the shared card style.
- Wire action buttons to Home Assistant services or scripts.
- Ensure any dynamic state updates call the centralized helper to keep visuals consistent.

**Section sources**
- [switches_card.yaml:27-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L27-L210)
- [switch_card_title_tab.yaml:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_title_tab.yaml#L1-L11)
- [switch_card_state_tab.yaml:1-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switch_card_state_tab.yaml#L1-L12)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)

### Appendix B: Example Usage in Dashboard
- The main layout includes the switches layer alongside forecast layers.
- A control button toggles between forecast and switches with crossfade transitions.
- Cards update their visuals based on Home Assistant entity changes via centralized helpers.

**Section sources**
- [tab5-lvgl.yaml:655-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L655-L674)
- [tab5-lvgl.yaml:244-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L276)
- [tab5-sensors-domotique.yaml:128-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L143)