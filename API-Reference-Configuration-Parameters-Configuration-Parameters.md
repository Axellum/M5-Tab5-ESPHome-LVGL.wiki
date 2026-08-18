# Configuration Parameters

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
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
This document provides comprehensive configuration documentation for the Tab5 system. It covers global variables, user entity mappings, WiFi credentials, and system settings. For each parameter group, it explains validation rules, defaults, acceptable ranges, environment-specific configuration, secrets management, security considerations, runtime behavior (including hot-reload and restart requirements), and performance tuning options. Examples are provided as references to existing YAML files with correct syntax and indentation.

## Project Structure
The Tab5 ESPHome project is composed of a root entry file that includes modular packages:
- Root entrypoint composes substitutions, includes custom C++ modules, defines boot sequence, and loads packages.
- Packages encapsulate concerns: globals, hardware, LVGL UI, API services, scripts, sensors, styles, alarm logic, IMU, and HA controls.

```mermaid
graph TB
A["tab5-ha-hmi.yaml"] --> B["Tab5/tab5-globals.yaml"]
A --> C["Tab5/tab5-hardware.yaml"]
A --> D["Tab5/tab5-lvgl.yaml"]
A --> E["Tab5/tab5-api-logic.yaml"]
A --> F["Tab5/tab5-scripts.yaml"]
A --> G["Tab5/tab5-sensors-diagnostics.yaml"]
A --> H["Tab5/tab5-sensors-domotique.yaml"]
A --> I["Tab5/tab5-styles.yaml"]
A --> J["Tab5/tab5-ui-tokens.yaml"]
A --> K["Tab5/tab5-alarm.yaml"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:1-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L1-L194)

## Core Components
This section summarizes the main configuration areas and their roles:
- Global variables: shared state across components (page index, climate modes, alerts, volume).
- Hardware: board, display, touch, audio, PSRAM, OTA, safe mode, I2C, GPIO expander.
- LVGL UI: pages, widgets, gestures, modals, fonts, colors, layout tokens.
- API logic: Home Assistant services that update UI and internal state.
- Scripts: reusable sequences for complex actions (volume debounce, calendar rendering, alarm flows).
- Sensors: diagnostics (WiFi, uptime, core temp, SNTP) and home automation entities (lights, climate, plants).
- Alarm: wake-up schedule, melody, TTS announcements, snooze, and ring control.
- User entities: mapping from Tab5 to Home Assistant entity IDs.

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-sensors-domotique.yaml:17-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L410)
- [tab5-alarm.yaml:28-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L28-L800)
- [user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)

## Architecture Overview
Configuration drives runtime behavior through a layered flow:
- Boot sequence initializes hardware, LVGL, and scripts; sets up time sync and pre-fetches data.
- Globals hold mutable state used by UI and scripts.
- API services receive payloads from Home Assistant and update globals/UI via C++ helpers.
- Scripts orchestrate complex interactions (e.g., calendar rendering, alarm ring loop).
- Sensors push updates into UI or trigger events.

```mermaid
sequenceDiagram
participant Boot as "Boot (tab5-ha-hmi)"
participant HW as "Hardware (tab5-hardware)"
participant LV as "LVGL (tab5-lvgl)"
participant API as "API Services (tab5-api-logic)"
participant S as "Scripts (tab5-scripts)"
participant G as "Globals (tab5-globals)"
Boot->>HW : Initialize display/audio/PSRAM
Boot->>LV : Resume LVGL, turn on backlight
Boot->>S : Run initial scripts (alarm refresh, rotator)
API-->>G : Update globals via services
S-->>LV : Render UI using globals
S-->>API : Call HA services when needed
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:116-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L221)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [tab5-api-logic.yaml:41-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L79)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Detailed Component Analysis

### Global Variables (Shared State)
Global variables define shared state between UI, scripts, and services. They include page indices, climate modes, alert flags, volume state, assistant popup state, calendar view state, and alarm-related flags.

Key parameters and behaviors:
- active_page: current page index (int, default 0).
- clim_target_temp: target temperature (float, default 20.0).
- volet_target_open / volet_en_mouvement: shutter target and movement flags (bool).
- va_stop_armed: voice assistant stop flag (bool).
- clim_hvac_mode / clim_preset_mode / clim_fan_mode / clim_swing_mode: HVAC state strings.
- has_alerts / has_rain / has_info: central panel content flags (bool).
- ha_alert_id_0..3: per-slot alert identifiers (string).
- system_volume / system_muted: volume level and mute state (float, bool).
- assist_popup_open / assist_text_size: assistant popup visibility and text size (bool, int).
- cal_view_year / cal_view_month / cal_detail_date: calendar navigation state (int, string).
- alarm_ringing / alarm_ring_cycle / alarm_ring_started / alarm_days_mask / alarm_skip_before: alarm runtime state and schedule mask (bool, int, uint32_t, uint8_t).

Validation and persistence:
- Types enforce value constraints at the ESPHome level (int, float, bool, std::string, uint32_t, uint8_t).
- restore_value toggles persistence across reboots for selected globals (e.g., conversation_mode, assist_text_size, alarm_days_mask, alarm_skip_before).

Runtime impact:
- UI reads these globals to render status, panels, and popups.
- Scripts update globals during interactions (e.g., volume changes, alert dismissals).
- API services write globals based on payloads (e.g., climate modes, alerts).

Hot-reload vs restart:
- Changing globals via services or scripts takes effect immediately without restart.
- Some structural changes (e.g., adding new globals) require recompilation and OTA.

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

### User Entity Mappings
User entity mappings connect Tab5 to Home Assistant entities. The example file lists placeholders for device trackers, media players, lights, climate, sensors, and plant metrics.

Parameters and usage:
- entity_tracker_pc / entity_tracker_tv: presence/status entities.
- entity_light_chambre / entity_light_salon / entity_light_bureau: light entities.
- entity_climate_salon: climate entity for temperature control.
- entity_tab5_pipeline_select: assistant pipeline selector.
- entity_primary_active / entity_push_automation: flags controlling push automations.
- Temperature/humidity sensors for rooms and plants.
- Plant moisture sensors (up to 5) and detailed metrics (EC, lux, temp, battery).

Validation and defaults:
- Values are substituted into ESPHome config via substitutions; must be valid Home Assistant entity IDs.
- Defaults are not enforced by ESPHome; incorrect IDs will cause missing states or errors.

Environment-specific configuration:
- Copy user_entities.example.yaml to user_entities.yaml and fill in your environment’s entity IDs.
- This file is gitignored alongside secrets.yaml to avoid committing sensitive mappings.

Security considerations:
- Keep user_entities.yaml out of version control.
- Ensure entity IDs do not expose internal topology beyond what is necessary.

Hot-reload vs restart:
- Updating entity IDs requires recompilation and OTA deployment.

Example reference:
- See the example mapping structure and comments for guidance.

**Section sources**
- [user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)
- [tab5-ha-hmi.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L8-L10)

### WiFi Credentials and Network Settings
WiFi configuration is centralized in the diagnostics sensors package and uses secrets for SSID/passwords. An AP fallback is configured for recovery.

Parameters:
- wifi.ssid / wifi.password: loaded from secrets.
- wifi.power_save_mode: set to NONE for consistent performance.
- wifi.ap.ssid / wifi.ap.password: fallback AP credentials from secrets.

Validation and ranges:
- SSID/password must match your network; invalid values prevent connection.
- AP password should be strong and unique for recovery access.

Environment-specific configuration:
- Store credentials in secrets.yaml and reference them via !secret.
- AP credentials are separate from primary network credentials.

Security considerations:
- Never commit secrets.yaml.
- Use strong passwords for AP and restrict physical access to the device.

Performance considerations:
- power_save_mode: NONE avoids sleep-induced latency.
- Ensure stable Wi-Fi; weak signals can degrade OTA and API connectivity.

Hot-reload vs restart:
- Changing Wi-Fi credentials requires reboot to reconnect.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L31)

### System Settings and Hardware Configuration
Core system settings include board, framework options, logger, PSRAM, OTA, safe mode, I2C, display, touch, audio, and media player.

Key parameters:
- esp32.board: esp32-p4-evboard; flash_size: 16MB; framework: esp-idf with advanced options (TCP window, yield during erase, CPU frequency).
- esp32_hosted: variant esp32c6 with SDIO pins and PSRAM usage.
- logger.level: INFO; baud_rate: 115200; hardware_uart: USB_SERIAL_JTAG; tx_buffer_size: 2048.
- psram.mode: hex; speed: 200MHz.
- ota.platform: esphome; password from secrets; on_end triggers restart button.
- safe_mode.num_attempts: 10; boot_is_good_after: 30s.
- i2c bus: sda/scl pins, frequency 400kHz; PI4IOE5V6408 expanders.
- display: mipi_dsi with ST7123 model, reset via expander, pixel mode RGB 16-bit.
- touchscreen: st7123 with interrupt/reset pins and calibration bounds.
- output/light: backlight PWM and monochromatic light with LVGL resume/pause hooks.
- i2s_audio/microphone/audio_adc/audio_dac/speaker: microphone and speaker setup with sample rates, bit depth, and buffer duration.
- media_player: speaker-based player with announcement pipeline format FLAC, sample rate 24000 Hz, mono.

Validation and ranges:
- Pins and frequencies must match hardware; incorrect values can cause crashes or non-functional peripherals.
- Audio buffer_duration and timeout affect playback stability; defaults tuned for streaming robustness.

Environment-specific configuration:
- Display model and pins are fixed for this hardware revision.
- Audio gain moved to analog stage (mic_gain) for better SNR; digital gain kept minimal.

Security considerations:
- OTA password stored in secrets.yaml.
- verify_ssl disabled for online_image fetching; consider enabling if serving images over HTTPS with trusted certs.

Performance considerations:
- PSRAM enabled for large buffers and image decoding.
- TCP window increased for stable OTA transfers.
- Logger buffer sized to reduce dropped logs under load.

Hot-reload vs restart:
- Most hardware changes require rebuild and OTA.
- Media player format/sample rate changes may require restart to apply cleanly.

**Section sources**
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)

### LVGL UI Configuration and Tokens
LVGL configuration defines pages, widgets, gestures, modal geometry, fonts, colors, and style definitions.

Key parameters:
- lvgl.pages: main page with gesture handling and widget tree; additional game pages with skip flag to bypass swipe navigation.
- lvgl.rotation: 270 degrees; color_depth: 16; buffer_size: 100%.
- tab5-ui-tokens: modal dimensions, header height, body offsets, calendar grid offset, assistant response Y position.
- tab5-styles: color palette, fonts (Roboto, Roboto Mono, Material Design Icons, weather icons, chess pieces), LVGL style definitions (glassmorphism cards, buttons, modals).

Validation and ranges:
- Modal tokens must remain consistent; changing modal_card_w/h affects all popups.
- Font glyph sets are trimmed to required characters to save flash.
- Style definitions use named colors; avoid hardcoding hex values in UI code.

Environment-specific configuration:
- Fonts and icons are embedded; ensure glyphs cover required locales.
- Game pages are isolated and toggle rotation only during gameplay.

Performance considerations:
- Buffer size 100% reduces redraw artifacts but increases RAM usage.
- Rotation support enabled via explicit rotation key to allow runtime changes for games.

Hot-reload vs restart:
- Widget changes and style updates require rebuild and OTA.
- Runtime rotation changes occur during gameplay via LVGL component handle.

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5-styles.yaml:19-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L478)

### API Services and Data Flow
API services define the contract between Home Assistant and Tab5. Each service receives a payload and updates UI/state via C++ helpers.

Services and parameters:
- tab5_maj_previsions_heures_bulk: hourly forecast bulk update (payload string).
- tab5_maj_previsions_jours_bulk: daily forecast bulk update (payload string); also invalidates alarm planning cache.
- tab5_maj_volet_etat: shutter state update (etat_physique string); enables/disables wake word “Stop” model during movement.
- tab5_maj_clim: climate update (target/current/mode/preset/fan/swing strings); recolors UI based on modes.
- tab5_maj_alerte_meteo_france: weather alert parsing (payload string with pipe-delimited fields); updates central panel and date color.
- tab5_maj_probabilites: UV/frost/snow probabilities (uv/gel/neige strings); updates rain icon color.
- tab5_maj_meteo_actuelle: current weather (condition/temperature/humidite strings); updates humidity-based icon color.
- tab5_maj_pluie_1h: 1-hour rain intensity bars (index_5mn/intensite strings); updates bar heights and has_rain flag.
- tab5_maj_info_texte: info panel text (texte/couleur/meteo_id strings); supports local dismissal tracking.
- tab5_maj_reponse_vocale: vocal response text (texte string); shows central panel response.
- tab5_assist_reponse: rich assistant response (texte/image_url strings); opens assistant popup and optionally downloads image.
- tab5_maj_alertes_ha_bulk: Home Assistant alerts bulk update (payload string); maps to per-slot UI and dismissal state.
- tab5_maj_planning: legacy planning banner (ligne1/ligne2 strings); now derived locally after daily forecast updates.
- tab5_maj_rdv_prochains: upcoming appointments (payload string); stores list and schedules announcements.
- tab5_maj_calendrier_mois: monthly calendar data (annee/mois/codes/heures/details strings); caches and renders month if visible.
- tab5_maj_calendrier_jour: day detail (date/payload string); renders details if popup matches current date.

Validation and ranges:
- Payload formats are strict; mismatches can truncate or misparse data.
- String lengths are bounded (e.g., 1024 bytes for weather alerts) to prevent overflow.

Runtime behavior:
- Services update globals and call C++ functions to refresh UI elements.
- Some services trigger side effects (e.g., invalidating alarm planning, enabling wake word models).

Hot-reload vs restart:
- Service definitions take effect after OTA deployment.
- Payload contracts must remain compatible; changes require updating both HA automations and firmware.

**Section sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)

### Scripts and Reusable Actions
Scripts encapsulate complex sequences such as closing games, opening specific games, managing voice assistant interruptions, debouncing volume/brightness/climate controls, rotating central panels, and rendering calendars.

Key scripts:
- tab5_games_close_all: closes any open game overlay to prevent timers running concurrently.
- tab5_marble_open / arkanoid_open / lode_open / go_open / trivia_open / chess_open / draughts_open / pinball_open: open respective games with injected LVGL pointers and fonts.
- tab5_arcade_open: opens arcade selector after closing all games.
- tab5_volet_end_movement / tab5_volet_stop_voice_feedback: end shutter movement and provide voice feedback.
- tab5_vocal_arm_stop / disarm_stop / interrupt / interrupt_and_listen: manage voice assistant interruption and listening state.
- tab5_assist_toggle: click-to-converse behavior.
- tab5_debounce_volume_set / tab5_debounce_light_brightness / tab5_debounce_clim_temp: debounce user inputs to reduce network calls.
- tab5_volume_apply: central volume application with clamping, UI sync, and device push debouncing.
- tab5_clim_recolor: centralized climate UI recoloring based on modes and presets.
- tab5_central_rotator_auto: auto-advance central panel every 8 seconds when idle.
- tab5_show_vocal_response: pause rotator, show response, then resume.
- tab5_calendar_open / tab5_cal_render / tab5_cal_prev / tab5_cal_next: calendar navigation and rendering with caching and prefetching.

Validation and ranges:
- Parameters are typed (float, int, string) and clamped where applicable (e.g., volume 0–1).
- Debounce delays balance responsiveness and network efficiency.

Runtime behavior:
- Scripts interact with globals, LVGL, media player, and Home Assistant services.
- Calendar rendering uses stale-while-revalidate caching to open instantly and refresh in background.

Hot-reload vs restart:
- Script changes require OTA deployment.
- Runtime state changes (e.g., volume, calendar view) take effect immediately.

**Section sources**
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)

### Sensors and Diagnostics
Diagnostics sensors expose system health and network status. Home automation sensors map to UI updates.

Key parameters:
- wifi_info: IP address and SSID sensors.
- uptime, wifi_signal, internal_temperature: periodic updates with interval-based UI refresh.
- debug.free / debug.loop_time: memory and loop timing diagnostics.
- sntp.time: time synchronization with timezone Europe/Paris; on_time_sync updates clock UI immediately.
- homeassistant entities: PC/TV status, light states and brightness, phone battery, room temperatures/humidity, plant moisture and metrics.

Validation and ranges:
- Sensor intervals balance freshness and resource usage (e.g., 60s for uptime/RSSI/temp).
- Home Assistant entity IDs must exist; missing entities result in no updates.

Runtime behavior:
- on_value handlers call C++ helpers to update UI labels and colors.
- Reconnection to HA triggers calendar prefetch for instant popup availability.

Hot-reload vs restart:
- Adding new sensors requires rebuild and OTA.
- Interval changes take effect after deployment.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-sensors-domotique.yaml:17-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L410)

### Alarm and Wake-Up Configuration
Alarm configuration exposes settings to Home Assistant and manages ring logic, melodies, TTS announcements, and appointment reminders.

Key parameters:
- tab5_alarm_enabled: enable/disable alarm (switch).
- tab5_alarm_time: scheduled time (datetime.time).
- tab5_alarm_early / tab5_alarm_late: earliest/latest allowed times (datetime.time).
- tab5_alarm_lead: lead time before opening (number, min 0–240, step 5).
- tab5_alarm_rest_hours: minimum rest after closing (number, min 0–14, step 1).
- tab5_alarm_snooze_min: snooze interval (number, min 1–30, step 1).
- tab5_alarm_max_ring: maximum ring duration (number, min 1–60, step 1).
- tab5_alarm_volume: ring volume percentage (number, min 10–100, step 5).
- tab5_rdv_lead: appointment announcement lead time (number, min 0–120, step 5).
- tab5_alarm_mode: fixed time/workdays/opening mode (select).
- tab5_alarm_melody: melody selection (select).
- tab5_alarm_days: day presets including custom mask (select).
- tab5_alarm_media_url: optional custom ringtone URL (text).

Validation and ranges:
- Min/max/step constraints enforced by ESPHome number/select types.
- Time boundaries are corrected internally if inconsistent (latest < earliest).

Runtime behavior:
- All changes trigger tab5_alarm_refresh to update internal config and UI.
- Ring loop manages I2S bus sharing with microphone, ensuring audible rings even when wake word is active.
- Appointment list stored locally; announcements triggered independently of HA availability.

Hot-reload vs restart:
- Setting changes take effect immediately via scripts.
- Structural changes (new entities) require OTA.

**Section sources**
- [tab5-alarm.yaml:28-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L28-L800)

## Dependency Analysis
Configuration dependencies form a clear hierarchy:
- Root entrypoint includes packages and substitutions.
- Packages depend on globals, styles, and UI tokens.
- Scripts depend on globals and LVGL widgets.
- API services depend on globals and scripts.
- Sensors depend on Home Assistant entities and update globals/UI.

```mermaid
graph LR
Root["tab5-ha-hmi.yaml"] --> Globals["tab5-globals.yaml"]
Root --> Styles["tab5-styles.yaml"]
Root --> Tokens["tab5-ui-tokens.yaml"]
Root --> Hardware["tab5-hardware.yaml"]
Root --> LVGL["tab5-lvgl.yaml"]
Root --> API["tab5-api-logic.yaml"]
Root --> Scripts["tab5-scripts.yaml"]
Root --> Diag["tab5-sensors-diagnostics.yaml"]
Root --> Domotique["tab5-sensors-domotique.yaml"]
Root --> Alarm["tab5-alarm.yaml"]
Scripts --> Globals
Scripts --> LVGL
API --> Globals
API --> Scripts
Diag --> LVGL
Domotique --> LVGL
Alarm --> Globals
Alarm --> Scripts
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Performance Considerations
- PSRAM usage: Enabled for SDIO buffers and image decoding; improves stability and frees internal SRAM.
- TCP window: Increased to 16KB for stable OTA transfers.
- Logger buffer: Sized to 2048 bytes to reduce dropped logs under load.
- Audio buffering: Speaker buffer duration set to 500ms to mitigate streaming hiccups; sample rate aligned with TTS engines.
- Debounce: Volume, brightness, and climate controls debounce to reduce network traffic and improve UX.
- Calendar caching: Stale-while-revalidate pattern ensures instant popup opens with background refresh.
- I2S bus mutex: Microphone and speaker share a single bus; alarm ring loop explicitly manages bus access to avoid silence.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common configuration issues and resolutions:
- Black screen after software reboot:
  - Cause: Display reset pin via I2C expander needs stabilization time.
  - Fix: Blocking delay in boot sequence (priority 700) ensures expander stabilizes before display init.
  - Reference: Boot sequence and logger comments explain the critical delay requirement.

- OTA instability:
  - Cause: Small TCP window or CPU yielding during flash erase.
  - Fix: Advanced SDK options increase TCP window and enable yield during erase; ensure stable Wi-Fi.

- Audio glitches during TTS:
  - Cause: Streaming over WiFi co-processor causes hiccups; insufficient buffer leads to micro-stutters.
  - Fix: Increase speaker buffer duration; align sample rate with TTS engine; avoid excessive noise suppression.

- Wake word conflicts with alarm ring:
  - Cause: Shared I2S bus; microphone capture blocks speaker.
  - Fix: Alarm ring loop stops microphone before playing ring; ensures audible rings even with wake word active.

- Missing Home Assistant entities:
  - Cause: Incorrect or missing entity IDs in user_entities.yaml.
  - Fix: Verify entity IDs in Home Assistant; ensure substitutions are correctly loaded.

- Calendar popup slow to open:
  - Cause: No cached data for current month.
  - Fix: Pre-fetch on boot and on HA reconnection; cache eviction keeps only adjacent months.

- Volume drift between UI and device:
  - Cause: Multiple sliders writing volume independently.
  - Fix: Centralized tab5_volume_apply script clamps values, syncs UI, and debounces device pushes.

**Section sources**
- [tab5-ha-hmi.yaml:66-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L116)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-hardware.yaml:203-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L221)
- [tab5-alarm.yaml:28-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L28-L46)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

## Conclusion
The Tab5 configuration is modular and well-structured, separating concerns into globals, hardware, UI, API, scripts, sensors, and alarm logic. Parameters are validated through ESPHome types and ranges, with defaults chosen for stability and usability. Secrets and user entities are externalized for security and environment adaptability. Runtime behavior is driven by scripts and API services that update globals and UI, with careful attention to performance and reliability. Troubleshooting guidance addresses known pitfalls such as display initialization, OTA stability, audio streaming, and wake word conflicts.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Configuration References
- Global variables: see Tab5/tab5-globals.yaml for complete list and defaults.
- Hardware settings: see Tab5/tab5-hardware.yaml for board, display, audio, and network options.
- LVGL UI: see Tab5/tab5-lvgl.yaml for pages and widgets; Tab5/tab5-ui-tokens.yaml for modal geometry; Tab5/tab5-styles.yaml for colors and fonts.
- API services: see Tab5/tab5-api-logic.yaml for service definitions and payload contracts.
- Scripts: see Tab5/tab5-scripts.yaml for reusable actions and flows.
- Sensors: see Tab5/tab5-sensors-diagnostics.yaml and Tab5/tab5-sensors-domotique.yaml for system and home automation entities.
- Alarm: see Tab5/tab5-alarm.yaml for wake-up settings and ring logic.
- User entities: see Tab5/user_entities.example.yaml for mapping template.

[No sources needed since this section references existing files without quoting content]