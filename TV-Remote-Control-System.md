# TV Remote Control System

<cite>
**Referenced Files in This Document**
- [tv_remote_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml)
- [tab5_tv.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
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
This document explains the full-screen Samsung IR remote control interface implemented for the M5Stack Tab5 HMI and its integration with Home Assistant. It covers the popup UI layout, button behavior, command routing through Home Assistant remote services, application launching via a REST endpoint on the TV, entity mapping, configuration customization, visual feedback, error handling, and reliability considerations for IR-based control.

The system provides:
- A fullscreen modal popup with power, navigation pad, volume controls (including mute), channel/source selection, playback controls, and app shortcuts.
- Two distinct control paths:
  - Direct IR commands to the TV via Home Assistant remote services.
  - Application launching via a Home Assistant script that performs a REST POST to the TV’s Tizen API.

## Project Structure
The TV remote feature spans two layers:
- Device-side LVGL UI defined in YAML components that call Home Assistant services when buttons are pressed.
- Home Assistant configuration that maps short app names to Tizen application IDs and sequences IR keypresses for physical inputs.

```mermaid
graph TB
Tab5["M5Stack Tab5<br/>LVGL UI"] --> HA["Home Assistant"]
HA --> Remote["remote.* services"]
HA --> Script["script.tab5_tv_app"]
Script --> REST["REST POST to TV Tizen API"]
Script --> IRSeq["IR sequence via remote.send_command"]
Remote --> TV["Samsung TV"]
REST --> TV
```

**Diagram sources**
- [tv_remote_popup.yaml:70-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L70-L118)
- [tv_remote_popup.yaml:158-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L158-L245)
- [tv_remote_popup.yaml:353-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L353-L414)
- [tv_remote_popup.yaml:442-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L442-L527)
- [tab5_tv.yaml:47-55](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L55)
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

**Section sources**
- [tv_remote_popup.yaml:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L1-L20)
- [tab5_tv.yaml:1-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L1-L45)
- [README.md:98-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L98-L99)

## Core Components
- Fullscreen TV remote popup:
  - Power toggle, Source, Menu on the left column.
  - Directional pad (Up/Down/Left/Right) and OK in the center circular area.
  - Playback row below the pad: Play, Pause, Return, Home.
  - Volume rocker on the right with Mute at the center.
  - Bottom shortcut row: Netflix, Prime, YouTube, CANAL+, PC.
- Home Assistant script and REST command:
  - Maps short app names to Tizen application IDs.
  - Handles TV power state before launching apps.
  - Uses IR sequences to navigate to physical inputs reliably.

Key behaviors:
- Physical IR keys use `remote.send_command` or `remote.toggle` against the configured remote entity.
- App launches use `script.tab5_tv_app`, which either POSTs to the TV’s Tizen API or sends an IR sequence for physical inputs.

**Section sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

## Architecture Overview
The system uses two separate control paths to avoid known limitations on newer Samsung firmware:
- Path 1: Direct IR commands via Home Assistant remote services for standard TV functions (power, navigation, volume, mute, source/menu).
- Path 2: Application launching via a Home Assistant script that performs a REST POST to the TV’s Tizen API using verified application IDs. For physical inputs (e.g., PC), it navigates via IR key sequences rather than relying on unreliable source switching.

```mermaid
sequenceDiagram
participant User as "User"
participant Tab5 as "Tab5 Popup"
participant HA as "Home Assistant"
participant R as "remote.*"
participant S as "script.tab5_tv_app"
participant T as "TV (Tizen)"
User->>Tab5 : Press button
alt IR command (power, nav, vol, mute, etc.)
Tab5->>HA : service call remote.send_command / remote.toggle
HA->>R : Send IR key(s)
R-->>T : Transmit IR
else App launch (Netflix, Prime, YouTube, CANAL+)
Tab5->>HA : service call script.tab5_tv_app(app)
HA->>S : Execute script
S->>T : REST POST to Tizen API
else Physical input (PC)
Tab5->>HA : service call script.tab5_tv_app(app="pc")
HA->>S : Execute script
S->>R : Send IR sequence (KEY_SOURCE + navigations + ENTER)
R-->>T : Transmit IR sequence
end
```

**Diagram sources**
- [tv_remote_popup.yaml:70-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L70-L118)
- [tv_remote_popup.yaml:158-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L158-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:353-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L353-L414)
- [tv_remote_popup.yaml:442-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L442-L527)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

## Detailed Component Analysis

### Popup UI Layout and Interaction
- Left column:
  - Power toggle via `remote.toggle`.
  - Source via `remote.send_command` with KEY_SOURCE.
  - Menu via `remote.send_command` with KEY_MENU.
- Center:
  - Directional pad (Up/Down/Left/Right) and OK via `remote.send_command`.
- Playback row:
  - Play, Pause, Return, Home via `remote.send_command`.
- Right column:
  - Volume Up/Down and Mute via `remote.send_command`.
- Bottom row:
  - Shortcuts to apps via `script.tab5_tv_app` with short names: netflix, prime, youtube, canal, pc.

Visual feedback:
- Buttons have pressed states with background opacity changes for tactile feedback.
- Icons and labels provide clear affordances for touch interaction.

Touch optimization:
- Large button sizes and spacing ensure comfortable tapping.
- The directional pad is centered within a large circular area; transport controls are placed below for easy reach.
- Volume rocker includes a dedicated mute button between up/down for intuitive operation.

**Section sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)

### Home Assistant Integration and Command Routing
- Entity mapping:
  - The remote entity used by the popup is configured in user entities.
  - The media player entity used for power checks is also mapped in user entities.
- Service calls:
  - IR commands are sent via `remote.send_command` or toggled via `remote.toggle`.
  - App launches go through `script.tab5_tv_app`, which resolves short names to Tizen application IDs and issues a REST POST to the TV.
- Physical input navigation:
  - For PC, the script sends a reliable sequence of IR keys to open the source menu and select the desired input.

Configuration highlights:
- REST command definition for launching apps via HTTP POST.
- Script variables map short names to verified application IDs.
- Conditional logic ensures the TV is powered on before launching apps.
- Delayed IR sequences prevent missed keypresses during source navigation.

**Section sources**
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)
- [tab5_tv.yaml:47-55](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L55)
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

### Application Launching Flow
```mermaid
flowchart TD
Start(["Button press: App shortcut"]) --> CallScript["Call script.tab5_tv_app(app)"]
CallScript --> CheckPower{"TV off?"}
CheckPower --> |Yes| TurnOn["Turn on TV"]
TurnOn --> WaitReady["Wait until TV is not off"]
WaitReady --> Proceed["Proceed to launch"]
CheckPower --> |No| Proceed
Proceed --> ResolveApp{"Is app_id known?"}
ResolveApp --> |Yes| PostREST["POST to Tizen API"]
ResolveApp --> |No| NavigateInput{"Physical input?"}
NavigateInput --> |Yes| SendSequence["Send IR sequence"]
NavigateInput --> |No| Stop["Do nothing"]
PostREST --> End(["Done"])
SendSequence --> End
Stop --> End
```

**Diagram sources**
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

### Error Handling and Reliability Considerations
Known limitations addressed by design:
- `media_player.select_source` cannot launch apps on this TV model; only TV and HDMI are valid sources.
- `media_player.play_media` with type app fails silently on newer firmware due to disabled WebSocket commands.
- Reliable method: REST POST to Tizen API for apps; IR sequences for physical inputs.

Operational safeguards:
- Script validates whether the requested app exists before attempting to launch.
- If the TV is off, it powers on and waits for readiness before sending commands.
- IR sequences include delays to ensure the TV processes each keypress correctly.

Failure modes:
- Unknown app name results in no action instead of issuing invalid requests.
- Network connectivity issues to the TV will cause REST POST failures; verify IP address and network stability.
- IR command failures may occur if line-of-sight is blocked or IR emitter is unavailable; check remote entity availability.

**Section sources**
- [tab5_tv.yaml:10-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L10-L45)
- [tab5_tv.yaml:131-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L131-L177)

## Dependency Analysis
The TV remote feature depends on:
- LVGL UI component definitions that trigger Home Assistant service calls.
- Home Assistant entities for the remote and media player.
- A REST command and script to handle app launching and IR sequences.

```mermaid
graph LR
UI["Popup UI"] --> HA["Home Assistant"]
HA --> RemoteEntity["remote.samsung_s95ba_55_tv"]
HA --> MediaPlayerEntity["media_player.samsung_s95ba_55_tv"]
HA --> Script["script.tab5_tv_app"]
Script --> RESTCmd["rest_command.tab5_tv_lancer_app"]
RESTCmd --> TV["Samsung TV"]
Script --> IRSeq["remote.send_command"]
IRSeq --> TV
```

**Diagram sources**
- [tv_remote_popup.yaml:70-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L70-L118)
- [tv_remote_popup.yaml:442-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L442-L527)
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

## Performance Considerations
- UI responsiveness:
  - Button pressed states provide immediate visual feedback without heavy rendering.
  - Modal popup uses transparent backgrounds and minimal widgets to keep rendering efficient.
- Network efficiency:
  - App launching uses a single REST POST per request.
  - IR sequences are batched with appropriate delays to avoid overwhelming the TV.
- Power management:
  - The script ensures the TV is powered on before launching apps to prevent silent failures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- App does not launch:
  - Verify the app ID mapping in the script configuration.
  - Ensure the TV IP address is correct and reachable.
  - Confirm the TV is powered on; the script handles power-on but may need additional wait time if the network stack is slow.
- IR commands not working:
  - Check that the remote entity is available and connected.
  - Ensure line-of-sight to the TV’s IR receiver or that the IR emitter is functioning.
  - Verify that the correct key codes are being sent for your TV model.
- Source selection unreliable:
  - Use the provided IR sequence for physical inputs instead of direct source switching.
  - Adjust the number of KEY_RIGHT presses in the script if the input order changes due to cable reconfiguration.

Verification steps:
- Test REST endpoint directly from a host machine to confirm app availability.
- Monitor Home Assistant logs for errors when calling remote services or scripts.
- Validate entity IDs in user entities match your environment.

**Section sources**
- [tab5_tv.yaml:10-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L10-L45)
- [tab5_tv.yaml:131-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L131-L177)
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)

## Conclusion
The TV remote control system provides a robust, user-friendly interface for controlling a Samsung TV through the M5Stack Tab5. By separating IR commands from application launching and leveraging verified Tizen application IDs, it avoids known firmware limitations and ensures reliable operation. The modular configuration allows easy customization for different TV models and input setups, while thoughtful UI design enhances usability for touch interactions. With proper entity mapping and troubleshooting procedures, users can confidently manage their TV experience from a centralized home automation dashboard.

[No sources needed since this section summarizes without analyzing specific files]