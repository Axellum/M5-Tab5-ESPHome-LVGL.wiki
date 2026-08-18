# Memory Management

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [go_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp)
- [go_engine.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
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

## Introduction
This document explains how the Tab5 embedded system manages memory across PSRAM, internal SRAM, and flash (NVS). It focuses on:
- PSRAM utilization for LVGL rendering and large buffers
- String storage optimization to avoid heap fragmentation
- Dynamic allocation strategies and memory pooling patterns
- SRAM optimization via static vs dynamic allocation and efficient data structures
- Flash efficiency using NVS with delayed writes and minimal footprint
- Practical examples of memory-efficient string handling, array optimizations, and garbage collection avoidance
- Memory profiling via console diagnostics and leak prevention strategies

## Project Structure
The Tab5 firmware is organized around ESPHome YAML configuration files that declare UI, hardware, and runtime behavior, complemented by C++ modules implementing core logic, games, and memory-sensitive algorithms. Key areas relevant to memory management:
- Hardware and PSRAM configuration
- LVGL UI layout and pages
- Central custom logic for parsing, formatting, and diagnostics
- Game modules with NVS persistence and memory-conscious designs

```mermaid
graph TB
subgraph "Hardware"
H1["ESP32-P4<br/>PSRAM enabled"]
H2["Display DSI<br/>LVGL"]
end
subgraph "UI Layer"
U1["tab5-lvgl.yaml<br/>Pages + widgets"]
end
subgraph "Core Logic"
C1["tab5_custom.cpp<br/>Parsing, UTF-8, diagnostics"]
C2["tab5-globals.yaml<br/>Shared state"]
end
subgraph "Games"
G1["go_game.cpp / go_engine.cpp<br/>NVS, stack pools"]
G2["arkanoid_game.cpp<br/>Preallocated LVGL pool"]
end
H1 --> U1
H2 --> U1
U1 --> C1
C1 --> C2
C1 --> G1
C1 --> G2
```

**Diagram sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)
- [go_engine.cpp:27-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L27-L43)
- [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)

**Section sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)

## Core Components
- PSRAM configuration enables external RAM usage for SDIO buffers and audio task stacks, reducing internal SRAM pressure.
- LVGL UI is declared declaratively; heavy workloads are offloaded to C++.
- Central custom module handles bulk payload parsing with stack buffers and avoids std::string allocations in hot paths.
- Games implement NVS persistence with delayed writes and preallocated LVGL objects to prevent runtime allocations during gameplay.

Key memory-related behaviors:
- PSRAM used for SDIO buffers and microphone wake-word task stack
- Internal SRAM metrics exposed via console diagnostics
- NVS write throttling to minimize flash wear and CPU stalls
- Static arrays and module-level scratch buffers replace deep recursion and large local stacks

**Section sources**
- [tab5-hardware.yaml:35-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L35-L35)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)
- [go_engine.cpp:27-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L27-L43)
- [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)

## Architecture Overview
The system separates concerns to optimize memory:
- YAML defines UI and hardware features without allocating runtime resources
- C++ centralizes parsing and rendering updates, using stack buffers and global caches
- Games encapsulate their own state and persistence, minimizing cross-module allocations

```mermaid
sequenceDiagram
participant HW as "ESP32-P4 + PSRAM"
participant LV as "LVGL (YAML)"
participant CORE as "tab5_custom.cpp"
participant GAME as "Game Modules"
participant NVS as "NVS (Flash)"
HW->>LV : Initialize display and PSRAM
LV->>CORE : Request UI updates (bulk payloads)
CORE->>CORE : Parse in-place with stack buffers
CORE-->>LV : Update labels/bars (no heap churn)
GAME->>GAME : Preallocate LVGL objects once
GAME->>NVS : Delayed persist_save() with min interval
CORE-->>HW : Report SRAM/PSRAM usage via console
```

**Diagram sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5_custom.cpp:338-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L353)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)

## Detailed Component Analysis

### PSRAM Utilization Patterns
- SDIO buffers moved to PSRAM to avoid internal SRAM exhaustion and crashes
- MicroWakeWord task stack placed in PSRAM to save ~3 KB of internal SRAM per task
- Online image decoding uses RGB565 format and resizing to reduce memory footprint

Practical implications:
- External RAM reduces contention on tight internal SRAM
- Lower risk of heap fragmentation in critical paths
- Image assets fit within constrained memory while maintaining acceptable quality

**Section sources**
- [tab5-hardware.yaml:35-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L35-L35)
- [tab5-hardware.yaml:290-293](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L293)
- [tab5-hardware.yaml:496-512](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L496-L512)

### LVGL Rendering in External RAM
- LVGL pages and widgets are declared in YAML; heavy logic stays in C++
- The system avoids creating or destroying LVGL objects at runtime in performance-critical paths
- Games preallocate all LVGL objects once and reuse them via show/hide/move operations

Optimization notes:
- Minimize dynamic LVGL object creation in loops
- Reuse containers and fonts defined at boot
- Keep UI updates lightweight; delegate complex calculations to C++

**Section sources**
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)

### String Storage Optimization
- Bulk payloads parsed in-place using a fixed-size stack buffer and strtok_r to avoid heap copies
- UTF-8 normalization functions operate on small buffers and return compact results
- Avoid std::string in hot paths; prefer char arrays and tokenizers

Benefits:
- Prevents heap fragmentation from repeated allocations
- Reduces peak memory usage during parsing bursts
- Keeps latency predictable under load

**Section sources**
- [tab5_custom.cpp:338-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L353)
- [tab5_custom.cpp:38-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L38-L101)

### Dynamic Allocation Strategies
- Prefer static arrays and module-level scratch buffers for algorithmic needs
- Use generation counters instead of memset to reset visited states efficiently
- Defer NVS writes to batch updates and reduce flash wear

Patterns observed:
- Module-level scratch arrays for graph traversal and board processing
- Generation-based marking to avoid costly resets
- Throttled NVS flushes with dirty flags and minimum intervals

**Section sources**
- [go_engine.cpp:27-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L27-L43)
- [go_engine.cpp:44-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L44-L52)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)

### SRAM Optimization Techniques
- Global and static arrays for frequently accessed data (e.g., weather slots, game boards)
- Stack buffers for temporary parsing and formatting
- Minimal use of dynamic containers in hot paths

Examples:
- Fixed-size arrays for day/hour forecast slots
- Local char buffers for tokenization and formatting
- Preallocated LVGL widget pools in games

**Section sources**
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)
- [tab5_custom.cpp:338-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L353)
- [go_game.cpp:128-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L128-L135)
- [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)

### Flash Storage Efficiency Through NVS
- Persist settings and game state with a magic key and versioned structure
- Delay writes using a dirty flag and minimum interval to avoid frequent flash cycles
- Force saves only at meaningful boundaries (menu transitions, game end, close)

Flow of NVS persistence:
- Stash changes into RAM-backed save structure
- Mark dirty and schedule flush after a time window
- On flush, write entire structure and sync

```mermaid
flowchart TD
Start(["Change detected"]) --> Stash["Stash settings/position in RAM"]
Stash --> SetDirty{"g_dirty = true"}
SetDirty --> Wait["Wait until NVS_MIN_MS elapsed"]
Wait --> Flush{"Force or interval reached?"}
Flush --> |No| Wait
Flush --> |Yes| Save["persist_save()<br/>write struct + sync"]
Save --> ClearDirty["Clear g_dirty<br/>update last_nvs"]
ClearDirty --> End(["Idle"])
```

**Diagram sources**
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)

**Section sources**
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)

### Memory-Efficient Data Structures
- Board and position structures sized to maximum grid dimensions
- Bitmask or compact fields where possible (e.g., days mask, flags)
- Generation counters replace full resets for visited sets

Impact:
- Predictable memory usage regardless of input size
- Reduced CPU overhead for clearing or copying large buffers
- Better cache locality due to compact layouts

**Section sources**
- [go_engine.cpp:27-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L27-L43)
- [tab5-globals.yaml:207-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L207-L210)

### Garbage Collection Avoidance Patterns
- No dynamic allocation in hot loops; reuse buffers and objects
- Avoid std::string in parsing; use char arrays and tokenizers
- Preallocate LVGL widgets once and toggle visibility

Guidelines:
- Keep hot paths free of new/delete and container growth
- Batch updates and defer expensive operations
- Use static/global caches for repeated computations

**Section sources**
- [tab5_custom.cpp:338-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L353)
- [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)

### Memory Profiling and Console Diagnostics
- Real-time SRAM and PSRAM usage displayed in the system console
- Fragmentation metric (largest free block) helps detect heap fragmentation
- Color-coded bars indicate thresholds for normal/warning/critical usage

Usage:
- Open the system console overlay to view live metrics
- Monitor spikes during bulk payload processing or AI thinking
- Correlate UI interactions with memory changes

**Section sources**
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)

## Dependency Analysis
Memory-related dependencies and coupling:
- YAML layers depend on C++ for parsing and rendering updates
- Games depend on NVS for persistence and on LVGL for UI
- Core logic depends on hardware configuration for PSRAM availability

```mermaid
graph LR
YAML["tab5-lvgl.yaml"] --> CORE["tab5_custom.cpp"]
CORE --> DIAG["Console Metrics"]
CORE --> GAME1["go_game.cpp"]
CORE --> GAME2["arkanoid_game.cpp"]
GAME1 --> NVS["NVS"]
GAME2 --> NVS
HW["tab5-hardware.yaml<br/>PSRAM config"] --> YAML
HW --> CORE
```

**Diagram sources**
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)

**Section sources**
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)

## Performance Considerations
- Use PSRAM for large buffers and task stacks to preserve internal SRAM
- Parse bulk payloads in-place with stack buffers to avoid heap churn
- Preallocate LVGL objects once; update visibility and positions instead of recreating
- Delay NVS writes to reduce flash wear and CPU stalls
- Monitor largest free block to detect fragmentation early

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Black screen after software reboot: ensure proper delay before display reset pin toggles
- High SRAM usage: check for excessive std::string usage in parsing; switch to stack buffers
- Frequent NVS writes: verify dirty flag and minimum interval logic; force saves only at boundaries
- Audio glitches: adjust speaker buffer duration and ensure PSRAM usage for streaming buffers

Diagnostic steps:
- Open system console to inspect SRAM/PSRAM percentages and fragmentation
- Correlate UI actions with memory spikes
- Validate NVS flush timing and forced saves

**Section sources**
- [tab5-hardware.yaml:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L79)
- [tab5_custom.cpp:1964-2010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1964-L2010)
- [go_game.cpp:324-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L324-L396)

## Conclusion
Tab5’s memory strategy centers on:
- Leveraging PSRAM for large buffers and task stacks
- Keeping internal SRAM lean with static arrays and stack buffers
- Deferring NVS writes to protect flash and reduce CPU overhead
- Preallocating LVGL objects and reusing them throughout runtime
- Monitoring memory via console diagnostics to catch fragmentation and leaks early

These practices collectively ensure stable, responsive performance on constrained embedded hardware while supporting rich UI and interactive games.

[No sources needed since this section summarizes without analyzing specific files]