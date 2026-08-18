# Performance Optimization

<cite>
**Referenced Files in This Document**
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
This document provides a comprehensive performance optimization guide for the Tab5 embedded system. It focuses on memory management (PSRAM utilization, SRAM optimization, flash efficiency), CPU optimization via push-only architecture and LVGL rendering strategies, efficient data packing, profiling with the console overlay’s SYSTEM card, and practical examples for memory allocation patterns, animation tuning, and battery life improvements. It also addresses common bottlenecks such as string handling, event-driven updates, and sensor polling patterns.

## Project Structure
The Tab5 firmware is organized into modular ESPHome packages that are composed at runtime:
- Hardware configuration and peripherals (display, touch, audio, Wi-Fi co-processor)
- UI layout and pages (LVGL)
- System diagnostics and sensors
- Central C++ logic layer for LVGL updates, parsing, and animations
- Decision records describing architectural choices (push-only, data packing)

```mermaid
graph TB
subgraph "Hardware"
H1["ESP32-P4<br/>Flash 16MB"]
H2["PSRAM 200MHz"]
H3["MIPI DSI Display<br/>Touch ST7123"]
H4["I2S Audio<br/>Mic + Speaker"]
H5["ESP32-C6 Host<br/>SDIO Wi-Fi"]
end
subgraph "Firmware"
F1["tab5-hardware.yaml"]
F2["tab5-lvgl.yaml"]
F3["tab5-sensors-diagnostics.yaml"]
F4["tab5_custom.cpp/.h"]
F5["console_sys.yaml"]
end
H1 --> F1
H2 --> F1
H3 --> F1
H4 --> F1
H5 --> F1
F1 --> F2
F1 --> F3
F3 --> F5
F2 --> F4
F5 --> F4
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-sensors-diagnostics.yaml:16-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L23)
- [console_sys.yaml:34-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L57)

**Section sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-sensors-diagnostics.yaml:16-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L23)
- [console_sys.yaml:34-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L57)

## Core Components
- Push-only data flow: The device never polls; Home Assistant pushes state changes via ESPHome API services. This minimizes CPU and network usage when idle.
- Data packing: Multi-value datasets are serialized into single delimited strings to reduce network calls and socket contention.
- LVGL UI: Single-page dashboard with lightweight animations, preallocated game assets, and style reuse to minimize PSRAM allocations.
- Diagnostics console: A modal overlay showing SRAM/PSRAM usage, loop time, CPU temperature, Wi-Fi status, and HA connectivity.

Key implementation anchors:
- Push-only decision and traffic pacing
- Delimited-string payload strategy
- LVGL page structure and gesture handling
- Console overlay widgets and refresh intervals
- C++ parsing and LVGL update helpers

**Section sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [console_sys.yaml:59-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L111)
- [tab5-sensors-diagnostics.yaml:286-308](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L308)

## Architecture Overview
The Tab5 uses a push-only architecture where Home Assistant detects state changes and pushes them to the device through ESPHome API services. The device parses payloads efficiently and updates LVGL widgets atomically.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant CPP as "C++ Parser"
participant LV as "LVGL UI"
HA->>ESP : "Service call with bulk payload"
ESP->>CPP : "parse_and_update_*_bulk(payload)"
CPP-->>ESP : "Parsed structs / flags"
ESP->>LV : "update_*_ui(...) (guarded)"
LV-->>HA : "UI reflects latest state"
```

**Diagram sources**
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)
- [tab5_custom.cpp:14-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L18)

**Section sources**
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)
- [tab5_custom.cpp:14-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L18)

## Detailed Component Analysis

### Memory Management: PSRAM Utilization Patterns
- PSRAM is enabled and configured at high speed to host large buffers and offload internal SRAM pressure.
- SDIO buffers for the Wi-Fi co-processor are placed in PSRAM to avoid crashes and free internal SRAM.
- Audio task stacks can be placed in PSRAM to save internal SRAM.
- Online images are decoded in RGB565 format and resized to fit target areas, reducing memory footprint during display.

Practical implications:
- Use PSRAM for large temporary buffers (e.g., image decoding, network payloads).
- Keep hot paths and small stack buffers in SRAM for speed and determinism.
- Prefer fixed-size char arrays over dynamic strings in tight loops to avoid heap churn.

**Section sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L23-L35)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)
- [tab5-hardware.yaml:496-512](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L496-L512)
- [tab5_custom.cpp:7-8](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L7-L8)

### SRAM Optimization Techniques
- Avoid std::string in parsing loops; use char* and strtok_r to parse in-place.
- Preallocate global structures for UI slots and contexts to avoid repeated allocations.
- Reuse styles globally to minimize per-widget style allocations in PSRAM.
- Guard LVGL updates to prevent unnecessary redraws or invalid operations before boot completion.

Examples:
- Parsing weather and alert payloads using tokenizers with capped buffers.
- Global WeatherDaySlot/WeatherHourSlot arrays initialized once at boot.
- CentralPanelCtx consolidates references to multiple wrappers and flags.

**Section sources**
- [tab5_custom.cpp:7-8](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L7-L8)
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [architecture.md:104-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L109)

### Flash Storage Efficiency
- OTA settings include yield during erase to avoid CPU stalls and improve stability.
- Logging level set to INFO by default; DEBUG logs are compiled out unless explicitly enabled, saving flash space and runtime overhead.
- Avoid excessive logging in hot paths; rely on structured events and targeted diagnostics.

**Section sources**
- [tab5-hardware.yaml:17-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L17-L21)
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)

### CPU Optimization: Push-Only Architecture Benefits
- Zero polling from the device means near-zero CPU/network usage when nothing changes.
- Traffic pacing on the HA side prevents TCP socket exhaustion alongside I2S streaming.
- Event-driven updates ensure the device only processes relevant changes.

Best practices:
- Ensure HA-side automations reliably push all state changes; add guard automations and continue_on_error where appropriate.
- Batch related updates into single service calls using delimited payloads.

**Section sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)
- [architecture.md:191-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L220)

### LVGL Rendering Optimizations for Smooth Animations
- Lightweight animations with reduced durations and amplitudes to minimize repaint cost.
- Crossfade transitions instead of heavy transforms for full-screen layers.
- Icon roll-in effects with staggered delays to create smooth visual feedback without excessive redraws.
- Preallocated LVGL pools for games; objects are recycled via show/hide and position updates.

Animation constants and helpers:
- UIAnim namespace centralizes durations and offsets for consistent, optimized motion.
- Helper functions encapsulate animation callbacks and lifecycle management.

**Section sources**
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)
- [tab5_custom.h:153-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L153-L193)
- [tab5_custom.cpp:1824-1940](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1824-L1940)
- [tab5_custom.cpp:2353-2383](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2353-L2383)

### Efficient Data Packing Methods
- Multi-valued datasets are serialized into semicolon-delimited strings and parsed in a single pass.
- Atomic LVGL updates after parsing avoid intermediate redraws and reduce UI jitter.
- Payload sizes are bounded to prevent buffer overflows and OOM conditions.

Parsing and update flow:
- Services receive payloads and invoke C++ parsers.
- Parsers tokenize and update structs; UI helpers then apply changes to LVGL widgets.

**Section sources**
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [architecture.md:210-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L210-L220)
- [tab5_custom.cpp:14-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L18)

### Profiling Techniques Using the Console Overlay’s SYSTEM Card
- The SYSTEM card displays uptime, CPU temperature, and loop time.
- An interval updates diagnostic metrics when the console is visible, minimizing overhead when hidden.
- Network info (SSID, IP, RSSI) and HA connection status are shown for operational visibility.

Usage tips:
- Open the console via the dedicated button to view real-time diagnostics.
- Monitor loop time spikes to identify heavy operations or blocking code.
- Track CPU temperature under load to assess thermal throttling risks.

**Section sources**
- [console_sys.yaml:137-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L137-L186)
- [tab5-sensors-diagnostics.yaml:286-308](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L308)

### Memory Allocation Patterns: Examples
- Fixed-size char buffers for parsing and formatting (e.g., snprintf into small buffers).
- Global arrays for forecast slots and UI contexts to avoid repeated allocations.
- PSRAM-backed stacks for audio tasks to preserve internal SRAM.

Where to look:
- Parsing utilities and UTF-8 normalization routines use local char buffers.
- Global slot arrays are declared and initialized at boot.
- Audio task stack placement is configured in hardware YAML.

**Section sources**
- [tab5_custom.cpp:74-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L74-L101)
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)

### Animation Performance Tuning: Examples
- Reduce animation duration and offset to lower repaint cost.
- Use crossfades for full-screen layer transitions to avoid expensive transforms.
- Stagger icon roll-ins to create fluid transitions without overwhelming the renderer.

References:
- UIAnim constants define durations and offsets.
- Transition helpers implement reusable animation callbacks.
- Forecast icon roll-in uses delayed entry to sequence visuals.

**Section sources**
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)
- [tab5_custom.h:173-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L173-L193)
- [tab5_custom.cpp:2363-2383](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2363-L2383)

### Battery Life Optimization Strategies
- Push-only architecture eliminates polling, reducing Wi-Fi radio wake-ups.
- Adaptive IMU polling reduces frequency when not needed (games open vs. rest).
- Minimize logging verbosity in production builds to reduce CPU and serial overhead.
- Use PSRAM for non-critical buffers to keep SRAM available for fast operations.

**Section sources**
- [0001-push-only-zero-polling.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L13-L17)
- [architecture.md:224-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L235)
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)

### Common Bottlenecks and Solutions
- String handling: Replace std::string concatenation in hot paths with fixed buffers and tokenizers.
- Event-driven updates: Ensure HA pushes complete datasets via bulk services; avoid per-field calls.
- Sensor polling: Use adaptive rates and conditional updates (e.g., only when console is visible).

Mitigations:
- Tokenize payloads in-place with strtok_r and bounded buffers.
- Centralize LVGL updates behind guarded helpers to prevent redundant work.
- Gate diagnostic updates behind visibility checks to avoid unnecessary UI calls.

**Section sources**
- [tab5_custom.cpp:7-8](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L7-L8)
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [tab5-sensors-diagnostics.yaml:286-308](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L308)

## Dependency Analysis
The system’s dependencies center around the hardware configuration, LVGL UI, diagnostics, and C++ logic. The push-only model decouples the device from polling responsibilities, while data packing reduces network and CPU load.

```mermaid
graph LR
HW["tab5-hardware.yaml"] --> UI["tab5-lvgl.yaml"]
HW --> DIAG["tab5-sensors-diagnostics.yaml"]
DIAG --> CONSOLE["console_sys.yaml"]
UI --> LOGIC["tab5_custom.cpp/.h"]
DIAG --> LOGIC
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-sensors-diagnostics.yaml:16-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L23)
- [console_sys.yaml:34-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L57)
- [tab5_custom.cpp:14-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L18)

**Section sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-sensors-diagnostics.yaml:16-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L23)
- [console_sys.yaml:34-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L57)
- [tab5_custom.cpp:14-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L18)

## Performance Considerations
- Prefer PSRAM for large, non-hot buffers; keep critical paths in SRAM.
- Use push-only updates and batched payloads to minimize network and CPU usage.
- Optimize LVGL animations with shorter durations and minimal repaint regions.
- Profile with the SYSTEM card to detect loop time spikes and adjust accordingly.
- Avoid dynamic allocations in tight loops; use fixed buffers and preallocated structures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If the screen remains black after software restarts, ensure proper reset timing for the display via GPIO expander and avoid relying solely on logger verbosity.
- Monitor loop time and CPU temperature via the SYSTEM card; high values indicate heavy processing or thermal throttling.
- Check Wi-Fi signal and HA connectivity in the console overlay; intermittent connections can cause stale UI if pushes fail.
- Validate payload formats between HA and device; mismatches can lead to silent failures due to lack of schema validation.

**Section sources**
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [console_sys.yaml:137-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L137-L186)
- [tab5-sensors-diagnostics.yaml:286-308](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L308)
- [0003-data-packing-delimited-strings.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L13-L17)

## Conclusion
The Tab5 achieves high performance through a combination of push-only architecture, efficient data packing, careful memory management leveraging PSRAM and SRAM, and optimized LVGL rendering. The diagnostics console enables continuous monitoring of loop times, CPU temperature, and resource usage. By following the outlined strategies—fixed buffers, preallocated structures, lightweight animations, and event-driven updates—you can maintain smooth interactions and extend battery life while avoiding common bottlenecks.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Key Metrics and Where to Observe Them
- SRAM/PSRAM usage and fragmentation: Console MEMORY card
- Loop time: Console SYSTEM card
- CPU temperature: Console SYSTEM card
- Wi-Fi SSID/IP/RSSI and HA status: Console NETWORK card

**Section sources**
- [console_sys.yaml:59-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L186)
- [tab5-sensors-diagnostics.yaml:286-308](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L308)

### Appendix B: Animation Constants Reference
- Panel, popup, swipe, alert durations and offsets are centralized in UIAnim for consistency and performance tuning.

**Section sources**
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)