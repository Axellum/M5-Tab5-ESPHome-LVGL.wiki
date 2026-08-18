# Expert Usage Patterns

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [template_sensors_examples.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml)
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
This document provides expert-level usage patterns for advanced Tab5 configuration and customization. It focuses on complex entity mapping strategies, custom service handlers, and advanced automation integrations. It also documents extension points for adding custom UI components, integrating new sensors, and implementing custom game modules. Advanced configuration patterns such as conditional entity loading, dynamic component generation, and performance-tuned layouts are covered. Examples include sophisticated automations, custom template sensors, and integration patterns with external systems. Finally, it addresses scaling considerations for large deployments, security hardening techniques, monitoring strategies for production environments, and guidance for contributing custom features while maintaining compatibility across versions.

## Project Structure
The project is organized around a single ESPHome entry point that includes modular packages: hardware, styles, globals, scripts, LVGL layout, API logic, diagnostics, domotique sensors, IMU, HA controls, and alarm. The LVGL layout declares pages and widgets, while the API layer defines services that transform payloads into UI updates via C++ helpers. Home Assistant automations push data to these services using compact payloads.

```mermaid
graph TB
HA["Home Assistant"] --> |API services| ESP["ESPHome (Tab5)"]
ESP --> |LVGL updates| UI["LVGL UI"]
subgraph "ESPHome Packages"
HMI["Entry: tab5-ha-hmi.yaml"]
API["API Logic: tab5-api-logic.yaml"]
LVGL["Layout: tab5-lvgl.yaml"]
G["Globals: tab5-globals.yaml"]
S["Scripts: tab5-scripts.yaml"]
C["C++ Helpers: tab5_custom.h/.cpp"]
end
HMI --> API
HMI --> LVGL
HMI --> G
HMI --> S
API --> C
S --> C
LVGL --> C
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-api-logic.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L16)
- [tab5-lvgl.yaml:10-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L12)
- [tab5-globals.yaml:12-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L17)
- [tab5-scripts.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L16)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)

**Section sources**
- [tab5-ha-hmi.yaml:1-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L1-L194)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Core Components
- Entry point and boot orchestration: loads substitutions, initializes hardware, waits for HA API, sets up global contexts, and starts background tasks like calendar prefetch and central rotator.
- LVGL layout: declarative UI with pages, widgets, gestures, and included components; supports swipe pagination and crossfade transitions between forecast and switches layers.
- API logic: service handlers receive payloads, parse them, and call C++ functions to update UI elements safely.
- Globals: shared state variables for page index, climate settings, alerts, volume, assistant popup state, calendar view, and more.
- Scripts: reusable sequences for debounced interactions, voice pipeline control, central panel rotation, dismiss flows, light/climate popups, and game open/close.
- C++ helpers: robust LVGL update functions, color mapping, gesture handling, animation utilities, and centralized semantic colors.

Key responsibilities and extension points:
- Add new UI components by including YAML fragments under LVGL pages or modals and wiring them through scripts or API lambdas.
- Integrate new sensors by exposing entities in user entities and pushing updates via API services or direct sensor bindings.
- Implement custom game modules by creating a dedicated LVGL page, a C++ namespace with open/close/is_open/on_imu, and scripts to launch it from the arcade selector.

**Section sources**
- [tab5-ha-hmi.yaml:66-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L163)
- [tab5-lvgl.yaml:10-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L12)
- [tab5-api-logic.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L16)
- [tab5-globals.yaml:12-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L17)
- [tab5-scripts.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L16)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)

## Architecture Overview
The system follows a push-only architecture: Home Assistant detects changes and calls ESPHome API services with compact payloads. The firmware parses and applies updates to LVGL in one pass, minimizing network overhead and ensuring consistent UI state.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API"
participant CPP as "C++ Helpers"
participant LV as "LVGL UI"
HA->>ESP : "esphome.tab5_maj_previsions_jours_bulk(payload)"
ESP->>CPP : "parse_and_update_jours_bulk(payload)"
CPP-->>LV : "refresh_daily_forecast(...)"
Note over HA,LV : "Payloads are compact strings parsed once; UI updates are batched."
```

**Diagram sources**
- [automations_examples.yaml.example:88-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L88-L145)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)

**Section sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [automations_examples.yaml.example:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L1-L23)

## Detailed Component Analysis

### Complex Entity Mapping Strategies
- Use substitutions to map Home Assistant entity IDs into ESPHome configuration via a local file. Copy the example and replace placeholders with your entities. This keeps per-home configuration isolated and version-safe.
- For bulk weather and calendar data, build compact payloads in Home Assistant templates and push them via API services. The firmware tokenizes these payloads efficiently and updates multiple UI slots atomically.
- Centralize semantic colors and UI constants in C++ to avoid scattered hex literals and ensure consistency across UI updates.

Practical tips:
- Keep payload formats stable; any change requires synchronized updates in both HA templates and firmware parsers.
- Guard all LVGL updates with boot and connection checks to prevent crashes during HA restarts.
- Prefer bulk pushes over many small calls to reduce TCP socket pressure and improve responsiveness.

**Section sources**
- [user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)
- [automations_examples.yaml.example:88-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L88-L145)
- [tab5_custom.h:591-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L591-L742)

### Custom Service Handlers
- Define new API services in the API logic package to accept payloads and invoke C++ handlers. Each handler should validate inputs, parse payloads, and call LVGL update functions.
- Use lambdas for logic that does not fit cleanly in YAML, such as state machine transitions or conditional UI updates.
- Maintain a clear contract between HA automations and firmware services; renaming either side breaks silent pushes.

Example pattern:
- HA automation builds a string payload and calls a service.
- Firmware lambda parses the payload and calls a C++ function to refresh UI slots.
- UI updates are guarded and batched to minimize repaints.

**Section sources**
- [tab5-api-logic.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L16)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.h:83-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L83-L94)

### Advanced Automation Integrations
- Push-only model: Automations detect state changes and call ESPHome services. Avoid polling from the device.
- Pacing: Insert delays between service blocks and within loops to prevent TCP stack saturation alongside I2S audio streams.
- Template sensors: Preprocess complex data in Home Assistant to keep firmware simple and within memory constraints.

Sophisticated examples:
- Weather and calendar bulk updates with compact payloads.
- Short-path alert/info updates triggered by lightweight events without re-running full weather/calendar scans.
- Rich assistant responses with Markdown text and optional images pushed to the assistant popup.

**Section sources**
- [automations_examples.yaml.example:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L1-L23)
- [automations_examples.yaml.example:297-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L297-L399)
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)

### Extension Points for Custom UI Components
- Include new UI components under LVGL pages or modals via YAML includes.
- Wire interactions through scripts or API lambdas; keep UI logic out of YAML when complex.
- Use global tokens for dimensions and modal geometry to maintain consistency across components.

Guidelines:
- Declare widgets declaratively; move behavior to scripts or C++.
- Reuse existing styles and animations to maintain visual coherence.
- Ensure new components integrate with the central panel rotator if they belong there.

**Section sources**
- [tab5-lvgl.yaml:659-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L674)
- [tab5-globals.yaml:12-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L17)
- [tab5-scripts.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L16)

### Integrating New Sensors
- Expose sensors as entities in the user entities file and reference them in automations or scripts.
- For high-frequency or internal sensors, mark them internal to avoid flooding the recorder.
- Push derived values via API services when necessary to keep firmware minimal.

Best practices:
- Keep sensor names stable; use unique IDs.
- Validate states before pushing to avoid NaN or invalid values in the UI.
- Use debounces for interactive controls to reduce network chatter.

**Section sources**
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)
- [architecture.md:64-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L64-L78)

### Implementing Custom Game Modules
- Create a dedicated LVGL page with minimal containers; build visuals in C++.
- Implement a namespace with open/close/is_open/on_imu methods and preallocate LVGL objects to avoid heap churn.
- Add scripts to launch the game from the arcade selector and close all games before opening a new one.
- Persist state via NVS and ensure zero HA/network dependency for offline play.

Notes:
- Games run on separate pages marked skip to avoid swipe navigation interference.
- One exception allows orientation switching for specific games; document and guard such changes carefully.

**Section sources**
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-scripts.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L31)
- [architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)

### Advanced Configuration Patterns
- Conditional entity loading: Gate UI updates behind boot_complete and api.connected flags to prevent crashes during HA restarts.
- Dynamic component generation: Build payloads in Home Assistant templates and render them on-device via C++ tokenizers and LVGL updates.
- Performance-tuned layouts: Use global styles, preallocated LVGL pools, and short animations to reduce repaints and CPU load.

Operational tips:
- Keep animations short and amplitudes modest to balance perceived smoothness with rendering cost.
- Batch UI updates after parsing bulk payloads to avoid intermediate redraws.
- Use idle timeouts to return to the main dashboard automatically.

**Section sources**
- [tab5-api-logic.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L16)
- [tab5-custom.h:111-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L142)
- [tab5-lvgl.yaml:256-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L256-L276)

### Sophisticated Automations and Custom Template Sensors
- Use queued automations for low-latency alert/info updates without triggering full weather/calendar scans.
- Preprocess complex data in template sensors to produce concise payloads suitable for the device’s memory constraints.
- Maintain consistent dismiss IDs across pushes so users can dismiss banners reliably.

Examples:
- Minute-based rain phrase updates with short payloads.
- Health/status info aggregation with color-coded severity.
- Assistant response push with Markdown and optional image URL.

**Section sources**
- [automations_examples.yaml.example:297-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L297-L399)
- [template_sensors_examples.yaml:1-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/template_sensors_examples.yaml#L1-L57)

### Scaling Considerations for Large Deployments
- Reduce payload sizes and increase batching to minimize network overhead.
- Pace pushes to avoid TCP stack saturation, especially when audio streams are active.
- Monitor device health via diagnostics and console overlays; log connectivity issues at boot.

Recommendations:
- Use internal sensors where possible to avoid recorder bloat.
- Centralize style definitions to reduce PSRAM allocations.
- Keep automations idempotent and resilient with continue_on_error and safe defaults.

**Section sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5-ha-hmi.yaml:66-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L117)

### Security Hardening Techniques
- Encrypt API traffic using a secret key configured in the API encryption block.
- Restrict access to sensitive services and automate only necessary endpoints.
- Validate all payloads server-side and device-side to prevent malformed data from affecting UI or logic.

Operational notes:
- Rotate secrets regularly and store them securely.
- Audit service contracts and payload formats to avoid regressions.
- Log errors and connectivity issues for faster triage.

**Section sources**
- [tab5-api-logic.yaml:13-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L13-L37)

### Monitoring Strategies for Production Environments
- Use the system console overlay to inspect uptime, RSSI, core temperature, and HA connectivity.
- Emit periodic heartbeat events to confirm device availability.
- Track dismiss states and alert visibility to ensure users see critical information.

Practices:
- Refresh console status on overlay open to show current metrics immediately.
- Alert on long periods without API connections to detect zombie states.
- Use global flags to gate UI updates until boot and API are ready.

**Section sources**
- [tab5-lvgl.yaml:281-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L281-L309)
- [tab5-ha-hmi.yaml:94-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L117)

### Contributing Custom Features and Maintaining Compatibility
- Follow the established patterns: YAML for declarations, scripts for multi-step actions, C++ for complex logic and LVGL updates.
- Keep service names and payload formats stable; document any changes thoroughly.
- Test across versions by validating boot sequence, API connectivity, and UI behavior under HA restarts.

Guidelines:
- Add new games via dedicated pages and scripts; ensure proper lifecycle management.
- Reuse global tokens and styles to maintain visual consistency.
- Provide examples and documentation for new entities and services.

**Section sources**
- [tab5-scripts.yaml:16-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L31)
- [architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)

## Dependency Analysis
The entry point orchestrates package inclusion and boot flow. API logic depends on C++ helpers for parsing and UI updates. Scripts coordinate UI interactions and device services. LVGL layout references styles and includes components. Globals provide shared state consumed across packages.

```mermaid
graph LR
HMI["tab5-ha-hmi.yaml"] --> API["tab5-api-logic.yaml"]
HMI --> LVGL["tab5-lvgl.yaml"]
HMI --> G["tab5-globals.yaml"]
HMI --> S["tab5-scripts.yaml"]
API --> C["tab5_custom.h/.cpp"]
S --> C
LVGL --> C
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-api-logic.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L16)
- [tab5-lvgl.yaml:10-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L12)
- [tab5-globals.yaml:12-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L17)
- [tab5-scripts.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L16)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Performance Considerations
- Use bulk payloads to reduce network calls and enable atomic UI updates.
- Keep animations short and amplitudes modest to limit repaint costs.
- Preallocate LVGL objects in game loops and reuse them to avoid heap allocation.
- Debounce user interactions to minimize unnecessary service calls.
- Monitor loop time and memory usage via the console overlay.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Black screen after reboot: Ensure the required delay before display initialization and explicit LVGL resume steps are present in the boot sequence.
- Silent push failures: Verify service names and payload formats match between Home Assistant and firmware; mismatches cause silent drops.
- UI crashes during HA restarts: Confirm all LVGL updates are guarded by boot and API connection checks.
- Volume inconsistencies: Use the centralized volume apply script to sync UI and device state; debounce slider changes to avoid spamming the device.

Debugging tips:
- Open the system console overlay to check uptime, RSSI, core temperature, and HA connectivity.
- Log connectivity issues at boot and emit heartbeat events periodically.
- Use dismiss IDs consistently to ensure banners can be dismissed reliably.

**Section sources**
- [tab5-ha-hmi.yaml:66-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L117)
- [automations_examples.yaml.example:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L1-L23)
- [tab5-lvgl.yaml:281-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L281-L309)

## Conclusion
Tab5’s architecture emphasizes a push-only data flow, modular packaging, and a clear separation between declarative UI and executable logic. By leveraging bulk payloads, centralized helpers, and robust scripts, you can implement advanced configurations, custom components, and sophisticated automations while maintaining performance and reliability. Adhering to established patterns ensures scalability, security, and compatibility across versions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Central Panel Rotator Flow
```mermaid
sequenceDiagram
participant Script as "tab5_scripts"
participant Ctx as "CentralPanelCtx"
participant UI as "LVGL Central Card"
Script->>Ctx : "sync_central_ctx(rain, alerts, info, ha_alerts, panel)"
Script->>UI : "advance_central_panel_rotator(ctx)"
Script->>Script : "restart auto timer (8s)"
Note over Script,UI : "Rotator pauses while showing temporary content (vocal/temp planning)."
```

**Diagram sources**
- [tab5-scripts.yaml:491-509](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L509)
- [tab5_custom.h:321-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L321-L336)

### Example: Calendar Popup Render Flow
```mermaid
sequenceDiagram
participant User as "User"
participant Script as "tab5_scripts"
participant Cache as "Calendar Cache"
participant HA as "Home Assistant"
participant UI as "Calendar Popup"
User->>Script : "Open calendar"
Script->>Cache : "Render month (local grid + cached enrichment)"
alt Cache stale
Script->>HA : "Request month codes/hours/details"
HA-->>Script : "Month data"
Script->>Cache : "Store month data"
end
Script->>UI : "Refresh cells and details"
```

**Diagram sources**
- [tab5-scripts.yaml:657-787](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L787)
- [tab5_custom.h:557-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L557-L589)