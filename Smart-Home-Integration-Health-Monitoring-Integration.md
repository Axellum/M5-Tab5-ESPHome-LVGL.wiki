# Health Monitoring Integration

<cite>
**Referenced Files in This Document**
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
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
This document explains the health monitoring system that ensures reliable operation of the Tab5 integration. It covers how Home Assistant monitors device connectivity, push pipeline health, and Home Assistant API availability; the guard automations that detect silent failures, unexpected reboots, and network interruptions; alerting mechanisms for degraded states; recovery procedures; diagnostic information collection; example configurations; notification channels; escalation procedures; dashboard interface; and diagnostic report generation. The design is push-only: the Tab5 never polls, so HA-side guards are essential to detect silent screen freezes and restore visibility quickly.

## Project Structure
The health monitoring spans two layers:
- ESPHome (device side): exposes diagnostics entities such as uptime, Wi-Fi signal, core temperature, IP/SSID, and a native API status sensor. These provide the telemetry used by HA guards and the on-device console.
- Home Assistant (server side): three guard automations monitor critical failure modes and emit persistent notifications and mobile alerts. An alert queue and dismissal mechanism keep the device UI informed about active issues and allow users to acknowledge them.

```mermaid
graph TB
subgraph "Home Assistant"
A["Guard Automations<br/>tab5_health.yaml"]
B["Alert Queue & Dismiss<br/>tab5_alerts.yaml"]
C["Notifications<br/>persistent_notification + notify"]
end
subgraph "ESPHome Device"
D["Diagnostics Sensors<br/>uptime, wifi_signal, core_temp, ip/ssid"]
E["HA API Status<br/>binary_sensor.status_ha"]
F["Console UI Updates<br/>interval refresh"]
end
A --> |Monitors| E
A --> |Monitors| D
A --> C
B --> |Updates UI via service calls| F
D --> F
E --> F
```

**Diagram sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5-sensors-diagnostics.yaml:86-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L184)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

**Section sources**
- [architecture.md:11-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L11-L17)
- [architecture.md:64-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L64-L70)

## Core Components
- Guard automation: primary instance inactive detection (push gate OFF too long).
- Guard automation: unexpected reboot detection (uptime decreases or returns with low uptime).
- Guard automation: ESPHome API disconnected detection (native API off/unavailable too long).
- Alert queue and dismissal: tracks dismissed alerts and updates the device UI accordingly.
- Diagnostics sensors: uptime, Wi-Fi RSSI, core temperature, IP/SSID, HA API status.
- Console UI: periodic refresh of diagnostics and connection state on the device.

Key behaviors:
- All notifications use continue_on_error to avoid blocking other channels.
- Detection avoids raw now() and relies on trigger windows and from/to state comparisons.
- Numeric template comparisons use safe defaults during boot.

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5-sensors-diagnostics.yaml:86-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L184)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

## Architecture Overview
The system enforces reliability through layered monitoring:
- Device-side diagnostics expose key signals to Home Assistant.
- Home Assistant guard automations watch these signals and raise alerts when thresholds are exceeded.
- Alerts are surfaced both inside Home Assistant and on the Tab5 UI via an alert queue and dismissal scripts.
- Recovery actions include restoring the push gate, reconnecting the device, and using the on-device console for diagnostics.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant GA as "Guard Automations"
participant DEV as "ESPHome Device"
participant UI as "Tab5 UI"
Note over HA,DEV : Normal operation
DEV-->>HA : binary_sensor.ha_api_status = on
DEV-->>HA : sensor.tab5_uptime increases
HA->>UI : Push data via esphome services
Note over HA,DEV : Degradation detected
DEV-->>HA : ha_api_status = off/unavailable
HA->>GA : Trigger tab5_health_api_off_2min
GA-->>HA : persistent_notification.create
GA-->>HA : notify.notify
HA->>UI : Update alert banner via scripts
Note over HA,DEV : Reboot detected
DEV-->>HA : sensor.tab5_uptime decreases
HA->>GA : Trigger tab5_health_unexpected_reboot
GA-->>HA : persistent_notification.create
GA-->>HA : notify.notify
```

**Diagram sources**
- [tab5_health.yaml:95-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L95-L136)
- [tab5_health.yaml:145-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L145-L176)
- [tab5-alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)

## Detailed Component Analysis

### Guard Automation: Primary Instance Inactive
Purpose:
- Detect when the push gate boolean remains OFF beyond a threshold, which would freeze the screen silently because the device is push-only.

Detection:
- Triggered by state change to OFF with a time window.
- Emits persistent notification and mobile notification.

Recovery:
- Restore the push gate boolean to ON.
- Verify the automation that sets it at HA boot is enabled.

**Section sources**
- [tab5_health.yaml:43-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L82)
- [troubleshooting.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L31)

### Guard Automation: Unexpected Reboot
Purpose:
- Detect unexpected device reboots caused by power loss, brownout, or firmware crash.

Detection:
- Watches the uptime sensor for decreases or very low values upon return from unavailable/unknown.
- Uses safe numeric conversions to handle early boot states.

Recovery:
- Check power supply stability and ESPHome logs.
- Use the on-device console to verify connectivity and diagnostics.

**Section sources**
- [tab5_health.yaml:83-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L83-L136)
- [tab5-sensors-diagnostics.yaml:135-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L144)

### Guard Automation: ESPHome API Disconnected
Purpose:
- Detect when the device loses its native API connection to Home Assistant, causing all pushes to fail.

Detection:
- Monitors the HA API status sensor for off or unavailable states beyond a short threshold.
- Emits persistent and mobile notifications.

Recovery:
- Check Wi-Fi connectivity and power.
- If needed, perform a full power cycle after OTA events per documented behavior.

**Section sources**
- [tab5_health.yaml:137-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L137-L176)
- [tab5-sensors-diagnostics.yaml:86-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L118)
- [troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)

### Alert Queue and Dismissal
Purpose:
- Maintain a list of acknowledged alerts and update the Tab5 UI to reflect dismissed items.

Mechanics:
- Scripts manage a persisted list of dismissed alert IDs.
- On dismiss event from the device, update the list and trigger a refresh push.
- Periodic cleanup removes obsolete entries.

Dashboard impact:
- The central rotating panel shows active alerts; dismissing clears them until conditions persist.

**Section sources**
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

### Diagnostics Sensors and Console
Purpose:
- Provide real-time visibility into device health and connectivity.

Sensors:
- Uptime, Wi-Fi RSSI, core temperature, free RAM, loop time, IP/SSID, HA API status.

Console:
- Periodically refreshes diagnostics UI elements and connection status labels.

**Section sources**
- [tab5-sensors-diagnostics.yaml:119-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L119-L184)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

### API Logic and Auto-Reboot Guard
Purpose:
- Define ESPHome API services that receive push payloads and update the UI.
- Configure auto-reboot timeout to prevent zombie devices when no API client connects.

Behavior:
- Services parse payloads and call C++ functions to update LVGL components.
- Auto-reboot timeout set to a conservative value to balance safety and usability during HA outages.

**Section sources**
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5-api-logic.yaml:39-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L39-L529)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)

## Dependency Analysis
- Home Assistant guard automations depend on ESPHome diagnostics entities (uptime, API status).
- Alert dismissal depends on device events and triggers a refresh automation to update the UI.
- The device console depends on interval-based updates and sensor availability.
- API logic depends on incoming payloads and must be resilient to early-boot states.

```mermaid
graph LR
HA_GA["Guard Automations"] --> |Reads| HA_API_STATUS["binary_sensor.ha_api_status"]
HA_GA --> |Reads| UPTIME["sensor.tab5_uptime"]
HA_GA --> |Writes| NOTIFS["persistent_notification + notify"]
ALERT_QUEUE["Alert Queue"] --> |Event| DEVICE_UI["Tab5 UI Refresh"]
DIAG_SENSORS["Diagnostics Sensors"] --> DEVICE_UI
```

**Diagram sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5-sensors-diagnostics.yaml:86-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L184)

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5-sensors-diagnostics.yaml:86-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L184)

## Performance Considerations
- Avoid polling on the device; rely on push-only architecture to minimize network overhead.
- Use time-window triggers and from/to state comparisons instead of raw timestamps to reduce template complexity and CPU usage.
- Batch payload updates where possible to reduce service call frequency and TCP socket pressure.
- Keep notification actions resilient with continue_on_error to prevent cascading failures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common scenarios and resolutions:
- Silent screen freeze due to push gate stuck OFF:
  - Ensure the helper boolean is ON and the automation that sets it at HA boot is enabled.
  - Manually trigger the push automation once to resume updates.
- Unexpected reboots while HA is unreachable:
  - Review the auto-reboot timeout configuration and adjust if necessary to avoid cycling during long HA outages.
- Black screen after OTA:
  - Perform a full power cycle to recover the Wi-Fi co-processor link; soft reboot may not suffice.
- Touch not responding:
  - Enable service calls in the ESPHome integration options flow.
- Calendar/weather push breaking subsequent steps:
  - Format datetime strings explicitly and add continue_on_error to individual actions.

Diagnostic tips:
- Use the on-device console to check Wi-Fi signal, IP/SSID, core temperature, uptime, and HA API status.
- Monitor Home Assistant persistent notifications and mobile alerts for degradation events.
- Use the alert dismissal feature to acknowledge and clear transient issues.

**Section sources**
- [troubleshooting.md:13-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L31)
- [troubleshooting.md:83-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L110)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

## Conclusion
The health monitoring system combines device-side diagnostics with Home Assistant guard automations to ensure the Tab5 remains responsive and visible. By detecting silent failures, unexpected reboots, and API disconnections, and by providing alerting, dismissal, and recovery procedures, the system minimizes downtime and simplifies troubleshooting. The push-only design emphasizes robust server-side monitoring and resilient notification channels.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Health Check Configurations
- Primary instance inactive guard:
  - Watch a boolean that gates push automations; alert if OFF beyond a threshold.
- Unexpected reboot guard:
  - Watch uptime sensor for decreases or low values upon return from unavailable/unknown.
- API disconnected guard:
  - Watch HA API status sensor for off/unavailable beyond a short threshold.

Notification Channels:
- Persistent notifications within Home Assistant.
- Mobile notifications via notify service.

Escalation Procedures:
- If alerts persist, check power supply and Wi-Fi connectivity.
- Use the on-device console to inspect diagnostics and connection status.
- For OTA-related black screens, perform a full power cycle.

Health Dashboard Interface:
- Central rotating panel displays active alerts and info; dismissals update the UI immediately.
- System console shows real-time diagnostics including Wi-Fi, IP/SSID, core temperature, uptime, and HA API status.

Diagnostic Report Generation:
- Collect readings from diagnostics sensors (uptime, RSSI, core temp, free RAM, loop time, IP/SSID).
- Review Home Assistant persistent notifications and mobile alerts for historical context.
- Use alert dismissal history to understand recurring issues and their resolution.

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5-sensors-diagnostics.yaml:119-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L119-L184)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)