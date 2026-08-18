# User Entity Mappings

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [installation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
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
This document explains how to customize the Tab5 interface for your Home Assistant installation using user entity mappings. It covers:
- The YAML structure for defining custom entities, including lights, climate devices, sensors, switches, and system controls.
- How substitutions are loaded at build time and propagated into the ESPHome configuration.
- How the boot sequence integrates with Home Assistant and uses these mapped entities.
- Security guidance for sensitive data such as Wi-Fi credentials and API keys.
- Troubleshooting steps for entity resolution errors and connection issues.

The goal is to help you adapt the Tab5 dashboard to your specific Home Assistant environment without modifying core firmware files.

## Project Structure
At a high level:
- The main entry point includes your per-installation entity mappings via ESPHome substitutions.
- A public example file shows all supported mapping keys.
- Your production mapping file is gitignored and holds your real Home Assistant entity IDs.
- The boot sequence initializes hardware, waits for Home Assistant API connectivity, and starts background tasks that rely on these mappings.

```mermaid
graph TB
A["Entry Point<br/>tab5-ha-hmi.yaml"] --> B["Substitutions Include<br/>!include Tab5/user_entities.yaml"]
B --> C["User Entities File<br/>Tab5/user_entities.yaml"]
A --> D["Packages<br/>UI, Hardware, Scripts, etc."]
A --> E["Boot Sequence<br/>on_boot handlers"]
E --> F["Wait for HA API<br/>api.connected()"]
E --> G["Start Background Tasks<br/>scripts, globals, LVGL"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [installation.md:34-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L34-L65)
- [architecture.md:19-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L27)

## Core Components
- User entity mappings file: defines substitution keys and their corresponding Home Assistant entity IDs.
- Entry point: loads substitutions and composes the full ESPHome configuration from packages.
- Boot sequence: initializes display/audio, connects to Home Assistant, and triggers scripts that use the mapped entities.

Key responsibilities:
- Mapping file: one key per UI feature or sensor group; values are actual Home Assistant entity IDs.
- Entry point: centralizes inclusion of the mapping file and orchestrates boot behavior.
- Packages: consume the substitution keys throughout UI components and scripts.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

## Architecture Overview
The Tab5 uses a push-only architecture. Home Assistant pushes updates to the device via ESPHome services. The device never polls for state. Your entity mappings define which Home Assistant entities drive each part of the UI.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant UI as "LVGL UI"
participant BOOT as "Boot Sequence"
BOOT->>ESP : Initialize hardware (display, audio)
BOOT->>ESP : Wait for api.connected()
ESP-->>BOOT : Connected or timeout
BOOT->>HA : Publish event esphome.tab5_connected
BOOT->>ESP : Start scripts and set globals
HA-->>ESP : Push updates via tab5_maj_* services
ESP->>UI : Update widgets based on payloads
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [architecture.md:11-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L15)

## Detailed Component Analysis

### User Entity Mappings: YAML Structure
The mappings file is a simple key-value list where each key represents a UI feature or sensor group, and each value is a Home Assistant entity ID. The example file documents all supported keys and categories.

Supported categories include:
- Trackers and remotes: PC/TV presence and TV remote control.
- Lights: bedroom, living room, office lighting.
- Climate: thermostat or HVAC entity.
- Voice assistant pipeline selection.
- System console flags and automations: primary active flag and screen refresh automation.
- Temperature and humidity sensors: room-level readings.
- Plant sensors: up to five soil moisture sensors and detailed metrics (conductivity, illuminance, temperature, battery).
- Weather layout sizing tokens: cell width, height, and Y offset for weather cards.

Important notes:
- Copy the example file to create your local mapping file before editing.
- Only edit the local mapping file; it is gitignored to avoid committing secrets or private entity IDs.
- After changing mappings, recompile and deploy OTA so the new substitutions are baked into the firmware.

Common examples by category:
- Lights: map three light entities for different rooms.
- Climate: map a single climate entity for the living room.
- Sensors: map temperature and humidity sensors per room and a plant area sensor.
- Switches: map a switch used as a tracker or system control.
- Selects: map the voice assistant pipeline selector.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [installation.md:34-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L34-L65)

### Substitution Flow During Build and Boot
- The entry point includes your mappings file as ESPHome substitutions.
- All packages reference these substitution keys instead of hard-coded entity IDs.
- On boot, the device initializes hardware, waits for Home Assistant API connectivity, and runs scripts that depend on the mapped entities.

```mermaid
flowchart TD
Start(["ESPHome Compile"]) --> LoadMap["Load substitutions<br/>from user_entities.yaml"]
LoadMap --> Compose["Compose full config<br/>from packages"]
Compose --> Flash["Flash firmware"]
Flash --> BootSeq["Run on_boot handlers"]
BootSeq --> Connect{"api.connected?"}
Connect -- Yes --> Events["Publish connected event"]
Connect -- No --> LogWarn["Log warning about HA unreachable"]
Events --> Scripts["Execute scripts and set globals"]
Scripts --> UIReady["UI ready with mapped entities"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [architecture.md:19-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L27)

### Integration With Main ESPHome Configuration
- The root configuration includes the mappings file under substitutions.
- Packages import UI components, hardware setup, diagnostics, scripts, styles, and logic modules.
- The boot sequence ensures the display and audio are initialized safely, then connects to Home Assistant and starts background tasks.

```mermaid
graph LR
Root["tab5-ha-hmi.yaml"] --> Subs["substitutions include"]
Root --> Pkgs["packages include"]
Subs --> Map["user_entities.yaml"]
Pkgs --> UI["tab5-lvgl.yaml"]
Pkgs --> HW["tab5-hardware.yaml"]
Pkgs --> SCR["tab5-scripts.yaml"]
Root --> Boot["on_boot handlers"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

### Example Entity Mappings
Below are representative examples drawn from the example and production mapping files. Replace placeholder IDs with your own Home Assistant entity IDs.

- Lights
  - Bedroom light
  - Living room light
  - Office light
- Climate
  - Living room climate controller
- Sensors
  - Living room temperature and humidity
  - Bedroom temperature and humidity
  - Plant area temperature
  - Up to five plant moisture sensors
  - Per-plant details: conductivity, illuminance, temperature, battery
- Switches and Controls
  - PC tracker or wake-on-LAN switch
  - TV media player or remote
  - Primary active flag (input boolean)
  - Screen refresh automation trigger
- Voice Assistant
  - Pipeline selector select entity
- Weather Layout Tokens
  - Cell width, height, and Y offset for weather cards

These mappings propagate through all packages; you do not need to edit other YAML files to adapt the project to your setup.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [user_entities.yaml:5-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L5-L66)
- [installation.md:34-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L34-L65)

### Security Considerations for Sensitive Data
- Keep sensitive data out of version control. Use separate files for secrets and per-installation mappings.
- Secrets file contains Wi-Fi credentials, API encryption key, and OTA password.
- The mappings file contains your Home Assistant entity IDs and should be treated as local-only configuration.
- Generate a valid API encryption key using the provided method in the installation guide.
- Do not commit either the secrets file or the mappings file.

Recommended practices:
- Store secrets at the repository root as documented.
- Create the mappings file by copying the example and editing only your local copy.
- Regenerate the API encryption key if you suspect compromise.
- Restrict access to the secrets file on your development machine and CI environments.

**Section sources**
- [installation.md:69-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L69-L84)
- [tab5-api-logic.yaml:13-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L13-L15)
- [README.md:212-218](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L212-L218)

## Dependency Analysis
Entity mappings are consumed across multiple parts of the configuration:
- UI components bind to mapped entities for lights, climate, sensors, and controls.
- Scripts and automations referenced by the device use mapped entities for actions like refreshing the screen or toggling system flags.
- Boot-time initialization depends on Home Assistant API connectivity and may start background tasks that rely on these mappings.

```mermaid
graph TB
Map["user_entities.yaml"] --> UI["UI Components"]
Map --> Scripts["Scripts & Automations"]
Map --> Boot["Boot Sequence"]
Boot --> HA["Home Assistant API"]
UI --> HA
Scripts --> HA
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:10-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L11)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

## Performance Considerations
- The device uses a push-only model; Home Assistant detects changes and pushes updates to the Tab5. This avoids polling and keeps CPU usage low when nothing changes.
- Payloads are packed efficiently on the Home Assistant side and parsed once on the device.
- The boot sequence includes deliberate delays to ensure hardware stability and avoid display artifacts.
- Avoid frequent reboots; the device remains functional offline with last known state until Home Assistant reconnects.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Entity Resolution Errors
Symptoms:
- UI elements do not update or show missing data despite the device being online.
- Certain features (weather, planning, climate) fail while others work.

Likely causes:
- Incorrect or unavailable Home Assistant entity IDs in the mappings file.
- Push automations gated by a shared condition flag that is off.
- Duplicate entity IDs from mirroring another Home Assistant instance.

Actions:
- Verify each entity ID in your mappings file against Home Assistant’s entity registry.
- Ensure any shared condition flags controlling pushes are enabled.
- If running dual Home Assistant instances, disable entity mirroring that could cause ID collisions.
- Recompile and deploy OTA after updating mappings.

**Section sources**
- [troubleshooting.md:23-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L39)
- [installation.md:34-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L34-L65)

### Connection Issues
Symptoms:
- Device appears online but does not receive updates.
- Repeated reboots when Home Assistant is unreachable.
- Black screen after software reboot or OTA.

Likely causes:
- Home Assistant API disconnected or blocked.
- ESPHome API connection limits exceeded by lingering CLI sessions.
- Display reset timing issue requiring a delay before initializing the screen.
- Wi-Fi co-processor link failure after OTA requiring a full power cycle.

Actions:
- Check Home Assistant’s ESPHome integration status and enable service calls if needed.
- Close orphaned `esphome` CLI sessions to free API connections.
- Review the boot delay and display reset sequence; do not remove critical delays.
- Perform a full power cycle if the Wi-Fi co-processor fails to come up after OTA.
- Monitor the device’s diagnostics entities for uptime, Wi-Fi status, and API health.

**Section sources**
- [troubleshooting.md:43-50](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L50)
- [troubleshooting.md:73-80](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L80)
- [troubleshooting.md:83-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L89)
- [troubleshooting.md:93-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L109)
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

### Debugging Tips
- Use the debugging guidance to insert markers directly in automations and observe real context rather than isolated reproductions.
- Prefer observing device behavior via Home Assistant diagnostic entities once back online.
- When investigating silent failures, add small, visible side effects in the exact automation path to confirm execution.

**Section sources**
- [debugging.md:51-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L51-L64)

## Conclusion
User entity mappings provide a clean, per-installation way to adapt the Tab5 interface to your Home Assistant setup. By maintaining a dedicated mappings file and keeping secrets separate, you can customize lights, climate, sensors, switches, and system controls without touching core firmware. The boot sequence integrates tightly with Home Assistant, relying on stable connectivity and well-defined push updates. Follow the security recommendations and troubleshooting steps to keep your deployment reliable and secure.

[No sources needed since this section summarizes without analyzing specific files]