# Voice Assistant Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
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
10. [Appendices](#appendices)

## Introduction
This document provides detailed API documentation for the Tab5 ESPHome voice assistant services that render spoken responses on the device. It covers:
- tab5_maj_reponse_vocale: simple text-only response shown briefly on the main interface.
- tab5_assist_reponse: rich response with Markdown formatting (including tables aligned in monospace), optional image URL with loading indicator, and automatic popup opening.

It also explains font size selection logic (roboto_mono_20/24/28), image loading states, integration with the Home Assistant Wyoming STT/TTS pipeline, and how these services interact with dismissal handling and context preservation.

## Project Structure
The voice assistant UI and services are implemented across several files:
- ESPHome API services are declared in tab5-api-logic.yaml.
- The assistant popup UI is defined in assistant_popup.yaml.
- Scripts orchestrate popup lifecycle, settings sync, and text sizing in tab5-scripts.yaml.
- C++ helpers implement Markdown formatting and LVGL updates in tab5_custom.cpp/.h.
- Monospace fonts used for table alignment are declared in tab5-styles.yaml.
- The broader voice pipeline (wake word, STT/TTS, playback) is described in docs/voice_assistant.md.

```mermaid
graph TB
HA["Home Assistant"] --> |ESPHome API service calls| ESP["ESPHome Device"]
ESP --> |Scripts & C++| LVGL["LVGL UI"]
LVGL --> Popup["Assistant Popup"]
LVGL --> Main["Main Interface"]
subgraph "ESPHome"
ESP
end
subgraph "UI"
Popup
Main
end
```

**Diagram sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [assistant_popup.yaml:1-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L14)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)

**Section sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [assistant_popup.yaml:1-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L14)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)
- [tab5-styles.yaml:153-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L153-L170)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Core Components
- Service tab5_maj_reponse_vocale
  - Purpose: Show a simple text-only response on the main interface for a short duration.
  - Behavior: Executes a script to display the vocal response, pauses the central panel rotator, shows the message, then hides it after a delay and resumes rotation.
  - Integration: Uses a dedicated UI helper to render the text on the main card area.

- Service tab5_assist_reponse
  - Purpose: Render a rich response in the assistant popup with Markdown support, optional image, and automatic popup open.
  - Behavior: Selects the correct monospace font based on user preference, formats and sets the response text, handles image URL (showing a loading hint while downloading), and opens the assistant popup.

- Assistant popup UI
  - Displays “Your request” (STT text) and “Response” (formatted Markdown + optional image).
  - Provides controls for mode selection, wake word, mute/volume, and text size (S/M/L).

- Font selection
  - Three Roboto Mono sizes: 20, 24, 28.
  - Selected by a persisted setting; applied to the response label when rendering or changing size.

- Image handling
  - Optional image_url triggers online_image download and display within the popup.
  - A transient hint (“Loading image...”) is shown while the image loads.

**Section sources**
- [tab5-api-logic.yaml:387-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L393)
- [tab5-api-logic.yaml:398-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L398-L424)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-scripts.yaml:511-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L511-L543)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)
- [tab5-styles.yaml:153-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L153-L170)

## Architecture Overview
The voice assistant flow integrates Home Assistant’s Wyoming-based STT/TTS pipeline with ESPHome services that update the UI.

```mermaid
sequenceDiagram
participant User as "User"
participant HW as "ESPHome Device"
participant HA as "Home Assistant"
participant VA as "Voice Assistant Pipeline"
participant UI as "LVGL UI"
User->>HW : Wake word / Tap mic
HW->>VA : Stream audio (I2S capture)
VA-->>HW : TTS audio stream
HW->>UI : Update mic icon state
Note over HW,UI : Playback via ES8388 speaker
VA-->>HA : Conversation result (text/image)
HA->>HW : Call tab5_assist_reponse(text, image_url)
HW->>UI : Format Markdown, set font, show image if provided
HW->>UI : Open assistant popup automatically
UI-->>User : Rich response visible
```

**Diagram sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [tab5-api-logic.yaml:398-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L398-L424)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)

## Detailed Component Analysis

### Service: tab5_maj_reponse_vocale
- Input variables
  - texte: string — the plain text to display.
- Behavior
  - Executes a script to show the vocal response on the main interface.
  - Pauses the central panel rotator, renders the text, waits briefly, then hides it and resumes rotation.
  - Uses a dedicated UI helper to manage visibility and layout without direct LVGL calls from YAML.
- Interaction with system features
  - Temporarily overrides the central panel view but preserves context so rotation can resume correctly afterward.
  - Does not open the assistant popup; intended for quick, text-only feedback.

```mermaid
flowchart TD
Start(["Service call"]) --> ExecScript["Execute 'show vocal response' script"]
ExecScript --> PauseRotator["Pause central rotator"]
PauseRotator --> RenderText["Render text on main card"]
RenderText --> Wait["Wait (short duration)"]
Wait --> HideText["Hide text"]
HideText --> ResumeRotator["Resume central rotator"]
ResumeRotator --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:387-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L393)
- [tab5-scripts.yaml:511-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L511-L543)

**Section sources**
- [tab5-api-logic.yaml:387-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L393)
- [tab5-scripts.yaml:511-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L511-L543)

### Service: tab5_assist_reponse
- Input variables
  - texte: string — Markdown-formatted response text.
  - image_url: string — optional URL to an image to display below the text.
- Behavior
  - Selects the monospace font based on the persisted text size setting:
    - 0 → roboto_mono_20
    - 1 → roboto_mono_24
    - 2 → roboto_mono_28
  - Formats the Markdown (strips inline markers, converts bullets, aligns tables) and applies the selected font to the response label.
  - If image_url is non-empty:
    - Shows a “Loading image...” hint.
    - Hides any previously displayed image.
    - Sets the online_image URL to fetch and display the image.
  - Automatically opens the assistant popup and brings it to the foreground.
  - Resets activity timer to prevent auto-closing during response display.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome"
participant UI as "LVGL UI"
participant IMG as "Online Image"
HA->>ESP : tab5_assist_reponse(texte, image_url)
ESP->>ESP : Select font by assist_text_size
ESP->>UI : Format Markdown + set font + set text
alt image_url present
ESP->>UI : Show "Loading image..." hint
ESP->>IMG : Set URL to load image
IMG-->>UI : Display image when ready
else no image
ESP->>UI : Hide image widget and hint
end
ESP->>UI : Open assistant popup
```

**Diagram sources**
- [tab5-api-logic.yaml:398-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L398-L424)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)

**Section sources**
- [tab5-api-logic.yaml:398-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L398-L424)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)

### Markdown Formatting and Tables
- The C++ implementation normalizes UTF-8 input, strips inline Markdown markers, converts list bullets to a consistent symbol, and aligns tables using fixed-width columns.
- Separator rows are removed; only content rows are rendered.
- This ensures tables remain readable in monospace without a full Markdown engine.

```mermaid
flowchart TD
In["Input Markdown"] --> Normalize["Normalize UTF-8"]
Normalize --> ParseLines["Split into lines"]
ParseLines --> DetectTables{"Table block?"}
DetectTables --> |Yes| AlignCols["Compute column widths<br/>and pad cells"]
DetectTables --> |No| StripInline["Strip inline markers<br/>(bold/code/titles)"]
AlignCols --> BulletFix["Convert bullets to •"]
StripInline --> BulletFix
BulletFix --> Out["Formatted text for LVGL"]
```

**Diagram sources**
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)
- [tab5_custom.h:507-514](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L507-L514)

**Section sources**
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)
- [tab5_custom.h:507-514](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L507-L514)

### Font Size Selection Logic
- The assistant popup supports three text sizes mapped to monospace fonts:
  - Small (S): roboto_mono_20
  - Medium (M): roboto_mono_24
  - Large (L): roboto_mono_28
- The current size is stored in a global and applied whenever the response is set or when the user changes the size.

```mermaid
classDiagram
class AssistantPopup {
+lbl_assist_response
+btn_assist_size_s
+btn_assist_size_m
+btn_assist_size_l
}
class Fonts {
+roboto_mono_20
+roboto_mono_24
+roboto_mono_28
}
AssistantPopup --> Fonts : "applies selected font"
```

**Diagram sources**
- [assistant_popup.yaml:120-173](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L120-L173)
- [tab5-styles.yaml:153-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L153-L170)
- [tab5-scripts.yaml:998-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L998-L1010)

**Section sources**
- [assistant_popup.yaml:120-173](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L120-L173)
- [tab5-styles.yaml:153-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L153-L170)
- [tab5-scripts.yaml:998-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L998-L1010)

### Image Loading States
- When an image URL is provided:
  - A transient hint (“Loading image...”) appears above the image area.
  - The image widget is hidden until the image is fetched.
  - Once loaded, the image replaces the hint and becomes visible.
- When no image URL is provided:
  - Both the image widget and hint are hidden.

```mermaid
flowchart TD
Start(["Service call"]) --> CheckURL{"image_url empty?"}
CheckURL --> |Yes| HideAll["Hide image widget and hint"]
CheckURL --> |No| ShowHint["Show 'Loading image...' hint"]
ShowHint --> LoadImg["Set online_image URL"]
LoadImg --> Ready{"Image loaded?"}
Ready --> |Yes| ShowImg["Display image"]
Ready --> |No| KeepHint["Keep hint until loaded"]
HideAll --> End(["Done"])
ShowImg --> End
KeepHint --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:407-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L407-L424)
- [assistant_popup.yaml:288-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L288-L303)

**Section sources**
- [tab5-api-logic.yaml:407-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L407-L424)
- [assistant_popup.yaml:288-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L288-L303)

### Automatic Popup Opening Behavior
- The assistant popup opens automatically when:
  - A rich response arrives via tab5_assist_reponse.
  - A new request is detected in Discussion mode or if the popup is already open.
- Activity timers are reset to avoid auto-closing during interactions or while a response is being displayed.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome"
participant UI as "LVGL UI"
HA->>ESP : tab5_assist_reponse(...)
ESP->>UI : Format text + handle image
ESP->>UI : Open popup + bring to foreground
ESP->>UI : Reset activity timer
UI-->>User : Popup visible with response
```

**Diagram sources**
- [tab5-api-logic.yaml:424-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L424-L424)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)

**Section sources**
- [tab5-api-logic.yaml:424-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L424-L424)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)

### Integration with Wyoming Protocol STT/TTS Pipeline
- The device acts as a Home Assist satellite:
  - Local wake-word detection streams audio only when needed.
  - STT (Whisper) and TTS (Piper/cloud) run in Home Assistant.
  - The device displays pipeline states and plays back TTS through its DAC.
- The services documented here are invoked by the conversation agent to render textual responses and optional images alongside audio playback.

**Section sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

### Relationship to Dismissal Handling and Context Preservation
- Simple vocal responses temporarily override the main interface but preserve context so the central panel rotation resumes correctly after the brief display.
- Dismissal flows for alerts/info panels are separate and do not interfere with assistant popup behavior.
- The assistant popup remains open during active conversations and closes after inactivity or explicit user action.

**Section sources**
- [tab5-scripts.yaml:511-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L511-L543)
- [tab5-scripts.yaml:1013-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1013-L1099)

## Dependency Analysis
- tab5_api_logic.yaml defines the ESPHome services that trigger scripts and C++ functions.
- tab5_scripts.yaml orchestrates popup lifecycle, settings synchronization, and text sizing.
- tab5_custom.cpp/.h implements Markdown formatting and LVGL updates.
- assistant_popup.yaml defines the visual structure and widgets for the assistant popup.
- tab5_styles.yaml declares the monospace fonts used for table alignment and response text.

```mermaid
graph LR
API["tab5-api-logic.yaml"] --> Scripts["tab5-scripts.yaml"]
Scripts --> Cpp["tab5_custom.cpp/.h"]
Scripts --> UI["assistant_popup.yaml"]
UI --> Fonts["tab5-styles.yaml"]
```

**Diagram sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-styles.yaml:153-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L153-L170)

**Section sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-styles.yaml:153-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L153-L170)

## Performance Considerations
- Markdown formatting runs on-device; keep responses concise to minimize CPU usage on the ESP32-P4.
- Image downloads occur over Wi-Fi; large images may introduce latency. Prefer small, optimized PNGs.
- Avoid excessive push payloads during TTS playback to prevent collisions with I2S DMA traffic.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No popup appears for rich responses
  - Ensure the service includes a non-empty texte field.
  - Verify assist_text_size is set to a valid value (0/1/2).
  - Confirm the assistant popup is not blocked by another modal.
- Images not showing
  - Check that image_url is a valid, reachable URL.
  - Confirm the online_image component is configured and the device has network access.
  - Look for the “Loading image...” hint; if it persists, the image may be failing to load.
- Markdown tables misaligned
  - Use pipe-delimited rows consistently.
  - Avoid mixing tabs/spaces inconsistently; rely on the formatter to align columns.
- Popup closes unexpectedly
  - Interact with the popup to reset the inactivity timer.
  - Be aware of automatic closing after prolonged inactivity.

**Section sources**
- [tab5-api-logic.yaml:398-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L398-L424)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-scripts.yaml:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L915)
- [tab5-scripts.yaml:1013-1099](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1013-L1099)

## Conclusion
The Tab5 voice assistant services provide two complementary ways to present responses:
- tab5_maj_reponse_vocale for quick, text-only feedback on the main interface.
- tab5_assist_reponse for rich, formatted responses with optional images in a dedicated popup.

Together with robust Markdown formatting, configurable font sizes, and careful integration with the Home Assistant Wyoming STT/TTS pipeline, they deliver clear, accessible feedback for both hands-free and interactive use cases.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Service Calls from Home Assistant
- Simple voice response
  - Service: tab5_maj_reponse_vocale
  - Variables:
    - texte: "Your command was executed."
- Rich voice response with Markdown and image
  - Service: tab5_assist_reponse
  - Variables:
    - texte: "Here is the summary:\n\n| Item | Value |\n| --- | --- |\n| Temperature | 22°C |\n| Humidity | 45% |\n\nLet me know if you need more details."
    - image_url: "https://example.com/chart.png"

[No sources needed since this section provides example usage]