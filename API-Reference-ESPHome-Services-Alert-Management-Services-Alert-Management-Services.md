# Alert Management Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_alerts_dismissed_input_text.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/snippets/tab5_alerts_dismissed_input_text.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [volet_serre_tracking.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/volet_serre_tracking.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [switches_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
10. [Appendices](#appendices)

## Introduction
This document provides comprehensive API documentation for the alert management ESPHome services that power the Tab5 central rotating card system. It focuses on:
- Bulk Home Assistant alert updates via tab5_maj_alertes_ha_bulk, supporting up to 4 dismissible alerts with severity-based color coding and integration into the central rotator.
- Informational text updates via tab5_maj_info_texte, supporting multi-line text, color coding (Rouge/Orange/Blanc), and dismissal tracking using a local storage mechanism.
- Shutter status updates via tab5_maj_volet_etat, handling physical states (En_mouvement/Ouvert/Ferme/Partiel) and corresponding icon updates.
- Dismissal mechanisms using local storage and Home Assistant persistence, visual feedback patterns, and integration with wake word detection during shutter movement.
- Relationships between alerts and other system features such as planning banners and alarm scheduling.

## Project Structure
The alert system spans ESPHome service definitions, C++ UI logic, Home Assistant packages, and UI components:
- ESPHome services are declared in tab5-api-logic.yaml and route payloads to C++ functions in tab5_custom.cpp.
- Global state variables (alert flags, current panel, dismissed IDs) are defined in tab5-globals.yaml.
- Home Assistant configuration includes alert dismissal scripts, input text helpers, and automation examples.
- UI components define interactive elements (e.g., shutter controls) that integrate with alert and shutter state updates.

```mermaid
graph TB
HA["Home Assistant"] --> ESPhome["ESPHome Services<br/>tab5-api-logic.yaml"]
ESPhome --> Cpp["C++ Logic<br/>tab5_custom.cpp"]
Cpp --> Globals["Globals<br/>tab5-globals.yaml"]
Cpp --> LVGL["LVGL UI"]
HA --> Scripts["Dismiss Scripts<br/>tab5_alerts.yaml"]
LVGL --> UI["UI Components<br/>forecast_daily.yaml, switches_card.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5-globals.yaml:79-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L120)
- [tab5_alerts.yaml:16-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L85)

**Section sources**
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5_custom.cpp:780-979](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L979)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)

## Core Components
The core components include:
- **tab5_maj_alertes_ha_bulk**: Processes bulk alert payloads, updates up to 4 alert slots, applies color coding based on severity, and integrates with the central rotator.
- **tab5_maj_info_texte**: Updates informational text in the central card area, supports multi-line text, color coding, and dismissal tracking.
- **tab5_maj_volet_etat**: Handles shutter status updates, manages physical states, and updates icons accordingly.
- **Dismissal Mechanisms**: Use local storage (tab5_dismissed_local) and Home Assistant input_text.tab5_alerts_dismissed for persistent dismissal tracking.
- **Wake Word Integration**: Enables/disables wake word models during shutter movement for immediate stop commands.

**Section sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)
- [tab5-api-logic.yaml:375-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L385)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_custom.cpp:962-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1010)

## Architecture Overview
The alert management system follows a push-based architecture where Home Assistant sends updates to ESPHome services, which then update the UI through C++ functions. The central rotating card system manages visibility and transitions between different panels (planning, rain forecast, weather alerts, info panel, and HA alerts).

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESPhome as "ESPHome Service"
participant Cpp as "C++ Logic"
participant UI as "LVGL UI"
HA->>ESPhome : tab5_maj_alertes_ha_bulk(payload)
ESPhome->>Cpp : parse_and_update_ha_alerts_bulk()
Cpp->>Cpp : Process payload, apply colors
Cpp->>UI : Update alert slots 0-3
Cpp->>UI : Sync central panel visibility
UI-->>HA : User interaction (dismiss)
HA->>ESPhome : script.tab5_dismiss_alert(alert_id)
ESPhome->>Cpp : Update dismissed list
```

**Diagram sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

## Detailed Component Analysis

### tab5_maj_alertes_ha_bulk - Bulk Alert Updates
This service processes bulk alert payloads containing up to 4 alert entries. Each entry consists of three pipe-delimited fields: alert ID, color/severity code, and display text. Alerts are displayed in dedicated slots within the central rotating card system.

#### Payload Format
- Maximum 4 alert entries per payload
- Entry format: `alert_id|color_code|display_text`
- Entries separated by semicolons
- Example: `update.home_assistant_core_update|Rouge|Update available;binary_sensor.problem|Orange|System issue`

#### Color Coding System
- Rouge (Red): Critical alerts requiring immediate attention
- Orange: Warning-level alerts
- Blanc (White): Informational alerts
- Colors are applied based on severity codes in the payload

#### Dismissal Mechanism
- Each alert has a unique ID stored in ha_alert_id_0..3 globals
- Tapping an alert triggers dismissal through local storage (tab5_dismissed_local)
- Persistent dismissal tracked in Home Assistant's input_text.tab5_alerts_dismissed
- Dismissed alerts remain hidden until new content is pushed

```mermaid
flowchart TD
Start([Service Call]) --> ParsePayload["Parse Payload<br/>Split by ';'"]
ParsePayload --> CheckLimit{"Entries <= 4?"}
CheckLimit --> |No| Truncate["Truncate to 4 entries"]
CheckLimit --> |Yes| ProcessEntry["Process Each Entry"]
ProcessEntry --> SplitFields["Split by '|'"]
SplitFields --> ValidateFields{"Valid Fields?"}
ValidateFields --> |No| SkipEntry["Skip Entry"]
ValidateFields --> |Yes| ApplyColor["Apply Color Based on Severity"]
ApplyColor --> UpdateSlot["Update Alert Slot"]
UpdateSlot --> CheckDismissed{"ID in Dismissed List?"}
CheckDismissed --> |Yes| HideAlert["Hide Alert"]
CheckDismissed --> |No| ShowAlert["Show Alert"]
ShowAlert --> NextEntry["Next Entry"]
HideAlert --> NextEntry
NextEntry --> End([Complete])
```

**Diagram sources**
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)

**Section sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5-globals.yaml:88-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L88-L111)

### tab5_maj_info_texte - Informational Text Updates
This service updates the central card area with informational text that can be either multi-line calendar recaps or single-line weather alerts. It supports color coding and dismissal tracking.

#### Text Processing
- Multi-line text support with newline characters
- Automatic font selection based on line count (large vs small fonts)
- UTF-8 normalization for proper character display
- Inline color markup support using LVGL recolor syntax

#### Color Coding
- Rouge (Red): Critical weather alerts or urgent information
- Orange: Warning-level information
- Blanc (White): Standard informational content
- Colors applied based on couleur parameter

#### Weather-Specific Dismissal Tracking
- meteo_id parameter enables weather-specific dismissal
- Dismissed weather alerts persist across device restarts
- Local storage (tab5_dismissed_local) tracks dismissed items
- Home Assistant synchronization for cross-device consistency

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Service as "tab5_maj_info_texte"
participant Cpp as "update_info_text_ui"
participant UI as "Central Card"
HA->>Service : texte, couleur, meteo_id
Service->>Cpp : Process text and color
Cpp->>Cpp : Normalize UTF-8 text
Cpp->>Cpp : Check if multi-line
Cpp->>UI : Set appropriate font size
Cpp->>UI : Apply color coding
Cpp->>UI : Check dismissal status
alt Not dismissed
UI->>UI : Display text with animation
else Already dismissed
UI->>UI : Keep hidden
end
```

**Diagram sources**
- [tab5-api-logic.yaml:375-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L385)
- [tab5_custom.cpp:962-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1010)

**Section sources**
- [tab5-api-logic.yaml:375-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L385)
- [tab5_custom.cpp:962-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1010)

### tab5_maj_volet_etat - Shutter Status Updates
This service handles roller shutter status updates with physical state management and visual feedback.

#### Physical State Handling
- En_mouvement: Shutter is currently moving (animated arrow icon, INFO color)
- Ouvert: Shutter is fully open (up arrow icon, SUCCESS color)
- Ferme: Shutter is fully closed (down arrow icon, ERROR color)
- Partiel: Shutter is partially open (up arrow icon, SUCCESS color)
- open/closed: Legacy state support for compatibility

#### Visual Feedback Patterns
- Arrow direction changes based on target position (open/closed)
- Color coding reflects operational state (INFO for movement, SUCCESS for open, ERROR for closed)
- State labels update synchronously with icon changes
- Movement indicators provide real-time feedback during operation

#### Wake Word Integration During Movement
- micro_wake_word.stop model enabled when volet_en_mouvement = true
- Voice command "Stop" immediately halts shutter movement
- Model disabled when movement completes
- Provides low-latency voice control without network round-trips

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Moving : "En_mouvement"
Moving --> Open : "Ouvert/open"
Moving --> Closed : "Ferme/closed"
Moving --> Partial : "Partiel"
Open --> Idle : "Target reached"
Closed --> Idle : "Target reached"
Partial --> Idle : "Target reached"
note right of Moving : "Wake word 'Stop' enabled<br/>Arrow animated<br/>INFO color"
note right of Open : "Up arrow icon<br/>SUCCESS color"
note right of Closed : "Down arrow icon<br/>ERROR color"
```

**Diagram sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)
- [tab5-hardware.yaml:332-362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L332-L362)

**Section sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)
- [tab5-globals.yaml:21-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L21-L26)

### Dismissal Mechanisms and Local Storage
The system implements a two-tier dismissal mechanism combining local device storage with Home Assistant persistence.

#### Local Storage (tab5_dismissed_local)
- String-based storage of dismissed alert IDs
- Pruned automatically when alerts are refreshed
- Immediate effect on UI display
- Survives device restarts through ESPHome global persistence

#### Home Assistant Persistence (input_text.tab5_alerts_dismissed)
- Centralized dismissal tracking across multiple devices
- Automated cleanup of obsolete entries
- Synchronization with local storage
- Supports special IDs like 'ha:unavailable' and 'meteo:level'

#### Dismissal Flow
1. User taps alert banner on device
2. Device calls script.tab5_dismiss_alert with alert_id
3. Home Assistant updates input_text entity
4. Automation triggers screen refresh
5. Device receives updated payload with dismissed alerts filtered out

```mermaid
flowchart TD
Tap["User Taps Alert"] --> LocalCheck{"Local Dismissed?"}
LocalCheck --> |Yes| Hide["Hide Alert Immediately"]
LocalCheck --> |No| Show["Show Alert"]
Hide --> Persist["Persist to HA"]
Persist --> Refresh["Trigger Refresh"]
Refresh --> Filter["Filter Dismissed Alerts"]
Filter --> Update["Update UI"]
```

**Diagram sources**
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

**Section sources**
- [tab5_alerts.yaml:16-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L85)
- [tab5_globs.yaml:118-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L118-L120)

### Integration with Planning Banners and Alarm Scheduling
Alerts integrate with other system features through shared global state and event-driven updates.

#### Planning Banner Integration
- Planning banners are derived locally from forecast data after tab5_maj_previsions_jours_bulk
- No separate push required for planning content
- Planning lines update automatically when forecast data changes
- Integration ensures consistent timing information across all displays

#### Alarm Scheduling Integration
- Alarm scheduling uses forecast data to calculate next alarm times
- Invalidated when planning data changes via alarm_invalidate()
- Ensures alarm calculations use current planning information
- Prevents stale alarm schedules after planning updates

#### Central Panel Coordination
- All panels share common visibility logic through sync_central_panel_visibility()
- Active panel tracking prevents conflicts between different content types
- Rotation logic prioritizes active content over passive planning display
- Smooth transitions between different content types

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-custom.cpp:643-662](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L643-L662)

## Dependency Analysis
The alert system has well-defined dependencies between components:

```mermaid
graph LR
subgraph "Home Assistant Layer"
HA_Automations["Automations"]
HA_Scripts["Dismiss Scripts"]
HA_InputText["input_text Entity"]
end
subgraph "ESPHome Layer"
ESPhome_Services["API Services"]
Cpp_Library["C++ Library"]
Globals["Global Variables"]
end
subgraph "UI Layer"
LVGL_Renderer["LVGL Renderer"]
UI_Components["UI Components"]
end
HA_Automations --> ESPhome_Services
HA_Scripts --> HA_InputText
ESPhome_Services --> Cpp_Library
Cpp_Library --> Globals
Cpp_Library --> LVGL_Renderer
LVGL_Renderer --> UI_Components
HA_InputText --> ESPhome_Services
```

**Diagram sources**
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)

**Section sources**
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)

## Performance Considerations
The alert system is optimized for performance through several mechanisms:

- **Payload Size Limits**: Maximum 1024 bytes for alert payloads to prevent memory issues
- **Efficient Parsing**: Direct string parsing without complex object creation
- **Selective Updates**: Only visible panels are updated during refresh cycles
- **Batch Processing**: Multiple alerts processed in single service call
- **Smart Dismissal**: Local storage reduces unnecessary network requests
- **State Caching**: Previous alert IDs cached to detect new alerts efficiently

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their solutions:

### Alerts Not Appearing
- Verify payload format matches expected structure (id|color|text)
- Check that alert IDs are unique and not already dismissed
- Ensure payload length doesn't exceed 1024 bytes
- Confirm Home Assistant entities exist and have correct states

### Dismissal Not Working
- Check local storage (tab5_dismissed_local) for corrupted entries
- Verify Home Assistant input_text entity is properly configured
- Ensure dismissal scripts are triggered correctly
- Check for duplicate alert IDs causing conflicts

### Shutter Status Issues
- Verify volet_en_mouvement global state updates correctly
- Check that wake word models are enabled/disabled appropriately
- Confirm shutter control scripts receive correct action parameters
- Validate icon updates match expected state transitions

### Color Coding Problems
- Ensure color codes match expected values (Rouge/Orange/Blanc)
- Check UTF-8 encoding for proper character display
- Verify LVGL recolor markup is properly formatted
- Test with known working payloads to isolate issues

**Section sources**
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_alerts.yaml:135-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L135-L172)

## Conclusion
The alert management system provides a robust, scalable solution for displaying and managing alerts across the Tab5 interface. Through careful design of payload formats, dismissal mechanisms, and integration points, it delivers a seamless user experience while maintaining high performance and reliability. The system's modular architecture allows for easy extension and modification while preserving backward compatibility.

Key strengths include:
- Efficient bulk processing of multiple alerts
- Sophisticated dismissal tracking with both local and persistent storage
- Seamless integration with the central rotating card system
- Robust error handling and validation
- Support for various alert types and severity levels

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### A. Complete API Reference

#### tab5_maj_alertes_ha_bulk
- **Purpose**: Update up to 4 Home Assistant alerts in the central rotating card
- **Parameters**: 
  - payload: string (format: "id|color|text;id|color|text;...")
- **Behavior**: Parses payload, applies color coding, updates alert slots, syncs with central panel

#### tab5_maj_info_texte  
- **Purpose**: Update informational text in central card area
- **Parameters**:
  - texte: string (supports multi-line with \n)
  - couleur: string (Rouge/Orange/Blanc)
  - meteo_id: string (for weather-specific dismissal tracking)
- **Behavior**: Processes text, applies formatting, manages dismissal state

#### tab5_maj_volet_etat
- **Purpose**: Update roller shutter status and visual indicators
- **Parameters**:
  - etat_physique: string (En_mouvement/Ouvert/Ferme/Partiel/open/closed)
- **Behavior**: Updates icons, colors, and wake word model state

**Section sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)
- [tab5-api-logic.yaml:375-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L385)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)

### B. Example Implementations

#### Alert Payload Construction
```
# Single alert example
update.home_assistant_core_update|Rouge|Update available

# Multiple alerts example  
update.home_assistant_core_update|Rouge|Update available;binary_sensor.problem|Orange|System issue;sensor.temperature|Blanc|Temperature normal

# With custom text
device.light_living_room|Orange|Light left on;window.sensor_kitchen|Red|Window open
```

#### Dismissal Script Usage
```yaml
# Dismiss a specific alert
service: script.tab5_dismiss_alert
data:
  alert_id: "update.home_assistant_core_update"

# Dismiss weather alert
service: script.tab5_dismiss_alert  
data:
  alert_id: "meteo:orange"
```

**Section sources**
- [automations_examples.yaml.example:307-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L307-L329)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)