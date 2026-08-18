# TV Remote Control Popup

<cite>
**Referenced Files in This Document**
- [tv_remote_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml)
- [tab5_tv.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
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
This document explains the full-screen TV remote control popup that provides Samsung TV integration via Home Assistant services. It covers the on-screen layout (power, volume, channel/source, input selection, navigation), the IR command mapping system, service call automation for launching apps and switching inputs, and how the UI integrates with Home Assistant media player entities. It also includes troubleshooting guidance for IR signal issues and TV connectivity problems.

## Project Structure
The TV remote popup is implemented as a LVGL modal overlay composed from YAML definitions, integrated into the main UI through the LVGL configuration. The Home Assistant backend handles app launching and input switching using REST commands and scripts.

```mermaid
graph TB
UI["LVGL UI<br/>tab5-lvgl.yaml"] --> Popup["TV Remote Popup<br/>tv_remote_popup.yaml"]
Popup --> HA_Services["Home Assistant Services<br/>remote.send_command / remote.toggle"]
Popup --> AppScript["App Launcher Script<br/>script.tab5_tv_app"]
AppScript --> REST["REST Command to Tizen API<br/>rest_command.tab5_tv_lancer_app"]
AppScript --> MediaPlayer["Media Player Entity<br/>media_player.samsung_s95ba_55_tv"]
HA_Services --> RemoteEntity["Remote Entity<br/>remote.samsung_s95ba_55_tv"]
```

**Diagram sources**
- [tab5-lvgl.yaml:311-328](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L311-L328)
- [tv_remote_popup.yaml:21-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L528)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)

**Section sources**
- [tab5-lvgl.yaml:311-328](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L311-L328)
- [tv_remote_popup.yaml:21-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L528)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)

## Core Components
- Full-screen modal popup with three-column grid and bottom shortcut row.
- Left column: Power toggle, Source, Menu.
- Center column: Directional ring (Up/Down/Left/Right + OK) and transport row (Play/Pause/Return/Home).
- Right column: Volume rocker (Vol Up, Mute, Vol Down).
- Bottom row: Shortcuts to apps and inputs (Netflix, Prime, YouTube, CANAL+, PC).

All button actions call Home Assistant services:
- Physical key presses use `remote.send_command` or `remote.toggle` against the configured remote entity.
- App shortcuts call `script.tab5_tv_app`, which maps short names to Tizen app IDs and performs a REST POST to the TV’s Tizen API.

**Section sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

## Architecture Overview
The popup triggers two distinct flows:

1. Direct IR control flow:
   - Button press → Home Assistant service `remote.send_command` or `remote.toggle` → Samsung TV receives IR commands via the core samsungtv remote integration.

2. Application launch flow:
   - Button press → Home Assistant script `script.tab5_tv_app` → REST POST to Tizen API endpoint → TV launches the requested app. If the TV is off, the script turns it on first and waits for network stack readiness.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Popup UI"
participant HA as "Home Assistant"
participant Script as "script.tab5_tv_app"
participant REST as "Tizen REST API"
participant MP as "Media Player"
participant Remote as "Remote Entity"
User->>UI : Tap app shortcut
UI->>HA : Call script.tab5_tv_app(app)
HA->>MP : Turn on if off (optional)
HA->>Script : Resolve app_id or sequence
alt App ID present
Script->>REST : POST /api/v2/applications/{app_id}
REST-->>Script : 200/404 response
else Sequence present
Script->>Remote : Send KEY_* sequence with delay
Remote-->>Script : Commands dispatched
end
```

**Diagram sources**
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

**Section sources**
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

## Detailed Component Analysis

### Layout and Controls
- Three-column responsive grid optimized for large touch targets on a TV-facing device.
- Central directional ring with tactile-friendly spacing; transport controls placed below the ring for clarity.
- Volume rocker with mute at center for quick access.
- Bottom row provides one-tap access to frequently used apps and inputs.

```mermaid
flowchart TD
Start(["Open TV Remote Popup"]) --> LeftCol["Left Column<br/>Power / Source / Menu"]
Start --> CenterCol["Center Column<br/>D-Pad + Transport"]
Start --> RightCol["Right Column<br/>Volume Rocker"]
Start --> BottomRow["Bottom Row<br/>App/Input Shortcuts"]
LeftCol --> Actions["Call remote.send_command / remote.toggle"]
CenterCol --> Actions
RightCol --> Actions
BottomRow --> AppScript["Call script.tab5_tv_app"]
```

**Diagram sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)

**Section sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)

### IR Command Mapping System
- All physical keys map to standard KEY_* commands sent via `remote.send_command`.
- Examples include power toggle, source/menu navigation, directional keys, OK, play/pause, return/home, volume up/down, and mute.
- These commands are routed through the configured remote entity bound to the Samsung TV integration.

```mermaid
flowchart TD
Press["Button Pressed"] --> Map["Map to KEY_* Command"]
Map --> Service["Call remote.send_command(entity, command)"]
Service --> TV["Samsung TV receives IR command"]
```

**Diagram sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)

**Section sources**
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:259-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L259-L334)
- [tv_remote_popup.yaml:345-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L345-L414)

### Service Call Automation for Apps and Inputs
- App shortcuts call `script.tab5_tv_app`, which:
  - Maps short names (e.g., netflix, prime, youtube, canal) to verified Tizen app IDs.
  - Performs a REST POST to the TV’s Tizen API to launch the app.
  - Ensures the TV is powered on before sending commands.
- Input switching uses sequences of KEY_* commands to navigate the TV’s source menu reliably.

```mermaid
sequenceDiagram
participant UI as "Popup UI"
participant HA as "Home Assistant"
participant Script as "script.tab5_tv_app"
participant REST as "Tizen REST API"
participant Remote as "Remote Entity"
UI->>HA : script.tab5_tv_app(app="netflix")
HA->>Script : Resolve app_id
Script->>REST : POST /api/v2/applications/{app_id}
REST-->>Script : Success/Failure
Note over Script : If unknown app, no action taken
```

**Diagram sources**
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

### Real-Time TV State Synchronization
- The popup relies on Home Assistant media player and remote entities to reflect TV state indirectly.
- When launching apps or switching inputs, the script checks the media player state and powers on the TV if needed, waiting for network readiness before proceeding.
- For direct IR control, commands are sent immediately without polling TV state.

```mermaid
flowchart TD
CheckState{"Is TV Off?"}
Start(["Launch App/Source"]) --> CheckState
CheckState --> |Yes| TurnOn["Turn On TV"]
TurnOn --> Wait["Wait for Network Ready"]
Wait --> Proceed["Proceed with Action"]
CheckState --> |No| Proceed
```

**Diagram sources**
- [tab5_tv.yaml:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L136-L150)

**Section sources**
- [tab5_tv.yaml:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L136-L150)

### Integration with Home Assistant Media Player Entities
- The popup references the remote entity via a configurable variable (`entity_tv_remote`).
- The media player entity is used by the script to check power state and turn on the TV when necessary.
- Both entities are defined in user configuration for easy adaptation to different setups.

**Section sources**
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)
- [tab5_tv.yaml:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L136-L150)

## Dependency Analysis
- UI layer depends on LVGL configuration to open/close the popup.
- Popup buttons depend on Home Assistant services and scripts.
- Scripts depend on REST commands and remote entities.
- Configuration variables centralize entity IDs for flexibility across deployments.

```mermaid
graph LR
LVGL["tab5-lvgl.yaml"] --> Popup["tv_remote_popup.yaml"]
Popup --> HA["Home Assistant Services"]
HA --> Script["tab5_tv.yaml"]
Script --> REST["REST Command"]
Script --> Remote["Remote Entity"]
Script --> Media["Media Player Entity"]
```

**Diagram sources**
- [tab5-lvgl.yaml:311-328](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L311-L328)
- [tv_remote_popup.yaml:21-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L528)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)

**Section sources**
- [tab5-lvgl.yaml:311-328](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L311-L328)
- [tv_remote_popup.yaml:21-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L528)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)

## Performance Considerations
- Large touch targets and clear visual hierarchy improve usability on TV screens.
- Delays between IR commands ensure reliable navigation through the TV’s source menu.
- Avoiding unreliable methods (like `media_player.play_media` with type `app`) prevents silent failures and improves responsiveness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### IR Signal Issues
- Verify the remote entity is correctly configured and reachable.
- Ensure IR blaster or network-based remote integration is properly set up for your Samsung TV model.
- Test individual KEY_* commands via Home Assistant to confirm IR transmission.

**Section sources**
- [user_entities.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L8-L10)
- [tv_remote_popup.yaml:69-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L69-L118)

### TV Connectivity Problems
- Confirm the TV’s IP address is stable and accessible.
- Use the REST endpoint to verify app availability and status.
- If the TV is off, the script will attempt to power it on; ensure network stack initialization completes before sending commands.

**Section sources**
- [tab5_tv.yaml:31-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L31-L41)
- [tab5_tv.yaml:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L136-L150)

### App Launch Failures
- Validate app IDs in the script configuration against the TV’s installed applications.
- Use the REST endpoint to test app existence and running state.
- Avoid deprecated methods like `media_player.select_source` for app launching.

**Section sources**
- [tab5_tv.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L85)
- [tab5_tv.yaml:152-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L152-L160)

### Input Switching Issues
- Use the provided KEY_* sequences for reliable source navigation.
- Adjust right-key counts if cable connections change or devices are added/removed.
- Avoid relying on `select_source` for specific HDMI ports due to inconsistent behavior.

**Section sources**
- [tab5_tv.yaml:86-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L86-L126)
- [tab5_tv.yaml:161-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L161-L176)

## Conclusion
The TV remote control popup provides an intuitive, full-screen interface for controlling Samsung TVs through Home Assistant. It combines direct IR commands for navigation and basic controls with a robust app launcher that leverages the TV’s Tizen API. The design prioritizes usability on TV screens, while the backend ensures reliability through careful state management and error handling. With proper configuration and troubleshooting, users can seamlessly control their TV experience from the Tab5 interface.

[No sources needed since this section summarizes without analyzing specific files]