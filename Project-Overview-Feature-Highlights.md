# Feature Highlights

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [Tab5/README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
- [docs/architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [docs/screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [docs/voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [Tab5/ui_components/climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [Tab5/ui_components/light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [Tab5/ui_components/forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [Tab5/ui_components/moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [Tab5/ui_components/game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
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
This document highlights the user-facing capabilities of the Tab5 project: a single-page, push-only smart-home dashboard for the M5Stack Tab5 V2 (ESP32-P4). It showcases weather monitoring with 15-day forecasts, climate control via an arc thermostat, light management with brightness arcs and color presets, plant monitoring with BLE sensor integration, voice assistant features including wake-word detection ("Ok Nabu"), local STT/TTS pipeline, and conversation mode with LLM integration, plus an arcade collection of eight games, a calendar/planning system, TV remote control, and a diagnostics console. The design emphasizes zero-polling, offline resilience, and energy efficiency so the device stays responsive even when Home Assistant is unavailable.

## Project Structure
The dashboard lives on one 1280×720 LVGL page with popups and overlays for each feature. Weather, climate, lights, plants, calendar, assistant, TV remote, and console are all reachable from the main screen by taps or long presses; swipe gestures paginate the forecast windows. Arcade games use dedicated fullscreen pages that are excluded from swipe navigation.

```mermaid
graph TB
A["Main Page<br/>page_main"] --> B["Weather Forecast<br/>hourly + daily"]
A --> C["Climate Card<br/>popup"]
A --> D["Lights Popup"]
A --> E["Plant Moisture<br/>BLE sensors"]
A --> F["Calendar Popup"]
A --> G["Assistant Popup"]
A --> H["TV Remote Popup"]
A --> I["System Console"]
A --> J["Arcade Selector<br/>page_arcade"]
J --> K["Game Pages<br/>skip: true"]
```

**Diagram sources**
- [docs/screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [Tab5/README.md:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L13-L16)

**Section sources**
- [docs/screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [Tab5/README.md:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L13-L16)

## Core Components
- Smart home dashboard: time/date, indoor temp/humidity, quick actions, rotating central card (planning/rain/alerts/info), bottom region toggling between weather and switches.
- Weather: swipeable hourly (next 15 slots) and daily (15 days across 3 windows) forecasts with color-coded temperatures and condition icons.
- Climate: compact card and near-fullscreen popup with stacked HVAC modes, 320 px arc thermostat with optimistic target and debounced updates, presets (eco/boost/quiet), and airflow controls.
- Lights: near-fullscreen popup with light selector, live brightness arc with percentage readout and shortcuts, named whites and round color swatches.
- Plants: up to five BLE soil moisture sensors shown in four sorted slots with color coding; long press opens detail cards showing moisture %, watering status, fertility (EC µS/cm), light (lx), temperature, and battery.
- Calendar: monthly grid computed locally from SNTP with work hours inside cells and markers for holidays, school holidays, appointments, birthdays; day tap opens details enriched by Home Assistant on demand.
- Voice assistant: on-device wake-word detection ("Ok Nabu"), microphone icon shows pipeline state, push-to-talk, second wake word "Stop" for shutter stop, and conversation mode with optional LLM routing.
- Arcade: eight fullscreen game consoles with unique controls and NVS persistence, zero HA/network dependency.
- TV remote: Samsung IR remote overlay sending commands through Home Assistant remote services.
- System console: memory/network/system diagnostics, volume, and HA management buttons with confirm overlays.

**Section sources**
- [README.md:92-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L92-L112)
- [docs/screens.md:25-226](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L25-L226)
- [Tab5/README.md:121-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L188)

## Architecture Overview
Tab5 uses a push-only architecture: Home Assistant detects changes and calls ESPHome API services to update LVGL widgets in one pass. Data payloads are packed into delimited strings to minimize network calls. All UI logic runs in native LVGL at 60 FPS; no web stack, no polling. Offline resilience keeps last known state visible and allows clock, arcade, and console to remain usable.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant FW as "Firmware (LVGL)"
HA->>ESP : "tab5_maj_* service call"
ESP->>FW : "payload (packed string)"
FW->>FW : "parse_and_update_*() C++"
FW-->>HA : "UI updated (no poll)"
```

**Diagram sources**
- [docs/architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

**Section sources**
- [docs/architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

## Detailed Component Analysis

### Weather Monitoring (15-Day Forecasts)
- Hourly window: next 15 time slots with time, color-coded temperature, rainfall in mm, and two-layer weather icons.
- Daily window: 15-day forecast split across three swipeable pages (5 days per page) with color-coded day names, dual-layer condition icons, and max/min temperatures.
- Tapping a day’s temperature temporarily shows that day’s schedule in the central card.

```mermaid
flowchart TD
Start(["Forecast Update"]) --> Parse["Parse bulk payload"]
Parse --> Hourly{"Hourly window?"}
Hourly --> |Yes| UpdateH["Update 5 hourly cards"]
Hourly --> |No| Daily{"Daily window?"}
Daily --> |Yes| UpdateD["Update 5 daily cards"]
Daily --> |No| End(["Idle"])
UpdateH --> End
UpdateD --> End
```

**Diagram sources**
- [Tab5/README.md:71-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L89)
- [docs/screens.md:59-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L59-L73)

**Section sources**
- [docs/screens.md:59-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L59-L73)
- [Tab5/ui_components/forecast_daily.yaml:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L16)

### Climate Control (Arc Thermostat)
- Compact card shows current and target temperature with +/- buttons.
- Near-fullscreen popup includes stacked HVAC modes (cool/heat/dry/fan/off), a 320 px arc thermostat with optimistic target display and debounced updates, presets (eco/boost/quiet), and airflow controls (swing/windnice). Controls dim when AC is off.

```mermaid
sequenceDiagram
participant U as "User"
participant P as "Climate Popup"
participant S as "Debounce Script"
participant H as "Home Assistant"
U->>P : "Adjust arc or +/-"
P->>P : "Optimistic target update"
P->>S : "Debounce (250 ms)"
S->>H : "climate.set_temperature"
H-->>P : "State push updates UI"
```

**Diagram sources**
- [Tab5/ui_components/climate_popup.yaml:112-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L184)
- [docs/screens.md:90-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L104)

**Section sources**
- [Tab5/ui_components/climate_popup.yaml:1-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L24)
- [docs/screens.md:90-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L104)

### Light Management (Brightness Arcs and Color Presets)
- Near-fullscreen popup with three glass cards: light selector (Chambre/Salon/LEDs), On/Off and all-off, live brightness arc with percentage readout and 10/35/65/100% shortcuts, and color presets (named whites and 12 round swatches).
- Brightness updates are debounced to send one command per gesture.

```mermaid
flowchart TD
Drag["Drag brightness arc"] --> Live["Update % label live"]
Live --> Debounce["Debounce (200 ms)"]
Debounce --> Send["light.turn_on(entity, brightness)"]
Send --> Sync["Sync arc from HA brightness"]
```

**Diagram sources**
- [Tab5/ui_components/light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [docs/screens.md:207-218](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L207-L218)

**Section sources**
- [Tab5/ui_components/light_popup.yaml:1-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L19)
- [docs/screens.md:207-218](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L207-L218)

### Plant Monitoring (BLE Sensor Integration)
- Up to five BLE soil moisture sensors displayed in four sorted slots (driest, 2nd driest, median “Moy:”, wettest) with color coding (red ≤ 14%, green 30–80%, blue ≥ 80%).
- Long press opens detail cards per sensor showing moisture %, watering status, fertility (EC µS/cm), light (lx), temperature, and battery.

```mermaid
flowchart TD
Sensors["moisture_1..5 updates"] --> Sort["sort_and_update_moisture_slots()"]
Sort --> Slots["Map to 4 slots by rank"]
Slots --> UI["Update icons + labels + colors"]
UI --> Detail["Long press → detail popup"]
```

**Diagram sources**
- [Tab5/ui_components/moisture_sensors.yaml:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L13)
- [docs/screens.md:107-124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L124)

**Section sources**
- [Tab5/ui_components/moisture_sensors.yaml:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L13)
- [docs/screens.md:107-124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L124)

### Voice Assistant (Wake Word, Local STT/TTS, Conversation Mode)
- Wake-word detection runs locally with "Ok Nabu"; microphone icon reflects pipeline state (idle/listening/processing/speaking/error).
- Push-to-talk supported; second wake word "Stop" arms only while roller shutter moves to halt it instantly.
- Two modes: standard Home Assistant agent or Discussion mode routed to an optional LLM engine.
- Audio captured at 16 kHz/16-bit over I2S; TTS played via ES8388 DAC with careful boot sequencing to avoid pops.

```mermaid
sequenceDiagram
participant Mic as "Mic (I2S)"
participant WW as "Wake Word (okay_nabu)"
participant HA as "Voice Pipeline"
participant TTS as "TTS (Wyoming Piper/Cloud)"
participant Spk as "Speaker (ES8388)"
Mic->>WW : "Audio frames"
WW-->>HA : "Wake detected"
HA->>HA : "STT + Intent"
HA-->>TTS : "Text response"
TTS-->>Spk : "Audio stream"
```

**Diagram sources**
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [docs/voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [docs/voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)

**Section sources**
- [docs/voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [docs/voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [docs/voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)

### Arcade Games Collection (8 Consoles)
- Eight fullscreen game consoles, each a dedicated LVGL page declared skip: true so swipe cannot reach them.
- Shared architecture: YAML containers only, content built in C++, lv_timer created on open/destroyed on close, pre-allocated LVGL pools, NVS persistence, zero HA/network dependency.
- Unique controls per game: tilt (Fil d’Or, Arcanoïde), touch D-pad (Coureur d’Or), portrait orientation flip (Neon Apron), touch (Go Tab, Trial Poursuite, Dames Tab, Roi Noir).

```mermaid
classDiagram
class GameSelector {
+open()
+close_all()
}
class Marble {
+open()
+close()
+on_imu(ax,ay,az)
}
class Arkanoid {
+open()
+close()
+on_imu(ax,ay,az)
}
class Pinball {
+open()
+close()
+on_imu(ax,ay,az)
}
class Lode {
+open()
+close()
}
class Go {
+open()
+close()
}
class Trivia {
+open()
+close()
}
class Draughts {
+open()
+close()
}
class Chess {
+open()
+close()
}
GameSelector --> Marble : "launch"
GameSelector --> Arkanoid : "launch"
GameSelector --> Pinball : "launch"
GameSelector --> Lode : "launch"
GameSelector --> Go : "launch"
GameSelector --> Trivia : "launch"
GameSelector --> Draughts : "launch"
GameSelector --> Chess : "launch"
```

**Diagram sources**
- [Tab5/README.md:121-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L188)
- [Tab5/ui_components/game_selector.yaml:14-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L14-L27)

**Section sources**
- [Tab5/README.md:121-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L188)
- [Tab5/ui_components/game_selector.yaml:14-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L14-L27)

### Calendar and Planning System
- Monthly calendar computed locally from SNTP with work hours printed inside cells and markers for public holidays, school holidays, appointments, and birthdays.
- Day tap opens detail sub-popup; Home Assistant enriches data on demand.

```mermaid
flowchart TD
Open["Open calendar"] --> Render["Render 7x6 grid (SNTP)"]
Render --> Enrich["On-demand HA enrichment"]
Enrich --> Cells["Work hours + markers"]
Cells --> Detail["Tap day → detail popup"]
```

**Diagram sources**
- [docs/screens.md:127-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L127-L140)

**Section sources**
- [docs/screens.md:127-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L127-L140)

### TV Remote Control
- Near-fullscreen Samsung remote overlay sends commands via Home Assistant remote services; power toggle and pad/volume/channel keys available.

**Section sources**
- [docs/screens.md:221-226](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L221-L226)

### System Console (Diagnostics)
- Modal with four glass cards: memory usage, network status, system info (uptime, CPU temp, loop time, volume), and HA management (re-push screen, reload automations, restart HA/reboot behind confirm overlays).

**Section sources**
- [docs/screens.md:193-204](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L193-L204)

## Dependency Analysis
- Push-only data flow: Home Assistant triggers ESPHome API services; firmware parses payloads and updates LVGL widgets without polling.
- Centralized C++ helpers ensure safe UI updates and consistent color mapping; YAML components include reusable templates for consistency.
- IMU polling adapts to active game to balance responsiveness and power.

```mermaid
graph LR
HA["Home Assistant"] -- "tab5_maj_* services" --> ESP["ESPHome API"]
ESP -- "C++ parsers" --> LVGL["LVGL Widgets"]
LVGL -- "User input" --> Scripts["Scripts/Lambdas"]
Scripts -- "HA services" --> HA
```

**Diagram sources**
- [docs/architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

**Section sources**
- [docs/architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

## Performance Considerations
- Zero-polling: device never requests state; CPU stays near idle until pushes arrive.
- Data packing: large datasets (e.g., 15-day forecast) sent as delimited strings and parsed once in C++.
- LVGL optimization: global styles reduce allocations; pre-allocated widget pools in games avoid heap churn.
- Adaptive IMU polling: increases frequency only when tilt-controlled games are open.
- Traffic pacing: delays between pushes prevent collisions with I2S audio streams during TTS playback.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Use the system console to re-push the screen, reload automations, restart HA, or reboot the device safely with confirm overlays.
- For logs and payloads, use esphome logs; the console is not a log viewer.
- If the screen freezes, trigger a screen re-push from the console to reset the push flag and automation.

**Section sources**
- [docs/screens.md:193-204](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L193-L204)

## Conclusion
Tab5 delivers a responsive, offline-resilient smart-home dashboard with rich weather visualization, precise climate and light controls, BLE plant monitoring, a capable voice assistant, a full arcade suite, planning tools, TV remote control, and diagnostics—all driven by a push-only architecture that minimizes network traffic and keeps the device efficient and reliable.

[No sources needed since this section summarizes without analyzing specific files]