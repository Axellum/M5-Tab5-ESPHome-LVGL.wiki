# Shutter Status Updates

<cite>
**Referenced Files in This Document**
- [volet_serre_tracking.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md)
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

## Introduction
This document explains the tab5_maj_volet_etat service and how it synchronizes roller shutter status between Home Assistant and the Tab5 device UI. It covers the four shutter states (En_mouvement, Ouvert, Ferme, Partiel), icon updates, real-time synchronization with Home Assistant shutter entities, state validation, automation workflows, partial opening handling, conflict management, integration points with alarm scheduling, presence simulation, and energy systems, as well as error handling for stuck shutters, calibration, and recovery from communication failures.

## Project Structure
The shutter status update flow spans two layers:
- Home Assistant layer: a central script manages shutter actions and maintains helpers that represent motion and state.
- Tab5 firmware layer: an API service receives the physical state and updates the UI accordingly, including enabling local voice “Stop” during movement.

```mermaid
graph TB
HA["Home Assistant<br/>script.tab5_volet_action"] --> Helpers["Helpers<br/>input_boolean + input_text"]
Helpers --> Push["Automation pushes<br/>etat_physique to Tab5"]
Push --> Service["ESPHome API service<br/>tab5_maj_volet_etat"]
Service --> UI["LVGL UI updates<br/>icons, colors, labels"]
UI --> Voice["Local wake word 'Stop'<br/>enabled while moving"]
```

**Diagram sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-scripts.yaml:205-218](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L218)

**Section sources**
- [volet_serre_tracking.yaml:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L1-L25)
- [README.md:111-114](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L111-L114)

## Core Components
- Home Assistant shutter action script: Central entry point for open/close/stop; arms a motion flag and sets a text state used by the push automation.
- Tab5 API service: Receives etat_physique and updates UI icons/colors and enables/disables local “Stop” wake word when moving.
- Local voice control: When En_mouvement is active, the device listens for “Stop” to interrupt movement via Home Assistant.

Key responsibilities:
- State propagation: HA helpers → Tab5 service → UI.
- Visual feedback: Icons and colors change per state.
- Safety: Local “Stop” available during movement.

**Section sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:332-348](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L332-L348)

## Architecture Overview
The system uses a push-based model:
- All shutter commands go through a single script to ensure consistent state tracking.
- The script updates helpers that are pushed to the device.
- The device updates its UI and optionally enables local voice interruption.

```mermaid
sequenceDiagram
participant User as "User"
participant HA as "Home Assistant"
participant Script as "script.tab5_volet_action"
participant Helpers as "Helpers"
participant Push as "Push Automation"
participant ESP as "ESPHome Service<br/>tab5_maj_volet_etat"
participant UI as "Tab5 UI"
User->>HA : Trigger open/close/stop
HA->>Script : Call with action
Script->>Helpers : Set motion flag + state
Script->>HA : Act on cover entity
Script-->>Helpers : After delay or stop -> set final state
Helpers->>Push : etat_physique value changes
Push->>ESP : Send etat_physique
ESP->>UI : Update icons/colors, enable/disable "Stop"
```

**Diagram sources**
- [volet_serre_tracking.yaml:52-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L52-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

## Detailed Component Analysis

### Shutter States and UI Mapping
The service maps etat_physique to UI elements:
- En_mouvement: Shows a moving icon, sets motion global true, highlights state label, enables local “Stop”.
- Ouvert / Partiel / open: Shows open icon, success color, and updates state label.
- Ferme / closed: Shows closed icon, error/dim color, and updates state label.

Visual behavior:
- Arrow icon reflects target direction when idle.
- State label and switch icon reflect current physical state.

```mermaid
flowchart TD
Start(["Receive etat_physique"]) --> CheckMove{"Is En_mouvement?"}
CheckMove --> |Yes| MovePath["Set motion=true<br/>Update arrow icon<br/>Highlight state label<br/>Enable 'Stop' wake word"]
CheckMove --> |No| IdlePath["Set motion=false<br/>Set arrow based on target<br/>Dim arrow color"]
IdlePath --> OpenCheck{"Is Ouvert/Partiel/open?"}
OpenCheck --> |Yes| OpenUI["Open icon<br/>Success color<br/>Label 'Ouvert'"]
OpenCheck --> |No| CloseCheck{"Is Ferme/closed?"}
CloseCheck --> |Yes| CloseUI["Closed icon<br/>Error/dim color<br/>Label 'Fermé'"]
CloseCheck --> |No| End(["No change"])
MovePath --> End
OpenUI --> End
CloseUI --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:88-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L88-L160)

**Section sources**
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

### Home Assistant Shutter Action Script
- Accepts open, close, stop.
- For stop: stops cover, clears motion flag, sets state to Partiel.
- For open/close: acts on cover, arms motion flag, sets state to En_mouvement, then after measured travel time sets final state to Ouvert or Ferme.

Important notes:
- Replace placeholder cover entity with your actual cover.
- Adjust travel delay to match your shutter’s full travel time.
- Route all shutter automations through this script so the screen knows about movement.

**Section sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [README.md:111-114](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L111-L114)

### Real-Time Synchronization and Validation
- The push automation sends the helper’s text value as etat_physique to the device.
- The device validates the string and updates UI accordingly.
- If other integrations call cover.* directly, add an automation to mirror those calls into the helpers so the UI stays accurate.

Validation mechanisms:
- Device-side checks for known states before updating UI.
- Motion flag prevents conflicting operations until settled.

**Section sources**
- [volet_serre_tracking.yaml:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L1-L25)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

### Local Voice “Stop” During Movement
When En_mouvement is active:
- The device enables the local “Stop” wake word.
- Detecting “Stop” triggers a command to halt the shutter via Home Assistant and provides voice feedback.

```mermaid
sequenceDiagram
participant Device as "Tab5 Device"
participant Wake as "Wake Word 'Stop'"
participant HW as "Hardware Layer"
participant HA as "Home Assistant"
participant Script as "script.tab5_volet_action"
Device->>Device : Enable 'Stop' when En_mouvement
Wake->>HW : Detect "Stop"
HW->>HA : Call script.tab5_volet_action(action=stop)
HA->>Script : Execute stop sequence
Script-->>Device : State becomes Partiel, UI updated
```

**Diagram sources**
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)
- [tab5-hardware.yaml:332-348](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L332-L348)
- [volet_serre_tracking.yaml:52-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L52-L66)

**Section sources**
- [tab5-scripts.yaml:205-218](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L218)
- [tab5-hardware.yaml:332-348](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L332-L348)

### Shutter Control Automation Workflows
Recommended patterns:
- Sunrise/sunset automations should call script.tab5_volet_action instead of direct cover.* to keep UI synchronized.
- HA UI interactions can be intercepted by an automation that mirrors cover.* calls into the helpers.
- Use the same script for all shutter actions to maintain consistency.

Examples:
- Automate morning opening by calling open.
- Automate evening closing by calling close.
- Allow manual override via UI or voice.

**Section sources**
- [volet_serre_tracking.yaml:92-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L92-L103)
- [screens.md:229-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L229-L235)

### Handling Partial Opening Positions
- Stop action sets state to Partiel, indicating an intermediate position without precise percentage.
- UI reflects Partiel alongside Ouvert using the same open icon path but distinct state semantics.
- Future enhancements could track approximate positions if hardware supports it.

**Section sources**
- [volet_serre_tracking.yaml:52-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L52-L66)
- [tab5-api-logic.yaml:124-134](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L124-L134)

### Managing Shutter Movement Conflicts
- The script runs in restart mode, so a new tap cancels the previous timer and resets motion tracking.
- The device disables local “Stop” when not moving, preventing unintended interruptions.
- Ensure all automations route through the central script to avoid divergent states.

**Section sources**
- [volet_serre_tracking.yaml:40-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L43)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)

### Integration with Other Home Automation Features
- Alarm scheduling: Shutter state can influence wake-up routines (e.g., open at sunrise). Keep automations consistent by using the central script.
- Presence simulation: Schedule openings/closings to simulate occupancy; ensure UI remains accurate by routing through the script.
- Energy management: Coordinate with solar production or peak pricing to adjust shutter positions; again, use the central script to maintain sync.

Note: These integrations rely on consistent state propagation via the helpers and push automation.

[No sources needed since this section provides general guidance]

## Dependency Analysis
```mermaid
graph LR
A["script.tab5_volet_action"] --> B["input_boolean.volet_serre_mouvement"]
A --> C["input_text.volet_serre_etat"]
B --> D["Push automation"]
C --> D
D --> E["ESPHome service tab5_maj_volet_etat"]
E --> F["LVGL UI updates"]
E --> G["micro_wake_word 'Stop'"]
```

**Diagram sources**
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

**Section sources**
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

## Performance Considerations
- Use a single script for all shutter actions to minimize state divergence and reduce redundant updates.
- Tune the travel delay to match your shutter’s actual travel time to avoid premature state transitions.
- Avoid direct cover.* calls outside the script; they bypass state tracking and can cause UI desync.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Stuck shutter:
  - Use local “Stop” wake word to halt movement safely.
  - Verify the script’s stop sequence executes and sets state to Partiel.
- Incorrect travel time:
  - Adjust the delay in the script to match your shutter’s full travel duration.
  - Too short causes early “stopped”; too long keeps “moving” longer than necessary.
- Communication failure:
  - Ensure push automation sends etat_physique reliably.
  - If HA is down, the device retains last known UI state; reconnecting restores sync.
- Direct cover.* calls:
  - Add an automation to mirror cover.* events into helpers to keep UI accurate.

Recovery procedures:
- Re-run the script with appropriate action to reset state.
- If UI shows inconsistent state, trigger a fresh open/close cycle via the script.
- Validate that micro_wake_word “Stop” is enabled only during movement.

**Section sources**
- [volet_serre_tracking.yaml:52-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L52-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:332-348](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L332-L348)

## Conclusion
The tab5_maj_volet_etat service provides robust synchronization between Home Assistant and the Tab5 UI for roller shutters. By centralizing shutter actions, maintaining clear state transitions, and enabling local voice control during movement, it ensures reliable operation and user feedback. Integrating with alarm scheduling, presence simulation, and energy management requires consistent use of the central script to keep states aligned across the ecosystem. Proper configuration of travel times and interception of direct cover calls further enhances reliability and user experience.