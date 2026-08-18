# System Settings

<cite>
**Referenced Files in This Document**
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the system-level settings and configuration parameters that control Tab5 behavior across network, display, audio, and performance tuning. It covers parameter validation rules, acceptable ranges, default values, runtime vs restart-required changes, and practical scenarios such as optimizing for different screen sizes, adjusting refresh rates, and configuring power management. It also provides guidance on monitoring system performance and debugging configuration issues.

## Project Structure
The Tab5 system is configured through a set of ESPHome YAML packages plus UI tokens and styles:
- Hardware and platform configuration (ESP32-P4, PSRAM, I2C/I2S, display, touch, audio, OTA, safe mode)
- LVGL UI layout and pages
- Global state variables shared across components
- API services to update UI from Home Assistant
- Reusable scripts for complex actions
- Style definitions and UI geometry tokens
- Sensors and diagnostics (WiFi, antenna selection, uptime, CPU temp, loop time)
- HA-facing controls (volume entity, screen name, navigation select)

```mermaid
graph TB
A["tab5-hardware.yaml"] --> B["Display & Touch"]
A --> C["Audio (Mic/Speaker/DAC)"]
A --> D["Network/OTA/Safe Mode"]
E["tab5-lvgl.yaml"] --> F["LVGL Pages & Widgets"]
G["tab5-styles.yaml"] --> F
H["tab5-ui-tokens.yaml"] --> F
I["tab5-globals.yaml"] --> J["Shared State"]
K["tab5-api-logic.yaml"] --> L["API Services -> UI Updates"]
M["tab5-scripts.yaml"] --> N["Reusable Scripts"]
O["tab5-sensors-diagnostics.yaml"] --> P["WiFi/Antenna/Sensors"]
Q["tab5-ha-controls.yaml"] --> R["HA Entities & Sync"]
J --> K
J --> M
L --> F
N --> F
P --> F
R --> F
```

**Diagram sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-scripts.yaml:8-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L31)
- [tab5-sensors-diagnostics.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L31)
- [tab5-ha-controls.yaml:19-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L40)

**Section sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-scripts.yaml:8-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L31)
- [tab5-sensors-diagnostics.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L31)
- [tab5-ha-controls.yaml:19-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L40)

## Core Components
- Platform and hardware: ESP32-P4 with ESP-IDF framework, PSRAM, I2C bus, MIPI DSI display, ST7123 touchscreen, I2S microphone and speaker, ES7210 ADC, ES8388 DAC.
- Network and OTA: WiFi credentials via secrets, optional AP fallback, secure API encryption key, OTA password, reboot timeout when HA API disconnects.
- Display and UI: LVGL with 16-bit color depth, full buffer, rotation 270°, style tokens, modal geometry substitutions.
- Audio pipeline: Microphone at 16 kHz, speaker at 48 kHz stereo, preferred media format FLAC 24 kHz mono for announcements, noise suppression and auto gain for voice assistant.
- Diagnostics and sensors: Uptime, WiFi RSSI, core temperature, free heap, loop time; WiFi antenna selection switch; SNTP time source.
- Runtime controls: Volume exposure to HA, current screen detection, remote navigation to screens.

**Section sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-sensors-diagnostics.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L31)
- [tab5-sensors-diagnostics.yaml:137-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L137-L197)
- [tab5-ha-controls.yaml:19-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L40)

## Architecture Overview
The system integrates hardware, UI, and network layers through ESPHome components and LVGL. Configuration flows from YAML into component initialization, while runtime updates flow via API services and scripts to keep the UI synchronized with Home Assistant state.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant SVC as "Services (tab5-api-logic)"
participant SCR as "Scripts (tab5-scripts)"
participant LV as "LVGL UI"
participant HW as "Hardware (display/audio)"
HA->>API : Call service tab5_maj_*
API->>SVC : Execute lambda handlers
SVC->>SCR : Invoke reusable scripts
SCR->>LV : Update widgets/pages
LV->>HW : Render frames (buffered, never update_interval)
Note over LV,HW : LVGL drives redraws; display uses MIPI DSI
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-scripts.yaml:345-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L345-L368)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-hardware.yaml:116-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L129)

## Detailed Component Analysis

### Network Settings
- WiFi credentials are provided via secrets and can be changed without code.
- Power save mode is disabled for consistent throughput.
- Optional AP fallback is available for recovery.
- Antenna selection is exposed as a template select to toggle internal/external antenna via GPIO expander.
- API encryption key is required for secure communication; changing it requires reconfiguration of clients.
- Reboot timeout prevents zombie states when no API client is connected; default is set to avoid frequent reboots during HA downtime.

Validation and defaults:
- WiFi SSID/password must be present in secrets; otherwise connection fails.
- Antenna options are restricted to “Internal” or “External”.
- API encryption key must match between device and clients.
- Reboot timeout is configurable; default balances stability and recovery.

Runtime vs restart:
- WiFi SSID/password changes require restart to apply.
- Antenna selection applies immediately via GPIO.
- API encryption key change requires restart to reload config.
- Reboot timeout applies immediately if modified in config and reloaded.

Monitoring:
- WiFi status, IP, SSID, RSSI are exposed as sensors and updated periodically.
- HA API status binary sensor indicates connectivity.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L31)
- [tab5-sensors-diagnostics.yaml:119-134](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L119-L134)
- [tab5-sensors-diagnostics.yaml:153-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L153-L167)
- [tab5-sensors-diagnostics.yaml:199-228](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L199-L228)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)

### Display Preferences
- Display model is MIPI DSI with 1280x720 resolution, 16-bit pixel mode, RGB color order.
- Touchscreen uses ST7123 with interrupt-driven polling and calibration bounds matching display dimensions.
- Backlight is PWM-controlled with restore-on default and smooth transitions; LVGL pause/resume tied to backlight state.
- LVGL rotation is 270° (landscape dashboard), color depth 16-bit, full buffer size, little-endian byte order.
- Modal geometry tokens define popup sizes and offsets for consistent UI layout.

Validation and defaults:
- Dimensions must match hardware; calibration bounds should align with actual screen coordinates.
- Rotation must remain 270° unless explicitly overridden by game logic; enabling rotation support requires this key present.
- Buffer size set to 100% ensures smooth rendering but consumes more memory.

Runtime vs restart:
- Backlight level changes apply immediately.
- Rotation changes at runtime are supported for specific games; global rotation remains 270°.
- Modal geometry tokens are compile-time substitutions; changes require rebuild/reload.

Optimization scenarios:
- For smoother animations, ensure buffer_size is sufficient; current setting uses full buffer.
- Reduce animation durations/amplitudes in UIAnim constants to lower frame cost if needed.

**Section sources**
- [tab5-hardware.yaml:116-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L167)
- [tab5-hardware.yaml:130-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L142)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-custom.h:96-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L96-L116)

### Audio Configuration
- Microphone: ES7210 ADC with 16-bit, 16 kHz sample rate; mic gain set to 30 dB to move amplification to analog stage for better SNR.
- Speaker: I2S audio with ES8388 DAC, 16-bit, 48 kHz stereo; ring buffer duration increased to reduce gaps during streaming.
- Media player preferred format: FLAC, 24 kHz mono for announcements to preserve quality and reduce network overhead.
- Voice assistant: Noise suppression level set to 0 to avoid degrading speech recognition; auto gain set to 15 dBFS.

Validation and defaults:
- Mic gain values are constrained to discrete steps; 30 dB is within allowed range.
- Sample rates must be within I2S limits (16–48 kHz); current settings comply.
- Preferred format and sample rate affect transcoding path; FLAC chosen for balance of quality and bandwidth.

Runtime vs restart:
- Mic gain and sample rates are compile-time; changes require rebuild.
- Media player preferred format applies on next stream setup; may need restart to fully apply.
- Noise suppression and auto gain are applied by HA pipeline; changes take effect on next session.

Performance considerations:
- Larger ring buffer reduces audible gaps but increases latency; current 500 ms balances responsiveness and continuity.
- Avoid excessive noise suppression to maintain transcription accuracy.

**Section sources**
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)

### Performance Tuning Options
- Framework SDK options: TCP window size increased for stable OTA; yield during flash erase enabled to prevent CPU freeze; CPU frequency set to 360 MHz; WDT timeout adjusted for long boots.
- PSRAM: Hex mode at 200 MHz for larger buffers and reduced SRAM pressure.
- Logger: Level INFO with USB serial UART; TX buffer sized for reliable logging.
- Safe mode: Limits boot attempts and defines good-boot threshold to recover from crashes.
- LVGL: Full buffer, never update interval (frame-driven), optimized animation timings.

Validation and defaults:
- SDK options must be compatible with ESP-IDF version; changes require rebuild.
- PSRAM speed must be supported by hardware; 200 MHz is validated.
- Logger baud rate and buffer size should match host capabilities.

Runtime vs restart:
- Most framework and SDK options require rebuild and restart.
- Logger level can be changed at runtime but affects performance and log volume.
- Safe mode thresholds apply after reload.

Monitoring:
- Free heap and loop time sensors help identify bottlenecks.
- Uptime and core temperature indicate thermal and stability conditions.

**Section sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [tab5-hardware.yaml:84-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L98)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-sensors-diagnostics.yaml:137-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L137-L197)

### Runtime Configuration Changes vs Restart-Required Settings
- Immediate runtime changes:
  - Backlight level, mute/unmute, volume slider, antenna selection, logger level (with caution).
  - Screen navigation via HA entities; popup open/close via scripts.
- Restart-required changes:
  - WiFi SSID/password, API encryption key, framework SDK options, PSRAM configuration, display model/dimensions, audio sample rates and ADC/DAC settings.
- Partial reload effects:
  - Media player preferred format may require new stream setup; some pipeline parameters apply on next session.

**Section sources**
- [tab5-ha-controls.yaml:19-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L40)
- [tab5-sensors-diagnostics.yaml:199-228](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L199-L228)
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)

### Examples: System Configuration Scenarios
- Optimizing for different screen sizes:
  - Adjust modal geometry tokens (modal_card_w/h, modal_body_y) to fit alternative layouts; ensure all popups recalc offsets accordingly.
  - Keep LVGL rotation at 270° for dashboard; override only within game contexts where necessary.
- Adjusting refresh rates:
  - LVGL uses frame-driven rendering; adjust animation durations in UIAnim constants to reduce repaint load if perceived lag occurs.
  - Touchscreen update interval is set to 100 ms; lowering further may increase CPU usage without perceptible benefit.
- Configuring power management:
  - Disable WiFi power save for consistent throughput; consider reducing logger verbosity to save CPU.
  - Use safe mode thresholds to auto-recover from hangs; monitor core temperature and free heap to avoid thermal throttling.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-custom.h:96-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-custom.h#L96-L116)
- [tab5-hardware.yaml:130-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L142)
- [tab5-sensors-diagnostics.yaml:22-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L22-L31)

## Dependency Analysis
Key dependencies and coupling:
- LVGL UI depends on style tokens and geometry substitutions; changes propagate across all popups.
- API services depend on globals to reflect state; scripts centralize complex actions to avoid duplication.
- Audio pipeline depends on I2S bus mutex; microphone and speaker share resources, requiring careful sequencing.
- Diagnostics sensors feed UI console; visibility checks prevent unnecessary LVGL calls.

Potential circular dependencies:
- None detected; UI updates are driven by services/scripts rather than direct cross-component loops.

External integrations:
- Home Assistant API for state synchronization and service invocation.
- SNTP for time synchronization independent of HA.

```mermaid
graph LR
API["API Services"] --> GLB["Globals"]
GLB --> SCR["Scripts"]
SCR --> LV["LVGL UI"]
LV --> HW["Hardware"]
DIAG["Diagnostics"] --> LV
HA["Home Assistant"] --> API
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [tab5-scripts.yaml:345-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L345-L368)
- [tab5-sensors-diagnostics.yaml:137-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L137-L197)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [tab5-scripts.yaml:345-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L345-L368)
- [tab5-sensors-diagnostics.yaml:137-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L137-L197)

## Performance Considerations
- Logging: Keep logger level at INFO for production; DEBUG adds code size and runtime overhead.
- Animation timing: Shorter durations and smaller offsets reduce repaint cost; current UIAnim values are tuned for responsiveness.
- Buffer sizing: Full LVGL buffer ensures smoothness but consumes PSRAM; verify available memory under load.
- Audio buffering: Larger ring buffer reduces gaps but increases latency; current 500 ms is a balanced default.
- Network: Increased TCP window improves OTA stability; ensure WiFi signal strength is adequate.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Black screen after software reboot: Ensure real delay before display reset pin toggles; rely on boot sequence delays and avoid removing protective delays.
- Audio glitches during streaming: Increase ring buffer duration; prefer FLAC format to reduce network jitter; avoid aggressive noise suppression.
- Frequent reboots due to HA downtime: Adjust reboot timeout to balance recovery and stability; monitor API status sensor.
- Volume desync between device and HA: Use centralized script to apply volume; debounce sliders and sync via intervals.

Monitoring tips:
- Watch free heap and loop time to detect memory leaks or CPU saturation.
- Check core temperature to avoid thermal throttling.
- Verify WiFi RSSI and SSID to ensure connectivity.

**Section sources**
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [tab5-hardware.yaml:199-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L199-L221)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)
- [tab5-sensors-diagnostics.yaml:137-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L137-L197)

## Conclusion
Tab5’s system settings are carefully tuned for reliability, performance, and user experience. Network, display, audio, and performance parameters are defined in modular YAML files, with clear validation rules and sensible defaults. Runtime changes enable flexible operation, while restart-required settings ensure stability. Monitoring and troubleshooting guidance help maintain optimal behavior in diverse environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Parameter Reference Tables

#### Network Parameters
- WiFi SSID/Password: Required in secrets; restart required to apply.
- Power Save Mode: NONE recommended for stability.
- AP Fallback: Optional; configure SSID/password in secrets.
- Antenna Selection: Internal/External; applies immediately.
- API Encryption Key: Must match clients; restart required.
- Reboot Timeout: Configurable; applies immediately.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L31)
- [tab5-sensors-diagnostics.yaml:199-228](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L199-L228)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)

#### Display Parameters
- Display Model: MIPI DSI ST7123; fixed for hardware compatibility.
- Resolution: 1280x720; must match calibration.
- Pixel Mode: 16-bit RGB; standard for LVGL.
- LVGL Rotation: 270°; required for dashboard orientation.
- Buffer Size: 100%; ensures smooth rendering.
- Modal Geometry: Tokens define popup sizes; changes require rebuild.

**Section sources**
- [tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [tab5-styles.yaml:302-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L320)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

#### Audio Parameters
- Microphone Gain: 30 dB; within allowed discrete steps.
- Sample Rates: Mic 16 kHz, Speaker 48 kHz; within I2S limits.
- Preferred Format: FLAC 24 kHz mono; applies on next stream.
- Noise Suppression: 0; preserves speech quality.
- Auto Gain: 15 dBFS; controlled by HA pipeline.

**Section sources**
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)

#### Performance Parameters
- TCP Window: Increased for stable OTA.
- Flash Yield: Enabled to prevent CPU freeze during erase.
- CPU Frequency: 360 MHz; maximum supported.
- WDT Timeout: 15 seconds; accommodates long boots.
- PSRAM Speed: 200 MHz; supports large buffers.
- Logger Level: INFO; DEBUG increases overhead.

**Section sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [tab5-hardware.yaml:84-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L98)