# Troubleshooting Guide

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [docs/troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [docs/debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [docs/voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [Tab5/tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [Tab5/tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [HomeAssistant_Config/README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md)
- [HomeAssistant_Config/packages/tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [Tab5/tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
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
This guide provides a systematic approach to diagnosing and resolving common issues in the Tab5 system, focusing on:
- API connection failures between Home Assistant and the device
- Automation failures (entity mappings, template sensor errors, service call issues)
- Hardware initialization problems (display, touch controller, audio)
- Step-by-step procedures for WiFi connectivity, Home Assistant integration, voice assistant setup, and game loading errors
It consolidates known incidents, diagnostic checklists, error interpretations, and recovery procedures across all major subsystems.

**Section sources**
- [README.md:82-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L158)
- [docs/troubleshooting.md:13-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L111)

## Project Structure
The Tab5 project is organized into:
- Device firmware configuration and logic under Tab5/
- Home Assistant automation and packages under HomeAssistant_Config/
- Extended documentation under docs/

```mermaid
graph TB
subgraph "Device Firmware"
HW["tab5-hardware.yaml"]
API["tab5-api-logic.yaml"]
IMU["tab5-imu.yaml"]
end
subgraph "Home Assistant"
HA_README["HomeAssistant_Config/README.md"]
HEALTH["packages/tab5_health.yaml"]
end
subgraph "Docs"
TROUBLE["docs/troubleshooting.md"]
DEBUG["docs/debugging.md"]
VA["docs/voice_assistant.md"]
end
HW --> API
API --> HA_README
HA_README --> HEALTH
TROUBLE --> HW
TROUBLE --> API
DEBUG --> HW
VA --> HW
```

**Diagram sources**
- [Tab5/tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [Tab5/tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)
- [HomeAssistant_Config/packages/tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [docs/troubleshooting.md:13-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L111)
- [docs/debugging.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L17)
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

**Section sources**
- [README.md:226-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L226-L264)

## Core Components
- Display and Touch: MIPI DSI display with ST7123 touchscreen; reset pin routed through I2C GPIO expander requiring boot delay before reset sequence.
- Audio Pipeline: ES7210 ADC microphone, ES8388 DAC speaker, media player with announcement pipeline; wake-word detection via microWakeWord.
- API Services: ESPHome services receive payloads from Home Assistant automations and update LVGL UI via C++ handlers.
- Health Monitoring: Home Assistant health package watches push gating boolean, unexpected reboots, and API connectivity.

Key responsibilities:
- tab5-hardware.yaml: hardware init, audio, wake word, voice assistant callbacks
- tab5-api-logic.yaml: service definitions, payload parsing, UI updates, reboot timeout guard
- HomeAssistant_Config README: push architecture, pacing, service naming
- tab5_health.yaml: alerts for primary instance inactive, unexpected reboots, API offline

**Section sources**
- [Tab5/tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [Tab5/tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [Tab5/tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [Tab5/tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [Tab5/tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)
- [HomeAssistant_Config/packages/tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Architecture Overview
Push-only architecture: Home Assistant detects state changes and pushes data to the device via native ESPHome service calls. The device never polls. Data is serialized into delimited strings and parsed on-device to update LVGL UI efficiently.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant UI as "LVGL UI"
participant HW as "Hardware (Display/Audio)"
HA->>ESP : "esphome.<device>_tab5_maj_*" with payload
ESP->>ESP : "parse_and_update_*" lambdas
ESP->>UI : "Update labels/widgets"
Note over HA,UI : "Traffic pacing delays prevent collisions with I2S audio"
HW-->>ESP : "Boot sequence ensures stable display/audio"
```

**Diagram sources**
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)
- [Tab5/tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [Tab5/tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [docs/voice_assistant.md:63-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L83)

**Section sources**
- [README.md:151-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L151-L158)
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)

## Detailed Component Analysis

### Display and Touch Initialization
- Reset pin routed through PI4IOE5V6408 expander requires a blocking delay before toggling to ensure reliable reset after software reboots.
- Touchscreen uses ST7123 with interrupt pin and calibration; backlight control resumes/pauses LVGL.

Common symptoms and fixes:
- Black screen after software reboot: add blocking delay before display reset sequence.
- Touch not responding: enable "Allow service calls" in ESPHome integration options flow.

**Section sources**
- [docs/troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [docs/troubleshooting.md:43-50](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L50)
- [Tab5/tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [Tab5/tab5-hardware.yaml:151-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L151-L167)

### Audio Hardware and Voice Assistant
- Microphone capture at 16 kHz/16-bit mono via ES7210; gain staged in analog stage to avoid clipping.
- Speaker playback via ES8388 DAC; announcement pipeline format set to FLAC at 24 kHz mono.
- Wake-word detection runs locally; voice assistant callbacks update UI states.

Common symptoms and fixes:
- Poor STT/TTS quality: adjust mic gain, avoid digital gain factor, keep noise suppression at 0 unless noisy room.
- Playback gaps: maintain buffer_duration at 500ms to absorb network hiccups during streaming.
- Pipeline state confusion: use icon color feedback to identify listening, processing, speaking, error states.

**Section sources**
- [docs/voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)
- [Tab5/tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [Tab5/tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)

### API Services and Push Logic
- Services defined in tab5-api-logic.yaml handle weather, climate, alerts, calendar, and voice responses.
- Reboot timeout configured to prevent zombie devices while avoiding frequent reboots during HA outages.

Common symptoms and fixes:
- Weather/planning missing despite online status: check push gating boolean and guard automation.
- Calendar/weather push breaks rest of automation: format datetime explicitly and add continue_on_error guards.

**Section sources**
- [Tab5/tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [Tab5/tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [docs/troubleshooting.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L31)
- [docs/troubleshooting.md:53-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L53-L61)

### Home Assistant Health Monitoring
- Health package monitors primary instance active flag, unexpected reboots, and API connectivity.
- Alerts notify when push pipeline degrades silently due to push-only design.

Common symptoms and fixes:
- Primary instance inactive: re-enable input_boolean.is_primary_active and guard automation.
- Unexpected reboots: check power supply and ESPHome logs for crashes or brownouts.
- API disconnected: verify Wi-Fi, power, and device availability; reconnect if needed.

**Section sources**
- [HomeAssistant_Config/packages/tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [HomeAssistant_Config/README.md:59-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L59-L81)

### IMU and Game Controls
- IMU provides tilt input for games and tap-to-wake functionality.
- Games are fullscreen LVGL pages with local persistence and zero network dependency.

Common symptoms and fixes:
- Game controls unresponsive: verify IMU polling and tap-to-wake settings.
- Orientation issues in portrait games: ensure correct axis mapping and nudge behavior.

**Section sources**
- [Tab5/tab5-imu.yaml:61-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L61-L87)
- [README.md:116-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L116-L148)

## Dependency Analysis
The system relies on tight coupling between Home Assistant automations and ESPHome services:
- Automations serialize data and call specific services
- Services parse payloads and update LVGL UI
- Hardware components must be properly initialized to avoid silent failures

```mermaid
graph LR
HA_Auto["Home Assistant Automations"] --> |Service Calls| ESP_Services["ESPHome Services"]
ESP_Services --> |Parse & Update| LVGL_UI["LVGL UI"]
LVGL_UI --> |User Interaction| ESP_Services
ESP_Services --> |Hardware Control| HW_Init["Hardware Init"]
HW_Init --> |State Feedback| ESP_Services
```

**Diagram sources**
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)
- [Tab5/tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [Tab5/tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)

**Section sources**
- [README.md:151-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L151-L158)
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)

## Performance Considerations
- Traffic pacing: delays between push blocks prevent TCP buffer saturation during I2S audio streaming
- Buffer management: speaker buffer duration prevents audible gaps during network hiccups
- CPU usage: wake-word detection consumes 5-8% CPU; remaining resources handle LVGL and networking
- Boot optimization: blocking delays are necessary for hardware stability despite adding boot time

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### API Connection Failures
**Symptoms:**
- Device shows healthy Wi-Fi but no data updates
- Service calls rejected by Home Assistant
- API connections exhausted

**Diagnostic Checklist:**
1. Verify `input_boolean.is_primary_active` is ON
2. Check ESPHome integration options for "Allow service calls"
3. Monitor `binary_sensor.m5stack_tab5_home_assistant_hmi_ha_api_status`
4. Close orphaned `esphome logs` CLI sessions
5. Test service endpoints using Home Assistant Developer Tools

**Resolution Procedures:**
- Enable push gating boolean and guard automation
- Configure ESPHome integration to allow service calls
- Kill stuck CLI processes holding API connections
- Use traffic pacing delays to prevent buffer overflow

**Section sources**
- [docs/troubleshooting.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L31)
- [docs/troubleshooting.md:73-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L81)
- [HomeAssistant_Config/packages/tab5_health.yaml:43-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L82)
- [HomeAssistant_Config/packages/tab5_health.yaml:137-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L137-L176)

### Automation Failures
**Symptoms:**
- Calendar/weather data not updating
- Template sensor errors
- Service call validation failures

**Diagnostic Checklist:**
1. Check datetime formatting in templates (`strftime` instead of raw `now()`)
2. Verify entity IDs match your installation
3. Add `continue_on_error: true` to individual actions
4. Use debug markers in real automations for validation

**Resolution Procedures:**
- Format datetime explicitly: `"{{ now().strftime('%Y-%m-%d %H:%M:%S') }}"`
- Replace placeholder entity IDs with actual values
- Insert debug markers directly in production automations
- Validate template rendering in Home Assistant Developer Tools

**Section sources**
- [docs/troubleshooting.md:53-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L53-L61)
- [docs/debugging.md:22-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L22-L31)
- [HomeAssistant_Config/README.md:118-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L118-L135)

### Hardware Initialization Problems
**Symptoms:**
- Black screen after software reboot
- Touch controller appears dead
- Audio pop or distortion
- WiFi co-processor not coming up after OTA

**Diagnostic Checklist:**
1. Verify display reset sequence includes blocking delay
2. Check I2C expander communication
3. Test touch controller interrupts and calibration
4. Monitor audio boot sequence timing
5. Use serial console to check WiFi co-processor status

**Resolution Procedures:**
- Ensure blocking delay before display reset in boot sequence
- Power cycle device completely after OTA failures
- Adjust microphone gain staging to analog stage
- Verify amplifier enable timing relative to I2S clock stability

**Section sources**
- [docs/troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [docs/troubleshooting.md:93-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L111)
- [docs/voice_assistant.md:63-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L83)
- [Tab5/tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)

### WiFi Connectivity Issues
**Symptoms:**
- Device connects to WiFi but cannot reach Home Assistant
- Fallback AP activates repeatedly
- DHCP lease confusion with other devices

**Diagnostic Checklist:**
1. Check WiFi signal strength and SSID/IP in console overlay
2. Verify ESP32-C6 co-processor link status
3. Monitor for "ESP-Hosted link not yet up" errors
4. Confirm proper power cycling after OTA updates

**Resolution Procedures:**
- Perform full power cycle (unplug USB-C for ~15 seconds)
- Check WiFi co-processor initialization logs
- Verify network configuration and DHCP settings
- Use console overlay to monitor real-time WiFi status

**Section sources**
- [docs/troubleshooting.md:93-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L111)
- [docs/debugging.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L17)

### Home Assistant Integration Failures
**Symptoms:**
- Entities not appearing in Home Assistant
- Service calls failing with authentication errors
- Duplicate entity IDs causing conflicts

**Diagnostic Checklist:**
1. Verify device name matches service call patterns
2. Check for duplicate entity IDs from remote integrations
3. Confirm encryption key configuration
4. Test API connectivity using esphome CLI

**Resolution Procedures:**
- Disable mirroring integrations causing ID collisions
- Update device name consistently across all configurations
- Verify API encryption key matches between HA and device
- Use unique entity IDs in custom integrations

**Section sources**
- [docs/troubleshooting.md:33-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L33-L40)
- [Tab5/tab5-api-logic.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L16)
- [HomeAssistant_Config/README.md:151-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L151-L157)

### Voice Assistant Setup Problems
**Symptoms:**
- Wake word not detected
- STT/TTS pipeline broken
- Audio playback issues
- Pipeline state confusion

**Diagnostic Checklist:**
1. Verify wake-word model loading and activation
2. Check microphone gain staging and noise suppression
3. Monitor voice assistant callback states
4. Test audio pipeline with announcement pipeline format

**Resolution Procedures:**
- Set microphone gain in analog stage (ES7210) rather than digital
- Keep noise suppression level at 0 for optimal Whisper transcription
- Verify announcement pipeline format matches TTS engine capabilities
- Use visual feedback icons to diagnose pipeline state transitions

**Section sources**
- [docs/voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [docs/voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)
- [docs/voice_assistant.md:85-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L112)
- [Tab5/tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)

### Game Loading Errors
**Symptoms:**
- Games not launching from selector
- Controls unresponsive
- Orientation issues in portrait games
- Memory allocation failures

**Diagnostic Checklist:**
1. Verify game page declarations with skip flags
2. Check IMU calibration and tap-to-wake settings
3. Monitor PSRAM usage and memory allocation
4. Test touch input and gesture recognition

**Resolution Procedures:**
- Ensure game pages are declared with `skip: true` for swipe navigation
- Calibrate IMU for proper tilt sensing in motion-based games
- Optimize memory usage for complex game assets
- Verify touch coordinate mapping for different screen orientations

**Section sources**
- [README.md:116-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L116-L148)
- [Tab5/tab5-imu.yaml:61-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L61-L87)

## Conclusion
This troubleshooting guide consolidates known issues and their solutions across the Tab5 system's major subsystems. By following the diagnostic checklists and resolution procedures outlined here, users can systematically identify and resolve common problems related to API connectivity, automation failures, hardware initialization, and voice assistant setup. The push-only architecture requires careful attention to Home Assistant-side configuration and monitoring, while hardware initialization demands precise timing and sequencing to ensure reliable operation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Diagnostic Tools and Resources
- Live ESPHome logs for boot sequence and API connection state
- On-screen console overlay for system diagnostics
- Home Assistant Developer Tools for service testing
- Serial console access for hardware-level debugging

**Section sources**
- [docs/debugging.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L17)
- [docs/debugging.md:18-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L18-L31)

### Recovery Procedures Summary
1. **API Connection Issues**: Check push gating boolean, enable service calls, close orphaned CLI sessions
2. **Automation Failures**: Format datetimes explicitly, add error handling, validate entity IDs
3. **Hardware Problems**: Ensure proper boot delays, power cycle after OTA, verify component initialization
4. **WiFi Connectivity**: Full power cycle, check co-processor status, monitor fallback AP activation
5. **Voice Assistant**: Adjust gain staging, verify pipeline states, test audio formats

**Section sources**
- [docs/troubleshooting.md:13-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L111)
- [HomeAssistant_Config/packages/tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)