# Control Entities

<cite>
**Referenced Files in This Document**
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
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
This document explains the Home Assistant control entities that allow remote operation of the Tab5 device, focusing on:
- Volume control entity (number.tab5_volume_pct): percentage-based interface, integration with the tab5_volume_apply script, and synchronization between device and Home Assistant.
- Screen navigation entity (select.tab5_goto_screen): available screens, navigation logic, popup management, and activity state handling to prevent auto-closing.

It also provides automation examples, state synchronization patterns, and troubleshooting guidance for common issues such as stuck popups or volume desynchronization.

## Project Structure
The control surface is implemented in ESPHome and exposed to Home Assistant through a dedicated controls file. The main entry point includes this controls package after LVGL initialization so that LVGL IDs referenced by the controls are available.

```mermaid
graph TB
A["tab5-ha-hmi.yaml<br/>Main ESPHome entry"] --> B["Tab5/tab5-ha-controls.yaml<br/>HA control entities"]
B --> C["Tab5/tab5-scripts.yaml<br/>Shared scripts (volume apply, debounces)"]
B --> D["Tab5/tab5-globals.yaml<br/>Globals (volume_push_ts, assist flags)"]
B --> E["Tab5/tab5-custom.h<br/>UI idle, popup animations, helpers"]
A --> F["Tab5/tab5-lvgl.yaml<br/>LVGL pages/widgets"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L189)
- [tab5-ha-controls.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L1-L17)

**Section sources**
- [tab5-ha-hmi.yaml:176-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L189)

## Core Components
- number.tab5_volume_pct: Template number exposing system volume to Home Assistant. Reading returns the device’s source-of-truth volume; writing calls the single entry-point script to update UI, speaker, and HA state.
- select.tab5_goto_screen: Optimistic select used to open specific screens or popups from Home Assistant. It closes all overlays first, then opens the requested target using the same code paths as on-device interactions.
- text_sensor.tab5_screen_name: Diagnostic sensor reporting the currently visible screen or popup, including game overlays and central rotator panels.

Key behaviors:
- All volume changes go through one script to keep device UI, media player, and HA consistent.
- Navigation via select triggers the same popup open/close routines as touch input, ensuring identical behavior whether controlled locally or remotely.
- Activity marking prevents automatic popup dismissal when opening via Home Assistant.

**Section sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-ha-controls.yaml:41-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L97)
- [tab5-ha-controls.yaml:99-224](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L224)

## Architecture Overview
The control flow ensures a single source of truth for volume and consistent popup lifecycle across device and Home Assistant.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Controls"
participant Script as "tab5_volume_apply"
participant MP as "media_player.speaker_player"
participant UI as "LVGL UI"
HA->>ESP : set number.tab5_volume_pct (0..100)
ESP->>Script : execute vol=x/100, push_device=true
Script->>UI : sync sliders + mute icons
Script->>MP : debounce -> volume_set(system_volume)
Script-->>ESP : publish_state(system_volume*100)
Note over ESP,UI : Device UI reflects new volume immediately
```

**Diagram sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant SEL as "select.tab5_goto_screen"
participant LV as "LVGL Pages/Popups"
participant ACT as "ui_mark_activity()"
HA->>SEL : choose option (e.g., "Calendrier")
SEL->>LV : if not on page_main -> close games, show page_main
SEL->>LV : close all popups (assistant, calendar, lights, climate, plants, TV, alarm, console)
SEL->>LV : open target (animate_popup_open or direct layer clear)
SEL->>ACT : ui_mark_activity() (for non-Home targets)
SEL-->>HA : publish_state("—")
```

**Diagram sources**
- [tab5-ha-controls.yaml:99-224](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L224)
- [tab5-custom.h:137-164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L137-L164)

## Detailed Component Analysis

### Volume Control Entity: number.tab5_volume_pct
- Purpose: Expose system volume as a percentage (0–100) to Home Assistant.
- Read path: Returns id(system_volume) * 100, which is the authoritative value shown on device sliders and used by mute logic.
- Write path: Calls script.tab5_volume_apply with normalized volume and push_device=true.
- Synchronization:
  - Updates both device-side sliders and mute icons.
  - Debounces actual media_player.volume_set to avoid spamming during slider drags.
  - Publishes updated state back to Home Assistant.
  - Background interval catches volume changes made directly in Home Assistant (e.g., mobile app) and pushes them back to the device UI.

```mermaid
flowchart TD
Start(["Set number.tab5_volume_pct"]) --> Normalize["Normalize 0..1"]
Normalize --> UpdateState["Update system_volume and un-mute"]
UpdateState --> SyncUI["Sync sliders + mute icons on device"]
SyncUI --> Debounce{"push_device?"}
Debounce --> |Yes| CallSet["Debounce media_player.volume_set"]
Debounce --> |No| SkipSet["Skip redundant set"]
CallSet --> Publish["Publish state to HA"]
SkipSet --> Publish
Publish --> End(["Done"])
```

**Diagram sources**
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)

**Section sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-ha-controls.yaml:237-265](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L265)

### Screen Navigation Entity: select.tab5_goto_screen
- Purpose: Open specific screens or popups from Home Assistant, mirroring exact on-device behavior.
- Available options:
  - “—” (reset/no-op)
  - “Accueil” (Home dashboard)
  - “Assistant vocal” (Voice Assistant popup)
  - “Calendrier” (Calendar popup)
  - “Réveil” (Alarm popup)
  - “Climatisation” (Climate popup)
  - “Plantes” (Plants detail popup)
  - “Télécommande TV” (TV Remote popup)
  - “Console système” (System Console overlay)
- Behavior:
  - If not already on the main page, it closes any running games and shows page_main first.
  - Closes all known popups and confirm overlays to ensure a clean state before opening the target.
  - Uses the same open routines as on-device interactions (animations, foregrounding).
  - For non-Home targets, marks activity to prevent auto-close due to idle timeout.
  - Resets itself to “—” so the same destination can be re-triggered immediately.

```mermaid
flowchart TD
S(["Select option"]) --> CheckHome{"On page_main?"}
CheckHome --> |No| CloseGames["Close all games"]
CloseGames --> ShowHome["Show page_main"]
CheckHome --> |Yes| NextStep["Next step"]
ShowHome --> NextStep
NextStep --> ClosePopups["Close all popups + confirm overlays"]
ClosePopups --> Target{"Target already visible?"}
Target --> |Yes| MarkAct["Mark activity (non-Home)"]
MarkAct --> ResetSel["Reset select to '—'"]
Target --> |No| OpenTarget["Open via animate_popup_open or direct layer"]
OpenTarget --> MarkAct
ResetSel --> End(["Done"])
```

**Diagram sources**
- [tab5-ha-controls.yaml:99-224](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L224)
- [tab5-custom.h:137-164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L137-L164)

**Section sources**
- [tab5-ha-controls.yaml:99-224](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L224)
- [screens.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L21-L35)

### State Synchronization Patterns
- Volume:
  - Single entry point script ensures device UI, media player, and HA state stay consistent.
  - Debounce avoids repeated media_player.volume_set calls during slider interaction.
  - Background interval reconciles volume changed directly in Home Assistant back to the device UI.
- Screens:
  - Diagnostics sensor reports the current visible screen or popup, including games and central rotator panels.
  - Navigation uses the same popup lifecycle functions as touch input, preventing divergence between local and remote control.

**Section sources**
- [tab5-ha-controls.yaml:41-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L97)
- [tab5-ha-controls.yaml:237-265](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L265)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

## Dependency Analysis
- tab5-ha-controls.yaml depends on:
  - tab5-scripts.yaml for shared scripts (volume apply, debounces).
  - tab5-globals.yaml for globals like volume_push_ts and assist flags.
  - LVGL components defined elsewhere (pages, popups) for IDs referenced in navigation logic.
- tab5-scripts.yaml implements the unified volume path and debounces.
- tab5-custom.h defines idle timeouts and popup animation helpers used by navigation.

```mermaid
graph LR
HA["Home Assistant"] --> CTRL["tab5-ha-controls.yaml"]
CTRL --> SCRIPTS["tab5-scripts.yaml"]
CTRL --> GLOBALS["tab5-globals.yaml"]
CTRL --> LVGL["LVGL pages/popups"]
SCRIPTS --> MEDIA["media_player.speaker_player"]
CTRL --> CUSTOM["tab5-custom.h"]
```

**Diagram sources**
- [tab5-ha-controls.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L1-L17)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-custom.h:137-164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L137-L164)

**Section sources**
- [tab5-ha-controls.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L1-L17)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-globals.yaml:134-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L134-L176)
- [tab5-custom.h:137-164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L137-L164)

## Performance Considerations
- Volume changes are debounced to reduce network and I2S load during slider drags.
- Navigation avoids unnecessary re-shows of the main page and closes only what is needed.
- Activity marking prevents premature popup closure, reducing flicker and re-open loops.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Stuck Popup or Wrong Screen Reported
- Symptom: Home Assistant shows “Accueil” while a popup is actually covering the screen.
- Cause: New popups must be added to both the diagnostic table and the navigation close list; otherwise, remote navigation may not close them properly.
- Resolution: Ensure any new modal is included in the kScreens array and the kPopups list used by tab5_goto_screen. Use text_sensor.tab5_screen_name to verify the actual visible layer.

**Section sources**
- [tab5-ha-controls.yaml:41-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L97)
- [tab5-ha-controls.yaml:168-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L168-L180)

### Volume Desynchronization
- Symptom: Slider on device differs from Home Assistant number entity or vice versa.
- Causes:
  - Volume changed directly in Home Assistant without device refresh.
  - Muted state causing speaker volume to be zero while system_volume holds the remembered level.
- Resolution:
  - Use number.tab5_volume_pct to set volume consistently via the single script.
  - Rely on the background interval that reconciles media_player volume back to device UI when not muted and outside the debounce window.

**Section sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-ha-controls.yaml:237-265](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L265)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

### Popup Auto-Closes Immediately After Opening from Home Assistant
- Symptom: Selecting a screen from Home Assistant appears to do nothing because the popup closes quickly.
- Cause: Idle timer may have already passed; opening via Home Assistant must mark activity to prevent auto-close.
- Resolution: The select entity already calls ui_mark_activity for non-Home targets. Verify you selected a valid target (not “—”) and that the popup is not already hidden.

**Section sources**
- [tab5-ha-controls.yaml:207-224](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L207-L224)
- [tab5-custom.h:137-164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L137-L164)

### General Issues Referenced in Troubleshooting Docs
- Black screen after software reboot: requires a boot delay for GPIO expander stability.
- Push automations gated by helper flag: ensure the active-instance helper is enabled.
- Touch service calls rejected: enable “Allow service calls” in ESPHome integration options.

**Section sources**
- [troubleshooting.md:13-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L19)
- [troubleshooting.md:23-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L29)
- [troubleshooting.md:43-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L49)

## Automation Examples
Below are conceptual examples illustrating how to use the control entities in Home Assistant. Replace entity IDs and names with your configuration.

- Set volume to 75%:
  - Action: call service number.set_value on number.tab5_volume_pct with value 75.
  - Effect: device UI updates, speaker volume is debounced and applied, HA state reflects current system volume.

- Open Calendar popup:
  - Action: call select.select_option on select.tab5_goto_screen with option “Calendrier”.
  - Effect: closes any running games, ensures main page is shown, closes all popups, opens calendar popup, marks activity to prevent auto-close, resets select to “—”.

- Return to Home dashboard:
  - Action: call select.select_option on select.tab5_goto_screen with option “Accueil”.
  - Effect: closes all popups and games, shows main page without marking activity (to allow normal forecast rotation).

- Refresh calendar data:
  - Action: call button.press on button.tab5_reload_calendar.
  - Effect: executes the same prefetch script used at boot to load current month and next month.

**Section sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-ha-controls.yaml:99-224](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L224)
- [tab5-ha-controls.yaml:226-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L226-L235)
- [automations_examples.yaml.example:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L25-L46)

## Conclusion
The Tab5 exposes two primary control surfaces to Home Assistant:
- number.tab5_volume_pct for robust, synchronized volume control via a single script.
- select.tab5_goto_screen for reliable, consistent screen navigation that mirrors on-device behavior.

Together with diagnostics and background reconciliation, these entities provide a stable remote control experience. Use the provided automation patterns and troubleshooting guidance to maintain consistency between device and Home Assistant states.