# Boot Sequence and Initialization Order

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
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
This document explains the carefully orchestrated boot sequence that brings the Tab5 device to a safe, usable state. It covers the exact startup order required to avoid hardware artifacts (notably an ES8388 speaker pop), establish connectivity with Home Assistant, announce device readiness, and start wake-word detection only when appropriate. It also documents how the `boot_complete` global variable gates UI updates during initialization to prevent crashes, and it details dependency resolution, error handling for failed connections, offline recovery behavior, timing considerations, resource allocation strategies, and debugging techniques for boot-related issues.

## Project Structure
The boot flow is defined primarily in the ESPHome entry point and supporting packages:
- The main ESPHome configuration defines the boot sequence and includes all feature packages.
- Hardware configuration sets up display, audio, I2C, and peripherals.
- Globals define shared state, including the `boot_complete` gate used by UI logic.
- API logic configures connection timeouts and services.
- Documentation files explain hardware constraints and voice assistant integration.

```mermaid
graph TB
A["ESPHome Entry<br/>tab5-ha-hmi.yaml"] --> B["Hardware Package<br/>tab5-hardware.yaml"]
A --> C["Globals Package<br/>tab5-globals.yaml"]
A --> D["API Logic Package<br/>tab5-api-logic.yaml"]
B --> E["Display / Audio / I2S / GPIO Expander"]
D --> F["Home Assistant API<br/>reboot_timeout + services"]
A --> G["Packages Include<br/>UI, scripts, sensors, LVGL, IMU, alarm"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:12-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L186)
- [tab5-hardware.yaml:9-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L168)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)

**Section sources**
- [tab5-ha-hmi.yaml:12-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L186)
- [tab5-hardware.yaml:9-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L168)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)

## Core Components
- Boot sequence controller: priority-ordered `on_boot` handlers in the main ESPHome file orchestrate display, backlight, media volume, amplifier enablement, API connection wait, event emission, wake-word control, and post-boot UI setup.
- Hardware subsystems: display reset via an I2C GPIO expander requires a blocking delay; audio path uses ES8388 DAC and I2S speaker; microphone uses ES7210 ADC over I2S.
- Global state gate: `boot_complete` is set after successful boot steps and used to guard UI updates until initialization is complete.
- API connectivity: the device waits for Home Assistant API connection at boot and periodically re-emits a connected event; a reboot timeout prevents zombie states while allowing offline operation.
- Voice pipeline: wake-word detection starts or stops based on configuration and system state; voice assistant integrates with media playback and UI feedback.

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-globals.yaml:59-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L59-L62)
- [tab5-hardware.yaml:116-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L221)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)

## Architecture Overview
The boot sequence enforces a strict order to ensure hardware stability and user experience:
1. Display reset stabilization delay via a blocking lambda before any display operations.
2. Resume LVGL and turn on backlight.
3. Set media player volume before enabling the amplifier to avoid I2S pop.
4. Enable the amplifier switch only after volume is set.
5. Wait for Home Assistant API connection with a timeout.
6. Emit a connected event if API is available; otherwise log a message indicating local interface remains usable.
7. Mark boot as complete and conditionally start or stop wake-word detection.
8. Initialize UI pointers and background tasks like calendar prefetch and alarm refresh.

```mermaid
sequenceDiagram
participant FW as "Firmware"
participant HW as "Hardware (Display/Audio)"
participant HA as "Home Assistant API"
participant WW as "Wake Word"
FW->>HW : "Blocking delay for GPIO expander settle"
FW->>HW : "Resume LVGL and turn on backlight"
FW->>HW : "Set media player volume"
FW->>HW : "Enable amplifier switch"
FW->>HA : "Wait for API connection (timeout)"
alt API connected
FW-->>HA : "Emit esphome.tab5_connected"
else API not connected
FW->>FW : "Log offline boot message"
end
FW->>FW : "Set boot_complete = true"
alt Wake word enabled
FW->>WW : "Start micro_wake_word"
else Disabled
FW->>WW : "Stop micro_wake_word"
end
FW->>FW : "Initialize UI pointers and background tasks"
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:116-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L221)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)

## Detailed Component Analysis

### Boot Sequence Controller
- Priority 700: Blocking delay ensures the I2C GPIO expander stabilizes before display reset. This avoids black screen after software reboots.
- Priority 600: Resumes LVGL, turns on backlight, waits briefly, sets media player volume, enables amplifier, waits for API connection, emits connected event, marks boot complete, controls wake-word detection, initializes UI pointers, and triggers background tasks.

Key behaviors:
- Backlight activation precedes amplifier enablement to avoid pop noise.
- Media player volume is set before enabling the amplifier to ensure stable I2S clocking.
- API connection wait has a timeout; the device continues operating locally even without Home Assistant.
- Wake-word detection starts only if enabled; otherwise it is stopped to conserve resources.

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [hardware.md:43-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L68)
- [voice_assistant.md:63-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L68)

### Hardware Subsystems and Timing
- Display reset pin routed through PI4IOE5V6408 I2C expander requires a real blocking delay prior to reset to stabilize outputs reliably.
- Audio path: ES8388 DAC and I2S speaker configured; microphone via ES7210 ADC over I2S; buffer duration and sample rates tuned for voice pipelines.
- Wake-word models include on-device models; VAD reduces false triggers; task stack moved to PSRAM to save internal SRAM.

Timing considerations:
- Blocking delay in early boot is critical to avoid black screen after software reboots.
- Amplifier enable must follow volume setting to prevent audible pop due to unstable I2S clock.
- Buffer durations and timeouts are chosen to mitigate audio glitches during streaming.

**Section sources**
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [tab5-hardware.yaml:116-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L221)
- [tab5-hardware.yaml:290-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L302)
- [hardware.md:43-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L68)

### Global Gate: boot_complete
- Declared as a boolean global initialized to false.
- Set to true after successful completion of core boot steps (including API connection wait and optional wake-word start).
- Used by UI components to guard updates until initialization is complete, preventing crashes caused by premature access to uninitialized widgets or contexts.

Impact:
- Ensures UI code does not run before LVGL and related pointers are ready.
- Provides a clear synchronization point between hardware init and application logic.

**Section sources**
- [tab5-globals.yaml:59-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L59-L62)
- [tab5-ha-hmi.yaml:107-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L107-L109)

### Home Assistant API Connection and Events
- Boot sequence waits for API connection with a timeout; if connected, emits `esphome.tab5_connected`.
- If not connected, logs a message indicating the local interface remains available.
- Periodically re-emits the connected event while online to keep automations informed.
- Reboot timeout prevents zombie states but allows extended offline operation; default set to a long duration to tolerate slow HA startups.

Error handling and recovery:
- Offline mode keeps the device functional for local features (clock, games, diagnostics).
- Reboot timeout balances safety against frequent reboots during HA outages.

**Section sources**
- [tab5-ha-hmi.yaml:94-106](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L106)
- [tab5-ha-hmi.yaml:164-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L164-L172)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

### Wake-Word Detection Startup
- Starts wake-word detection if the corresponding switch is on; otherwise stops it.
- Integrates with voice assistant lifecycle: pauses during announcements, restarts after TTS ends, and handles errors gracefully.
- Uses VAD and model-specific logic to reduce false positives and manage interruptions.

Behavioral notes:
- During alarm ringing, special logic prevents wake-word interference with melody playback.
- Tap-to-interrupt and barge-in flows are supported via scripts and voice assistant hooks.

**Section sources**
- [tab5-ha-hmi.yaml:110-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L110-L117)
- [tab5-hardware.yaml:290-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L302)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)

### Post-Boot UI Initialization and Background Tasks
- Initializes LVGL context pointers for central panel, weather slots, alerts, and other UI elements.
- Triggers alarm refresh and automatic rotator to present relevant information.
- Prefetches calendar data to ensure instant popup rendering.

Resource strategy:
- Defers heavy network calls (calendar prefetch) until after core UI setup.
- Uses background scripts to update UI incrementally without blocking the main loop.

**Section sources**
- [tab5-ha-hmi.yaml:118-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L118-L162)

## Dependency Analysis
The boot sequence resolves dependencies in a layered manner:
- Early boot: hardware stabilization (GPIO expander) → display resume → backlight → audio volume → amplifier enable.
- Connectivity: wait for API connection → emit events → mark boot complete.
- Features: conditional wake-word start → UI pointer initialization → background tasks.

```mermaid
flowchart TD
Start(["Boot Start"]) --> Delay["Blocking delay for GPIO expander"]
Delay --> Display["Resume LVGL and backlight"]
Display --> Volume["Set media player volume"]
Volume --> Amp["Enable amplifier switch"]
Amp --> APIWait["Wait for API connection"]
APIWait --> |Connected| Event["Emit esphome.tab5_connected"]
APIWait --> |Timeout| LocalOnly["Log offline boot message"]
Event --> BootDone["Set boot_complete = true"]
LocalOnly --> BootDone
BootDone --> WW{"Wake word enabled?"}
WW --> |Yes| WWStart["Start micro_wake_word"]
WW --> |No| WWStop["Stop micro_wake_word"]
WWStart --> UIInit["Initialize UI pointers and background tasks"]
WWStop --> UIInit
UIInit --> End(["Boot Complete"])
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

## Performance Considerations
- Blocking delay in early boot is necessary despite increasing boot time; removing it risks black screen after software reboots.
- Media player buffer duration and timeouts are tuned to minimize audio glitches during streaming.
- Wake-word task stack moved to PSRAM to preserve internal SRAM for other tasks.
- Calendar prefetch runs after UI initialization to avoid blocking initial render.
- Reboot timeout set to a long duration to tolerate slow HA startups while avoiding zombie states.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common boot-related issues and their documented causes and fixes:
- Black screen after software reboot: caused by insufficient settling time for the I2C GPIO expander driving the display reset pin; resolved by adding a blocking delay before display reset.
- Device reboots periodically when HA is unreachable: caused by API reboot timeout; adjusted to a longer duration to prevent cycling during HA maintenance windows.
- Wi-Fi co-processor link failure after OTA: black screen and no API due to SDIO link not coming up; requires full power cycle to recover.
- API connections exhausted: orphaned CLI sessions hold connections; close them to free slots.

Debugging techniques:
- Use live ESPHome logs to observe boot sequence and API connection state.
- Use the on-screen console overlay to check memory, network status, and system metrics when a laptop is not connected.
- Insert debug markers in automation or firmware to trace failures in push flows or UI updates.

**Section sources**
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)
- [troubleshooting.md:93-107](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L107)
- [debugging.md:9-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L13)

## Conclusion
The Tab5 boot sequence is deliberately ordered to protect hardware integrity and user experience: backlight first, volume next, amplifier last, followed by API connection and event emission. The `boot_complete` global acts as a gate to prevent premature UI updates. Error handling ensures the device remains useful offline, and recovery mechanisms address known pitfalls such as GPIO expander timing and API timeouts. With careful timing, resource allocation, and debugging practices, the system achieves reliable initialization and robust operation across varying conditions.