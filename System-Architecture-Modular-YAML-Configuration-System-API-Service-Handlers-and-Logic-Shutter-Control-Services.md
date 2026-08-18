# Shutter Control Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [volet_serre_tracking.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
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
This document explains the shutter control service tab5_maj_volet_etat and how it keeps the Tab5 device display synchronized with Home Assistant’s roller shutter state. It covers:
- How physical state strings (En_mouvement, Ouvert, Ferme, Partiel) update UI icons, colors, and labels
- How movement triggers a local “Stop” wake word to be armed for immediate voice stop without network latency
- The bidirectional synchronization between Home Assistant entities and device display
- Motion detection logic and its effect on audio processing capabilities

The system follows a push-only architecture: Home Assistant detects changes and pushes updates to the device via ESPHome API services; the device reacts and updates the UI accordingly.

## Project Structure
The shutter control spans two sides:
- Home Assistant side: maintains motion tracking helpers and central script that sets state labels and timing
- Device side: receives state updates via an ESPHome API service and updates LVGL UI elements and wake-word behavior

```mermaid
graph TB
HA["Home Assistant"]
Script["script.tab5_volet_action"]
Helpers["input_boolean + input_text"]
Push["Automation pushes etat_physique"]
Service["ESPHome service<br/>tab5_maj_volet_etat"]
UI["LVGL UI updates"]
MW["microWakeWord 'Stop' model"]
Cover["cover.VOTRE_VOLET"]
HA --> Script
Script --> Helpers
Script --> Cover
Helpers --> Push
Push --> Service
Service --> UI
Service --> MW
```

**Diagram sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

**Section sources**
- [volet_serre_tracking.yaml:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L1-L25)
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)

## Core Components
- Home Assistant helper script and entities:
  - Maintains motion state and final position label
  - Drives cover actions and timing
  - Exposes state string sent to device
- Device-side service handler:
  - Receives etat_physique
  - Updates UI icons/colors/text
  - Arms/disarms local “Stop” wake word based on movement
- Wake-word integration:
  - Second microWakeWord model (“Stop”) is conditionally enabled during movement
  - Voice “Stop” directly stops shutter locally when movement is detected

**Section sources**
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

## Architecture Overview
The flow begins in Home Assistant where a script manages shutter actions and timing. An automation pushes the current physical state to the device through the ESPHome service tab5_maj_volet_etat. On the device, the service handler updates the UI and toggles the local “Stop” wake word model based on movement.

```mermaid
sequenceDiagram
participant User as "User"
participant HA as "Home Assistant"
participant Script as "script.tab5_volet_action"
participant Cover as "cover.VOTRE_VOLET"
participant Auto as "Automation"
participant Dev as "ESPHome Device"
participant UI as "LVGL UI"
participant MW as "microWakeWord 'Stop'"
User->>HA : Trigger action (open/close/stop)
HA->>Script : Execute with action
alt open or close
Script->>Cover : cover.open_cover / cover.close_cover
Script->>Auto : Set input_boolean.on and input_text="En_mouvement"
Auto-->>Dev : esphome.<device>_tab5_maj_volet_etat(etat_physique="En_mouvement")
Dev->>UI : Update arrow icon, color, status text
Dev->>MW : Enable "Stop" model
Note over Dev,MW : Local "Stop" now active until movement ends
else stop
Script->>Cover : cover.stop_cover
Script->>Auto : Set input_text="Partiel"
Auto-->>Dev : esphome.<device>_tab5_maj_volet_etat(etat_physique="Partiel")
Dev->>UI : Update icon/color for partial/open/closed
Dev->>MW : Disable "Stop" model
end
Note over Script : After measured travel time, set final state ("Ouvert"/"Ferme")
Auto-->>Dev : Final state push
Dev->>UI : Update to final state
Dev->>MW : Disable "Stop" model
```

**Diagram sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

## Detailed Component Analysis

### Home Assistant Shutter Tracking and Script
- Purpose: Track motion and final state for a blind motor without position feedback
- Key elements:
  - input_boolean.volet_serre_mouvement: flags movement
  - input_text.volet_serre_etat: carries label shown on screen
  - script.tab5_volet_action: orchestrates open/close/stop with timing and state updates
- Behavior:
  - Stop: immediately stops cover, sets state to “Partiel”
  - Open/Close: starts cover, sets state to “En_mouvement”, waits measured travel time, then sets final state to “Ouvert” or “Ferme”
- Integration:
  - Automation pushes etat_physique to device via service call, using current boolean/text values

**Section sources**
- [volet_serre_tracking.yaml:27-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L27-L90)
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)

### Device Service Handler: tab5_maj_volet_etat
- Input: etat_physique string from Home Assistant
- UI updates:
  - En_mouvement: sets arrow icon to moving indicator, uses info color, sets status text to “Mouvement”
  - Non-moving states:
    - Ouvert/Partiel/open: sets open icon, success color, status text “Ouvert”
    - Ferme/closed: sets closed icon, error color, status text “Fermé”
  - Arrow direction reflects target direction when idle
- Wake-word control:
  - When etat_physique == “En_mouvement”: enables local “Stop” wake word model
  - Otherwise: disables local “Stop” wake word model

```mermaid
flowchart TD
Start(["Receive etat_physique"]) --> CheckMove{"Is 'En_mouvement'?"}
CheckMove --> |Yes| SetMoving["Set volet_en_mouvement=true<br/>Update arrow icon/info color/status"]
SetMoving --> EnableStop["Enable microWakeWord 'Stop' model"]
CheckMove --> |No| SetIdle["Set volet_en_mouvement=false<br/>Update arrow direction/dim color"]
SetIdle --> StateCheck{"State is open/partial or closed?"}
StateCheck --> |Open/Partial| ShowOpen["Set open icon/success color/status 'Ouvert'"]
StateCheck --> |Closed| ShowClosed["Set closed icon/error color/status 'Fermé'"]
EnableStop --> End(["Done"])
ShowOpen --> End
ShowClosed --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

**Section sources**
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

### Wake Word Integration: Local “Stop” During Movement
- The device declares a second wake word model “Stop” alongside the primary wake word
- It is only armed while the shutter is moving (volet_en_mouvement global set by the service handler)
- When “Stop” is detected during movement:
  - Executes local stop script for shutter
  - Calls Home Assistant script to perform cover.stop and update state
  - Provides voice feedback and visual indication
- When not moving, the “Stop” model remains disarmed to avoid unintended triggers

```mermaid
sequenceDiagram
participant MW as "microWakeWord 'Stop'"
participant Dev as "Device Logic"
participant Script as "Local shutter stop script"
participant HA as "Home Assistant"
participant UI as "UI Feedback"
MW-->>Dev : wake_word == "Stop"
alt volet_en_mouvement is true
Dev->>Script : Execute local stop
Dev->>HA : Call script.tab5_volet_action(action=stop)
Dev->>UI : Show warning/icon change
else volet_en_mouvement is false
Dev-->>MW : Ignore "Stop" unless other contexts apply
end
```

**Diagram sources**
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [tab5-api-logic.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L152-L160)

**Section sources**
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [voice_assistant.md:33-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L33-L39)

### Bidirectional State Synchronization
- Home Assistant maintains authoritative state for blind motors without feedback
- Device displays state pushed by Home Assistant via service calls
- When user interacts on device or via Home Assistant, the same script ensures both sides stay consistent
- The push-only design means the device never polls; it reacts to updates

```mermaid
graph LR
HA_State["HA state (input_boolean/text)"] --> Push["Automation push"]
Push --> Service["tab5_maj_volet_etat"]
Service --> UI_Update["UI icon/color/text"]
UI_Update --> Global["volet_en_mouvement global"]
Global --> MW_Control["Enable/Disable 'Stop' model"]
```

**Diagram sources**
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

**Section sources**
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)

## Dependency Analysis
- Home Assistant dependencies:
  - script.tab5_volet_action drives cover actions and helper entities
  - Automation pushes etat_physique to device service
- Device dependencies:
  - ESPHome API service handler updates LVGL UI and wake-word model
  - microWakeWord component provides local “Stop” detection
- Coupling:
  - Tight coupling between HA helper state and device UI via etat_physique
  - Wake-word enable/disable tightly coupled to movement state

```mermaid
graph TB
A["volet_serre_tracking.yaml"] --> B["automations_examples.yaml.example"]
B --> C["tab5-api-logic.yaml"]
C --> D["tab5-hardware.yaml"]
```

**Diagram sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

**Section sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [automations_examples.yaml.example:158-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L158-L167)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)

## Performance Considerations
- Wake-word detection runs continuously but consumes modest CPU (~5–8% on ESP32-P4), leaving headroom for UI and audio
- Local “Stop” model is only armed during movement to minimize false triggers and resource usage
- Audio gain staging prioritizes analog gain to improve signal-to-noise ratio and reduce clipping, benefiting STT accuracy
- TTS playback buffers mitigate network hiccups; avoid reducing buffer duration to prevent audible gaps

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If UI does not reflect shutter state:
  - Verify Home Assistant automation pushes etat_physique correctly
  - Ensure script.tab5_volet_action sets input_boolean and input_text as expected
- If “Stop” wake word does not work:
  - Confirm volet_en_mouvement is true during movement
  - Check that microWakeWord “Stop” model is enabled when movement starts and disabled after
- If audio quality degrades:
  - Review analog mic_gain settings and ensure digital gain_factor remains at 1
  - Avoid excessive noise suppression which can distort speech

**Section sources**
- [volet_serre_tracking.yaml:40-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml#L40-L90)
- [tab5-api-logic.yaml:80-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L160)
- [tab5-hardware.yaml:290-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L394)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

## Conclusion
The tab5_maj_volet_etat service provides robust shutter state synchronization between Home Assistant and the Tab5 device. It translates physical state strings into clear UI indicators and intelligently arms a local “Stop” wake word during movement for immediate voice control. The push-only architecture ensures efficient communication, while careful audio configuration supports reliable voice interactions. Together, these components deliver responsive, user-friendly shutter control with minimal latency and high reliability.