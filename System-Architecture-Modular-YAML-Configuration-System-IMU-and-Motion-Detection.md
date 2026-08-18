# IMU and Motion Detection

<cite>
**Referenced Files in This Document**
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [lode_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [draughts_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp)
- [go_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp)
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
This document explains the Inertial Measurement Unit (IMU) and motion detection system used by the Tab5 device, focusing on configuration, gesture recognition, tilt-based input handling, thresholds, calibration, integration with games and device orientation features, and power management considerations. The core configuration is defined in tab5-imu.yaml and integrates with the hardware layer in tab5-hardware.yaml. Game logic consumes IMU data via a common callback interface to implement tilt controls and shake gestures.

## Project Structure
The IMU subsystem spans YAML configuration and C++ game modules:
- IMU platform and sensors are configured in tab5-imu.yaml using ESPHome’s motion component for the BMI270 sensor.
- Hardware bus and I2C settings are defined in tab5-hardware.yaml.
- Games expose an on_imu(ax, ay, az) API that receives acceleration samples and implement tilt control or shake gestures.

```mermaid
graph TB
subgraph "ESPHome Config"
A["tab5-imu.yaml<br/>motion + sensor + interval"]
B["tab5-hardware.yaml<br/>I2C bus, peripherals"]
end
subgraph "Runtime"
C["BMI270 IMU<br/>accel/gyro/temp"]
D["Games<br/>Marble, Arkanoid, Lode, Go, Trivia,<br/>Chess, Draughts, Pinball"]
end
B --> C
A --> C
C --> D
```

**Diagram sources**
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [tab5-hardware.yaml:100-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L105)

**Section sources**
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [tab5-hardware.yaml:100-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L105)

## Core Components
- IMU platform: BMI270 on I2C bus at 400 kHz, address 0x68. Accelerometer range 4G, ODR 100 Hz; gyroscope range 2000 DPS, ODR 200 Hz.
- Sensors:
  - Internal acceleration axes X/Y/Z used locally for game input and tap-to-wake.
  - Diagnostic sensors for pitch, roll, and temperature throttled to 60 seconds to avoid flooding Home Assistant.
- Tap-to-wake: Detects sharp taps via acceleration magnitude threshold and debouncing; toggles backlight.
- Adaptive polling: Update interval switches between 100 ms (idle) and ~33 ms (active game) based on which games are open.

Key behaviors:
- Acceleration values are read per cycle and dispatched to each game’s on_imu handler.
- Z-axis update triggers batched processing to minimize overhead.
- Pitch/roll/temperature are exposed as diagnostic entities with heavy throttling.

**Section sources**
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [tab5-imu.yaml:32-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L87)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

## Architecture Overview
The IMU pipeline reads raw acceleration from the BMI270 at a dynamic rate, then fans out the sample to all active games and optionally triggers tap-to-wake. Diagnostic orientation and temperature are published infrequently.

```mermaid
sequenceDiagram
participant IMU as "BMI270"
participant ESPhome as "ESPHome motion"
participant Lambda as "on_value lambda"
participant Games as "Game on_imu()"
participant Diag as "Diagnostic sensors"
loop Every update_interval
IMU-->>ESPhome : accel_x/y/z
ESPhome->>Lambda : on_value(z)
Lambda->>Games : on_imu(ax, ay, az)
alt Tap-to-wake enabled
Lambda->>Lambda : compute magnitude, debounce
Lambda->>ESPhome : turn_on backlight if tap detected
end
end
Note over Diag : pitch/roll/temp throttled to 60s
```

**Diagram sources**
- [tab5-imu.yaml:21-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L21-L30)
- [tab5-imu.yaml:45-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L45-L87)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)
- [tab5-imu.yaml:125-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L125-L144)

## Detailed Component Analysis

### IMU Configuration and Data Flow
- Platform setup defines accelerometer and gyroscope ranges and ODRs.
- Acceleration sensors are internal to avoid HA message overload; only pitch, roll, and temperature are exposed.
- The Z-axis on_value handler collects X/Y/Z and dispatches to games and tap-to-wake logic.
- Diagnostic sensors use throttle filters to limit updates to once per minute.

```mermaid
flowchart TD
Start(["IMU update"]) --> Read["Read accel X/Y/Z"]
Read --> Dispatch{"Z updated?"}
Dispatch --> |Yes| Batch["Batch process X/Y/Z"]
Batch --> Games["Call each game::on_imu(ax,ay,az)"]
Batch --> TapCheck{"Tap-to-wake enabled?"}
TapCheck --> |Yes| Magnitude["Compute |a| and debounce"]
Magnitude --> |Threshold met| Backlight["Turn on backlight"]
TapCheck --> |No| End(["Done"])
Dispatch --> |No| End
```

**Diagram sources**
- [tab5-imu.yaml:45-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L45-L87)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)

**Section sources**
- [tab5-imu.yaml:21-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L21-L30)
- [tab5-imu.yaml:45-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L45-L87)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)

### Gesture Recognition Algorithms
- Tap-to-wake: Uses acceleration magnitude threshold with a 500 ms debounce window to detect taps and wake the display.
- Shake gestures: Some games interpret strong shakes as requests (e.g., hint in Chess/Draughts). These rely on short bursts of high acceleration rather than continuous tilt.

Implementation notes:
- Tap detection computes Euclidean magnitude across X/Y/Z and enforces a minimum time between events.
- Shake-based gestures are handled within individual games’ on_imu logic and UI flows.

**Section sources**
- [tab5-imu.yaml:76-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L76-L86)
- [chess_game.cpp:1711-1715](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1711-L1715)
- [draughts_game.cpp:1509-1515](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1509-L1515)

### Tilt-Based Input Handling
- Games receive raw acceleration samples and apply smoothing and calibration offsets to derive tilt inputs.
- Examples:
  - Marble uses smoothed tilt values for ball movement.
  - Arkanoid maps screen X to negative tilt Y after rotation correction and smooths it.
  - Lode applies smoothing and axis mapping for directional control.

Calibration:
- Each game provides a calibration routine that captures current raw X/Y to establish offsets, resetting tilt state accordingly.

```mermaid
classDiagram
class Marble {
+on_imu(ax, ay, az)
-g_tilt_x
-g_tilt_y
+calibrate()
}
class Arkanoid {
+on_imu(ax, ay, az)
-g_raw_x
-g_raw_y
+calibrate()
}
class Lode {
+on_imu(ax, ay, az)
-g_raw_x
-g_raw_y
+calibrate()
}
Marbles <.. Arkanoid : "same IMU source"
Marbles <.. Lode : "same IMU source"
```

**Diagram sources**
- [marble_game.cpp:375-378](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L375-L378)
- [arkanoid_game.cpp:1391-1402](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1391-L1402)
- [lode_game.cpp:1849-1869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1849-L1869)

**Section sources**
- [marble_game.cpp:375-378](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L375-L378)
- [arkanoid_game.cpp:1391-1402](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1391-L1402)
- [lode_game.cpp:1849-1869](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1849-L1869)

### Motion Detection Thresholds
- Tap-to-wake threshold: Acceleration magnitude greater than approximately 2.5 g triggers a wake event, with a 500 ms debounce to prevent multiple triggers.
- Shake-based hints: Games rely on sharp acceleration spikes; exact thresholds are implemented per game and typically involve detecting short-duration peaks.

Operational guidance:
- Keep the device stable when calibrating to ensure accurate offsets.
- Avoid excessive tapping during gameplay to prevent unintended wake-ups.

**Section sources**
- [tab5-imu.yaml:76-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L76-L86)

### Calibration Procedures
- Calibration captures current raw acceleration on X/Y axes and stores them as offsets.
- After calibration, tilt states are reset so subsequent movements are relative to the new baseline.
- Available in game menus (e.g., “Recalibrate flat” in Lode), ensuring users can recalibrate while holding the device level.

Steps:
1. Place the device on a flat surface.
2. Open the relevant game menu and select calibration.
3. Confirm the action; the system records offsets and resets tilt state.

**Section sources**
- [arkanoid_game.cpp:1397-1402](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1397-L1402)
- [lode_game.cpp:2007-2013](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2007-L2013)

### Integration with Game Controls and Device Orientation
- All supported games subscribe to IMU data via on_imu and implement their own tilt mapping and smoothing.
- Device orientation diagnostics (pitch/roll) are available as throttled sensors for monitoring or automation.
- Temperature is also exposed for diagnostics.

Integration points:
- Games check if they are open to decide whether to consume IMU data actively.
- The adaptive polling ensures responsive tilt when games are open and reduces frequency otherwise.

**Section sources**
- [tab5-imu.yaml:60-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L74)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)

### Power Management Aspects and Battery Life Impact
- Adaptive polling:
  - Idle: 100 ms update interval (~10 Hz) sufficient for tap-to-wake and low-frequency tasks.
  - Active: ~33 ms update interval (~30 Hz) when specific games are open to ensure responsive tilt.
- Throttled diagnostics:
  - Pitch, roll, and temperature are limited to one update per minute to reduce network traffic and CPU usage.
- Internal acceleration sensors:
  - Marked internal to avoid publishing to Home Assistant, reducing API load and power consumption.

Impact:
- Lower polling rates when idle conserve battery.
- Higher polling rates during gameplay improve responsiveness but increase power draw temporarily.
- Throttling diagnostics prevents unnecessary network activity and background processing.

**Section sources**
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)
- [tab5-imu.yaml:32-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L48)

## Dependency Analysis
The IMU depends on the I2C bus and interacts with multiple game modules. The following diagram shows key dependencies:

```mermaid
graph LR
HW["tab5-hardware.yaml<br/>I2C bus"] --> IMU["tab5-imu.yaml<br/>BMI270 motion"]
IMU --> MARBLE["marble_game.cpp<br/>on_imu"]
IMU --> ARKANOID["arkanoid_game.cpp<br/>on_imu"]
IMU --> LODE["lode_game.cpp<br/>on_imu"]
IMU --> CHESS["chess_game.cpp<br/>on_imu"]
IMU --> DRAUGHTS["draughts_game.cpp<br/>on_imu"]
IMU --> GO["go_game.cpp<br/>on_imu"]
```

**Diagram sources**
- [tab5-hardware.yaml:100-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L105)
- [tab5-imu.yaml:21-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L21-L30)
- [tab5-imu.yaml:60-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L74)

**Section sources**
- [tab5-hardware.yaml:100-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L105)
- [tab5-imu.yaml:21-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L21-L30)
- [tab5-imu.yaml:60-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L74)

## Performance Considerations
- Polling strategy:
  - Dynamic interval switching balances responsiveness and power efficiency.
  - Games requiring precise tilt control operate at higher frequency; others remain at lower frequency.
- Sensor filtering:
  - Throttling diagnostic sensors avoids overwhelming Home Assistant and reduces CPU/network usage.
- Local processing:
  - Acceleration axes are internal to minimize overhead; only necessary diagnostics are published.

Recommendations:
- Keep adaptive polling enabled to optimize battery life.
- Use calibration before gameplay to ensure accurate tilt response.
- Monitor diagnostic sensors sparingly to avoid unnecessary network traffic.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unresponsive tilt:
  - Verify the correct game is open; adaptive polling increases frequency only for specific games.
  - Recalibrate the device on a flat surface.
- False wake-ups:
  - Ensure tap-to-wake is enabled only when desired; adjust behavior by toggling the switch.
  - Check for accidental taps exceeding the magnitude threshold.
- Excessive Home Assistant messages:
  - Confirm diagnostic sensors are throttled; do not remove throttle filters.
- High CPU usage:
  - Ensure acceleration axes remain internal; avoid enabling external publication.

**Section sources**
- [tab5-imu.yaml:76-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L76-L86)
- [tab5-imu.yaml:88-108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L108)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

## Conclusion
The Tab5 IMU system leverages a BMI270 sensor with adaptive polling to balance responsiveness and power efficiency. It provides robust tilt-based input for games and reliable tap-to-wake functionality. Calibration routines ensure accurate control, while throttled diagnostics keep the system efficient. By understanding thresholds, calibration procedures, and integration points, users can optimize both performance and battery life.

[No sources needed since this section summarizes without analyzing specific files]