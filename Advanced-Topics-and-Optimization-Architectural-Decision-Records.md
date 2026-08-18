# Architectural Decision Records

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/README.md)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [0002-single-page-swipe-navigation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md)
- [0003-data-packing-delimited-strings.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md)
- [0004-no-alpha-png-prebaked-backgrounds.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0004-no-alpha-png-prebaked-backgrounds.md)
- [0005-boot-delay-gpio-expander-reset.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md)
- [0006-centralize-lvgl-logic-in-cpp.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md)
- [0007-climate-popup-not-factorized.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md)
- [0008-single-ha-instance.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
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
This document consolidates the key architectural decisions for the Tab5 system and explains why they were chosen, what alternatives were considered, and what trade-offs and consequences followed. It focuses on reliability, performance, and maintainability, and includes diagrams to illustrate patterns such as push-only data flow, single-page navigation, centralized LVGL logic, and shared modal chrome.

## Project Structure
The project organizes decisions under docs/decisions and implements them across ESPHome YAML configuration, LVGL UI definitions, and C++ logic:
- Decisions are captured as concise ADRs with Context/Decision/Consequences.
- The device firmware is defined in Tab5/*.yaml (LVGL pages, hardware, scripts, sensors).
- Central LVGL update logic lives in C++ (tab5_custom.cpp), keeping UI mutations out of YAML lambdas.
- Shared UI components live under Tab5/ui_components (e.g., modal_header.yaml, climate_popup.yaml).

```mermaid
graph TB
subgraph "Decisions"
D1["ADR-0001 Push-only"]
D2["ADR-0002 Single page"]
D3["ADR-0003 Delimited strings"]
D4["ADR-0004 Pre-baked backgrounds"]
D5["ADR-0005 Boot delay"]
D6["ADR-0006 Centralize LVGL in C++"]
D7["ADR-0007 Climate popup not factorized"]
D8["ADR-0008 Single HA instance"]
D9["ADR-0009 Modal shell header"]
end
subgraph "Firmware"
HW["tab5-hardware.yaml"]
LVGL["tab5-lvgl.yaml"]
CPP["tab5_custom.cpp"]
MODAL["ui_components/modal_header.yaml"]
CLIMATE["ui_components/climate_popup.yaml"]
end
D1 --> LVGL
D2 --> LVGL
D3 --> CPP
D4 --> LVGL
D5 --> HW
D6 --> CPP
D7 --> CLIMATE
D8 --> LVGL
D9 --> MODAL
```

**Diagram sources**
- [tab5-hardware.yaml:116-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L128)
- [tab5-lvgl.yaml:12-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L36)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [climate_popup.yaml:1-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L24)

**Section sources**
- [README.md:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/README.md#L1-L22)

## Core Components
- Push-only data path: Home Assistant automations detect state changes and push updates via ESPHome API services; the device never polls.
- Single-page dashboard: One main LVGL page hosts all home content; secondary interactions open fullscreen overlays/popups.
- Bulk data packing: Multi-valued datasets are serialized into delimited strings and parsed in a single pass in C++.
- Pre-baked backgrounds: PNG assets are baked against the background color at export time to avoid runtime alpha blending crashes.
- Boot delay for display reset: A blocking delay ensures the I2C GPIO expander is ready before toggling the display reset pin.
- Centralized LVGL logic: All non-trivial UI updates are implemented in C++ functions, not inline in YAML sensor lambdas.
- Climate popup design: Some buttons remain un-factored because each calls a distinct service with unique lambda logic.
- Single Home Assistant instance: Eliminates duplicate-entity and failover flag bugs by running one HA node.
- Shared modal shell: A single include produces consistent title bars and scrim across popups.

**Section sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)
- [0002-single-page-swipe-navigation.md:5-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L5-L29)
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [0004-no-alpha-png-prebaked-backgrounds.md:5-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0004-no-alpha-png-prebaked-backgrounds.md#L5-L16)
- [0005-boot-delay-gpio-expander-reset.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md#L5-L17)
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)
- [0007-climate-popup-not-factorized.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md#L5-L17)
- [0008-single-ha-instance.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md#L5-L17)
- [0009-modal-shell-header.md:7-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L7-L31)

## Architecture Overview
The system uses a push-driven, single-page LVGL dashboard with centralized C++ logic and shared UI chrome.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant LV as "LVGL Engine"
participant CPU as "C++ Logic<br/>tab5_custom.cpp"
HA->>ESP : "Push service call with delimited payload"
ESP->>CPU : "Invoke handler (YAML -> C++)"
CPU->>CPU : "Parse delimited string (single pass)"
CPU->>LV : "Update widgets atomically"
LV-->>ESP : "Rendered dashboard"
```

**Diagram sources**
- [tab5-lvgl.yaml:12-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L36)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)
- [0003-data-packing-delimited-strings.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L9-L17)

## Detailed Component Analysis

### ADR-0001: Push-only architecture, zero polling from the device
- Context: Near-real-time state display without constant polling.
- Decision: Device is purely reactive; HA pushes updates via ESPHome API services.
- Trade-offs: Saves CPU/network when idle; risk of stale state if pushes miss; requires paired HA/device changes for new fields.
- Consequences: Zero polling cost; no built-in catch-up; mitigated by HA-side guards.

```mermaid
flowchart TD
Start(["State change in HA"]) --> Detect["Automation detects change"]
Detect --> Push["Push via ESPHome service"]
Push --> Device["Device receives event"]
Device --> Update["Update LVGL widgets"]
Update --> End(["Idle until next change"])
```

**Diagram sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)

**Section sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)

### ADR-0002: Single LVGL page + swipe navigation
- Context: Early multi-page tab bar did not match shipped firmware.
- Decision: One 1280×720 main page; overlays for details; swipe zones limited to specific regions; games use separate pages marked skip.
- Trade-offs: Maximizes dashboard real estate; less discoverable for deep features; requires disciplined gesture handling.
- Consequences: Consistent glanceable dashboard; game pages isolated; swipe behavior constrained to lower band.

```mermaid
flowchart TD
Main["page_main"] --> |Tap card| Overlay["Overlay popup"]
Main --> |Swipe in lower band| Forecast["Cycle forecast windows"]
Main --> |Open Arcade| GamePage["Dedicated game page (skip)"]
GamePage --> |Quit| Main
```

**Diagram sources**
- [0002-single-page-swipe-navigation.md:5-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L5-L29)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

**Section sources**
- [0002-single-page-swipe-navigation.md:5-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L5-L29)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

### ADR-0003: Data packing with delimited strings
- Context: Multi-valued datasets would otherwise require many network calls.
- Decision: Serialize payloads into semicolon-delimited strings; parse in C++ in a single pass; update widgets atomically.
- Trade-offs: Reduces socket pressure; implicit contract between HA and C++; mismatch fails silently; fixed buffers prevent heap churn.
- Consequences: Fewer TCP connections; careful schema discipline required; robust parsing avoids memory issues.

```mermaid
flowchart TD
In["Delimited string payload"] --> Parse["Single-pass tokenizer"]
Parse --> Map["Map tokens to widget IDs"]
Map --> Apply["Apply LVGL updates"]
Apply --> Done["Atomic refresh complete"]
```

**Diagram sources**
- [0003-data-packing-delimited-strings.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L9-L17)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)

**Section sources**
- [0003-data-packing-delimited-strings.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L9-L17)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)

### ADR-0004: No alpha PNG — pre-baked backgrounds
- Context: Glassmorphism typically uses alpha compositing at render time.
- Decision: Bake opaque backgrounds into images at export; swap channels at export too.
- Trade-offs: Avoids firmware crash on MIPI-DSI alpha rendering; asset re-export needed for layout/color changes; encourages vector icons.
- Consequences: Stable rendering; reduced runtime work; asset pipeline becomes part of the design process.

```mermaid
flowchart TD
Design["Design with transparency"] --> Bake["Bake against #23262E at export"]
Bake --> Ship["Ship opaque PNGs"]
Ship --> Render["LVGL renders without alpha"]
```

**Diagram sources**
- [0004-no-alpha-png-prebaked-backgrounds.md:5-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0004-no-alpha-png-prebaked-backgrounds.md#L5-L16)

**Section sources**
- [0004-no-alpha-png-prebaked-backgrounds.md:5-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0004-no-alpha-png-prebaked-backgrounds.md#L5-L16)

### ADR-0005: Boot delay for GPIO expander reset
- Context: Display reset pin routed through I2C GPIO expander; early toggles have no effect, causing black screens after software reboots.
- Decision: Insert a blocking delay before the display reset sequence during boot.
- Trade-offs: Adds ~1s to boot; prevents intermittent black screen; must not be removed without validation.
- Consequences: Reliable display initialization across reboots; documented as critical guard.

```mermaid
sequenceDiagram
participant FW as "Firmware"
participant EXP as "I2C GPIO Expander"
participant DISP as "Display"
FW->>FW : "on_boot priority 700"
FW->>FW : "delay(1000) [blocking]"
FW->>EXP : "Toggle reset_pin"
EXP-->>DISP : "Reset signal applied"
DISP-->>FW : "Initialized"
```

**Diagram sources**
- [0005-boot-delay-gpio-expander-reset.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md#L5-L17)
- [tab5-hardware.yaml:116-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L128)

**Section sources**
- [0005-boot-delay-gpio-expander-reset.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md#L5-L17)
- [tab5-hardware.yaml:116-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L128)

### ADR-0006: Centralize LVGL logic in C++
- Context: Inline LVGL calls in YAML lambdas are tempting but hard to maintain.
- Decision: Sensors/services read HA state and call named C++ functions; LVGL manipulation happens centrally.
- Trade-offs: Slightly more files to touch; improves grepability, testability, and consistency.
- Consequences: Clear separation of concerns; easier audits and refactors.

```mermaid
classDiagram
class YAML_Trigger {
+reads HA state
+calls C++ function
}
class CppLogic {
+update_*()
+lv_obj_* calls
}
YAML_Trigger --> CppLogic : "invokes"
```

**Diagram sources**
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)

**Section sources**
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)
- [tab5_custom.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L20)

### ADR-0007: Climate popup not fully factorized
- Context: climate_popup.yaml is large and repetitive, yet some buttons call different services with unique logic.
- Decision: Leave three buttons and temperature +/- as duplicated YAML rather than force a template that would parametrize service calls.
- Trade-offs: Slight duplication vs. over-engineering a template around actions.
- Consequences: Easier to keep button-specific behavior clear; future refactor could move to index-based dispatch in C++.

```mermaid
flowchart TD
Grid["Climate grid buttons"] --> Shared["Templated buttons (HVAC modes, presets)"]
Grid --> Unique["Unique buttons (off, swing, quiet, +/-)"]
Unique --> Action["Distinct HA service + lambda"]
```

**Diagram sources**
- [0007-climate-popup-not-factorized.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md#L5-L17)
- [climate_popup.yaml:1-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L24)

**Section sources**
- [0007-climate-popup-not-factorized.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md#L5-L17)
- [climate_popup.yaml:1-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L24)

### ADR-0008: Single Home Assistant instance
- Context: Dual-instance setup caused duplicate entities, broken integrations, and stuck active flags.
- Decision: Run one HA instance; disable the secondary at boot.
- Trade-offs: Removes apparent redundancy; eliminates a class of bugs.
- Consequences: Simpler operation; any future HA HA must explicitly handle entity-ID collisions.

```mermaid
flowchart TD
Primary["Primary HA"] --> Push["Pushes to device"]
Secondary["Secondary HA (disabled)"] -.->|Not started| Push
```

**Diagram sources**
- [0008-single-ha-instance.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md#L5-L17)

**Section sources**
- [0008-single-ha-instance.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md#L5-L17)

### ADR-0009: Shared modal shell header
- Context: Popups had inconsistent chrome, varying sizes, and multiple ways to draw titles.
- Decision: One include produces the entire title bar; one scrim; geometry tokens centralize sizes; no subtitles.
- Trade-offs: Enforces uniformity; reduces per-popup maintenance; requires adherence to token constraints.
- Consequences: Easier global styling; recovered usable height; automated checks enforce compliance.

```mermaid
flowchart TD
Popup["Any popup"] --> Include["!include modal_header.yaml"]
Include --> Bar["Icon + Title + Close"]
Popup --> Scrim["!include modal_scrim.yaml"]
Bar --> Body["Body starts at y: ${modal_body_y}"]
```

**Diagram sources**
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)

**Section sources**
- [0009-modal-shell-header.md:13-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L31)
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)

## Dependency Analysis
Key dependencies among decisions and implementation artifacts:
- Push-only (ADR-0001) drives how LVGL updates are triggered and how bulk payloads are handled (ADR-0003).
- Single-page navigation (ADR-0002) constrains where gestures and overlays live in LVGL.
- Centralized LVGL logic (ADR-0006) is the execution target for parsed payloads and gesture handlers.
- Hardware boot delay (ADR-0005) ensures reliable display init before LVGL runs.
- Modal shell (ADR-0009) standardizes overlay chrome used by popups like climate (ADR-0007).

```mermaid
graph LR
A1["ADR-0001 Push-only"] --> A3["ADR-0003 Delimited strings"]
A2["ADR-0002 Single page"] --> A6["ADR-0006 Centralize LVGL"]
A3 --> A6
A5["ADR-0005 Boot delay"] --> A2
A9["ADR-0009 Modal shell"] --> A7["ADR-0007 Climate popup"]
A8["ADR-0008 Single HA"] --> A1
```

**Diagram sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)
- [0002-single-page-swipe-navigation.md:5-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L5-L29)
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [0005-boot-delay-gpio-expander-reset.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md#L5-L17)
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)
- [0007-climate-popup-not-factorized.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md#L5-L17)
- [0008-single-ha-instance.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md#L5-L17)
- [0009-modal-shell-header.md:7-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L7-L31)

**Section sources**
- [0001-push-only-zero-polling.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L5-L17)
- [0002-single-page-swipe-navigation.md:5-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L5-L29)
- [0003-data-packing-delimited-strings.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L5-L17)
- [0005-boot-delay-gpio-expander-reset.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md#L5-L17)
- [0006-centralize-lvgl-logic-in-cpp.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L5-L17)
- [0007-climate-popup-not-factorized.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0007-climate-popup-not-factorized.md#L5-L17)
- [0008-single-ha-instance.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md#L5-L17)
- [0009-modal-shell-header.md:7-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L7-L31)

## Performance Considerations
- Push-only minimizes radio wake-ups and CPU usage when idle.
- Delimited-string payloads reduce TCP connection pressure and avoid contention with audio streams.
- Pre-baked backgrounds eliminate costly or unstable runtime alpha blending.
- Centralized LVGL logic reduces scattered updates and simplifies profiling.
- Boot delay adds a predictable one-second cost to ensure reliable display init.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Black screen after software reboot: Ensure the blocking boot delay remains before display reset; removing it risks recurring black screens.
- Stale state on device: Verify HA-side automations fire reliably; consider adding guard automations and monitoring for missed pushes.
- Connection exhaustion: Prefer bulk payloads to avoid hitting the ESPHome native API connection cap.
- Modal drift or inconsistency: Use the shared modal header include and tokens; avoid inline scrics or custom offsets.

**Section sources**
- [0005-boot-delay-gpio-expander-reset.md:5-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0005-boot-delay-gpio-expander-reset.md#L5-L17)
- [0001-push-only-zero-polling.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L13-L17)
- [0003-data-packing-delimited-strings.md:13-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0003-data-packing-delimited-strings.md#L13-L17)
- [0009-modal-shell-header.md:24-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L24-L31)

## Conclusion
These decisions collectively produce a reliable, performant, and maintainable system:
- Push-only and bulk payloads minimize resource usage and network load.
- A single-page dashboard maximizes information density while keeping interactions intuitive.
- Centralized LVGL logic and shared modal chrome improve consistency and ease of maintenance.
- Hardware-level safeguards (boot delay) and simplified HA topology reduce failure modes.
Adhering to these patterns helps preserve system stability and clarity as the project evolves.

[No sources needed since this section summarizes without analyzing specific files]