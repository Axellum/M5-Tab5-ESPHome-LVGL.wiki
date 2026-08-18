# Voice Assistant Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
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
This document explains the voice assistant API services that render responses on the Tab5 device:
- tab5_maj_reponse_vocale: displays a simple text response in the central banner for a short time.
- tab5_assist_reponse: renders rich, markdown-formatted responses with optional images and automatically opens the assistant popup.

It covers how responses are formatted, how font size is selected based on user preference, how images are loaded and displayed, and how the assistant popup opens automatically. It also documents the Wyoming protocol integration (STT/TTS pipeline) and how responses are rendered in the assistant popup interface.

## Project Structure
The voice assistant UI and API surface are implemented across several files:
- API services are declared in the ESPHome API logic file.
- The assistant popup layout defines where STT transcription and Markdown responses appear, plus an image slot.
- C++ helpers format lightweight Markdown and set fonts/text on LVGL widgets.
- Scripts manage popup open/close behavior, settings synchronization, and temporary vocal responses.
- Hardware configuration integrates the Wyoming-based voice pipeline and image loading components.

```mermaid
graph TB
HA["Home Assistant"] --> |Wyoming STT/TTS| ESP["ESPHome Device"]
ESP --> |API service| API["tab5-api-logic.yaml"]
API --> |Render text| LVGL["LVGL UI"]
API --> |Open popup| Scripts["tab5-scripts.yaml"]
Scripts --> Popup["assistant_popup.yaml"]
API --> |Image URL| OnlineImg["online_image component"]
OnlineImg --> Popup
```

**Diagram sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-scripts.yaml:903-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L943)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

**Section sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-scripts.yaml:903-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L943)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

## Core Components
- tab5_maj_reponse_vocale: Accepts a plain text string and shows it temporarily in the central panel banner using a script that pauses rotation, displays the text, then hides it after a delay.
- tab5_assist_reponse: Accepts a Markdown-compatible text string and an optional image URL. It formats the text, selects the appropriate monospace font based on user preference, optionally loads an image via online_image, and opens the assistant popup automatically.

Key behaviors:
- Simple text responses: shown briefly in the central banner without opening the popup.
- Rich responses: rendered in the assistant popup with Markdown formatting and optional images; popup opens automatically.
- Font selection: small/medium/large sizes mapped to specific monospace fonts based on a persisted setting.
- Image handling: if provided, the image URL is set on an online_image component; download completion reveals the image widget and hides placeholders; errors show a hint label.

**Section sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [tab5-scripts.yaml:510-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L510-L543)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-custom.cpp:1492-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1574)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

## Architecture Overview
The voice assistant pipeline integrates Home Assistant’s Assist satellite with local Wyoming STT/TTS engines and the Tab5 UI:
- Wake-word detection runs on-device; audio streams to HA when triggered.
- HA performs STT (Wyoming Whisper), intent processing, and TTS (Wyoming Piper or cloud).
- Responses can be simple text (banner) or rich Markdown + image (popup).
- The assistant popup auto-opens for rich responses or discussion-mode requests.

```mermaid
sequenceDiagram
participant User as "User"
participant Device as "ESPHome Device"
participant HA as "Home Assistant"
participant Wyoming as "Wyoming STT/TTS"
participant API as "tab5-api-logic.yaml"
participant Scripts as "tab5-scripts.yaml"
participant Popup as "assistant_popup.yaml"
participant Img as "online_image"
User->>Device : Speak wake word
Device->>HA : Stream audio (I2S capture)
HA->>Wyoming : STT -> Text
HA->>Wyoming : TTS -> Audio
HA-->>Device : Play TTS audio
HA->>API : Call tab5_assist_reponse(texte, image_url?)
API->>API : Format Markdown, select font
alt image_url provided
API->>Img : Set URL and update
Img-->>Popup : Show image on download success
else no image_url
API->>Popup : Hide image area
end
API->>Scripts : Open assistant popup
Scripts->>Popup : Animate open, sync settings
```

**Diagram sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [tab5-api-logic.yaml:395-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L395-L424)
- [tab5-scripts.yaml:903-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L943)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

## Detailed Component Analysis

### Service: tab5_maj_reponse_vocale
- Purpose: Display a simple text response in the central banner temporarily.
- Input: texte (string).
- Behavior: Pauses central panel rotation, shows the text with scrolling if needed, hides after a fixed duration, then resumes rotation.
- Rendering: Uses C++ helpers to show/hide the banner and adjust width/scrolling mode based on content length.

```mermaid
flowchart TD
Start(["Service Entry"]) --> CheckPanel{"On central panel?"}
CheckPanel --> |Yes| PauseRot["Pause rotation"]
PauseRot --> ShowText["Show text in banner"]
ShowText --> Delay["Wait 8 seconds"]
Delay --> HideText["Hide banner"]
HideText --> ResumeRot["Resume rotation"]
CheckPanel --> |No| End(["Exit"])
ResumeRot --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:387-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L393)
- [tab5-scripts.yaml:510-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L510-L543)
- [tab5_custom.cpp:1407-1427](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1407-L1427)

**Section sources**
- [tab5-api-logic.yaml:387-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L393)
- [tab5-scripts.yaml:510-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L510-L543)
- [tab5_custom.cpp:1407-1427](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1407-L1427)

### Service: tab5_assist_reponse
- Purpose: Render rich responses in the assistant popup with Markdown formatting and optional images.
- Inputs:
  - texte (string): Markdown-compatible text (supports tables, bold, code, lists).
  - image_url (string, optional): PNG URL to display below the text.
- Behavior:
  - Formats text via a lightweight Markdown formatter that strips inline markers, converts list bullets, and aligns table columns by UTF-8 code points.
  - Selects font size based on a persisted setting (small/medium/large) mapped to specific monospace fonts.
  - If image_url is present, sets the online_image URL, shows a loading hint, hides the image until download completes, and handles errors gracefully.
  - Automatically opens the assistant popup.

```mermaid
flowchart TD
Start(["Service Entry"]) --> Format["Format Markdown text"]
Format --> FontSel["Select font by size setting"]
FontSel --> HasImg{"image_url empty?"}
HasImg --> |No| ShowHint["Show 'Loading image...'"]
ShowHint --> SetURL["Set online_image URL"]
SetURL --> Download{"Download success?"}
Download --> |Yes| RevealImg["Reveal image widget"]
Download --> |No| ShowErr["Show error hint"]
HasImg --> |Yes| HideImg["Hide image area"]
RevealImg --> OpenPopup["Open assistant popup"]
ShowErr --> OpenPopup
HideImg --> OpenPopup
OpenPopup --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:395-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L395-L424)
- [tab5_custom.cpp:1492-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1574)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

**Section sources**
- [tab5-api-logic.yaml:395-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L395-L424)
- [tab5_custom.cpp:1492-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1574)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

### Response Formatting Logic
- Markdown support:
  - Strips inline markers like bold, italic, code, strikethrough.
  - Converts list bullets to a consistent bullet character.
  - Detects table blocks and aligns columns by measuring UTF-8 code point widths, ensuring monospace alignment.
  - Removes header markers and separator lines for clean rendering.
- Font selection:
  - Small/Medium/Large sizes map to distinct monospace fonts.
  - Selection is driven by a persisted global setting updated via scripts.
- Request vs Response:
  - STT transcription (“Your request”) is normalized and trimmed.
  - Responses are formatted and set with the selected font.

```mermaid
classDiagram
class MarkdownFormatter {
+format_assist_markdown(in) string
+assist_strip_inline_md(s) string
+assist_is_table_sep(line) bool
+assist_split_cells(row) vector<string>
+assist_utf8_cp_len(s) size_t
}
class FontSelector {
+select_font(size_idx) Font*
}
class AssistantUI {
+assist_set_request(lbl, text) void
+assist_set_response(lbl, text, font) void
+assist_apply_text_size(lbl, size_idx, f_s, f_m, f_l, btn_s, btn_m, btn_l) void
}
MarkdownFormatter --> AssistantUI : "formats text"
FontSelector --> AssistantUI : "applies font"
```

**Diagram sources**
- [tab5_custom.cpp:1433-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1433-L1574)
- [tab5-scripts.yaml:998-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L998-L1010)

**Section sources**
- [tab5_custom.cpp:1433-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1433-L1574)
- [tab5-scripts.yaml:998-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L998-L1010)

### Image Loading Mechanisms
- The assistant popup includes a scrollable response area with:
  - A label for text.
  - An image widget bound to an online_image component.
  - A hint label for loading/error states.
- When an image URL is provided:
  - The online_image component is updated with the URL.
  - On successful download, the image widget becomes visible and any hint is hidden.
  - On error, a hint label indicates unavailability and the image widget remains hidden.
- The image is decoded in PSRAM as RGB565 and resized to fit the designated area.

```mermaid
sequenceDiagram
participant API as "tab5-api-logic.yaml"
participant Img as "online_image"
participant Popup as "assistant_popup.yaml"
API->>Img : set_url(image_url)
Img-->>Popup : on_download_finished -> reveal image
Img-->>Popup : on_error -> show hint, hide image
```

**Diagram sources**
- [tab5-api-logic.yaml:407-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L407-L424)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

**Section sources**
- [tab5-api-logic.yaml:407-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L407-L424)
- [assistant_popup.yaml:271-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L271-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

### Automatic Popup Opening Behavior
- Rich responses always open the assistant popup automatically.
- For new voice requests:
  - In Discussion mode or if the popup is already open, the popup opens automatically.
  - In Home Automation mode, short commands do not open the popup; the central banner remains the quick feedback channel.
- The popup animation moves the modal to the foreground and synchronizes settings (mode, mute, volume, text size).

```mermaid
flowchart TD
Start(["New Request / Response"]) --> Mode{"Discussion mode or popup open?"}
Mode --> |Yes| Open["Open assistant popup"]
Mode --> |No| Banner["Use central banner only"]
Open --> Sync["Sync settings (mode, mute, volume, size)"]
Sync --> End(["Done"])
Banner --> End
```

**Diagram sources**
- [tab5-scripts.yaml:925-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L925-L943)
- [tab5-scripts.yaml:903-916](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L916)

**Section sources**
- [tab5-scripts.yaml:925-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L925-L943)
- [tab5-scripts.yaml:903-916](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L916)

### Wyoming Protocol Integration
- The device acts as a Home Assistant Assist Satellite:
  - Local wake-word detection triggers audio streaming over I2S.
  - HA performs STT using Wyoming Whisper and TTS using Wyoming Piper or cloud engines.
  - The Tab5 plays back TTS through its DAC and speaker.
- Visual feedback reflects pipeline states (listening, processing, speaking, error).
- Optional custom conversation agent routes to a lightweight LLM path or specialist work.

```mermaid
sequenceDiagram
participant Device as "ESPHome Device"
participant HA as "Home Assistant"
participant STT as "Wyoming Whisper"
participant Agent as "Conversation Agent"
participant TTS as "Wyoming Piper/Cloud"
Device->>HA : Stream audio on wake word
HA->>STT : Transcribe speech
STT-->>HA : Text
HA->>Agent : Process intent
Agent-->>HA : Action or reply
HA->>TTS : Synthesize speech
TTS-->>Device : Audio stream
Device-->>Device : Play via ES8388
```

**Diagram sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [voice_assistant.md:23-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L39)
- [voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)

**Section sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [voice_assistant.md:23-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L39)
- [voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)

## Dependency Analysis
- API services depend on:
  - C++ helpers for Markdown formatting and LVGL updates.
  - Scripts for popup management and temporary banners.
  - UI components for layout and widgets.
  - Hardware components for image loading and voice pipeline callbacks.
- Coupling:
  - tab5_api_logic.yaml orchestrates UI updates via scripts and C++ functions.
  - assistant_popup.yaml provides the visual structure consumed by scripts and API logic.
  - tab5_custom.cpp encapsulates rendering logic reused by both services.
  - tab5_hardware.yaml configures online_image and voice callbacks.

```mermaid
graph LR
API["tab5-api-logic.yaml"] --> CPP["tab5_custom.cpp"]
API --> Scripts["tab5-scripts.yaml"]
Scripts --> Popup["assistant_popup.yaml"]
API --> HW["tab5-hardware.yaml"]
Popup --> HW
```

**Diagram sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [tab5_custom.cpp:1492-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1574)
- [tab5-scripts.yaml:903-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L943)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

**Section sources**
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)
- [tab5_custom.cpp:1492-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1574)
- [tab5-scripts.yaml:903-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L903-L943)
- [assistant_popup.yaml:231-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L303)
- [tab5-hardware.yaml:412-439](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L412-L439)

## Performance Considerations
- Markdown formatting is lightweight and designed for monospace rendering without a full Markdown engine.
- Image downloads use online_image with PSRAM decoding and resizing to minimize memory pressure.
- Temporary vocal responses pause central panel rotation to avoid conflicts with UI updates.
- Popup idle timeout prevents automatic closure during active interaction; activity resets on interactions and voice events.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Image not showing:
  - Verify image_url is non-empty and accessible.
  - Check online_image error handler for hints; ensure the image widget is hidden until download completes.
- Markdown misalignment:
  - Ensure tables use pipe-delimited rows and separators; the formatter aligns columns by UTF-8 code points.
- Popup not opening:
  - In Home Automation mode, short commands do not open the popup; use Discussion mode or long-press mic to open manually.
- Font size changes not applied:
  - Confirm assist_text_size setting is updated and assist_apply_text_size is called.

**Section sources**
- [tab5-api-logic.yaml:407-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L407-L424)
- [tab5_custom.cpp:1492-1574](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1574)
- [tab5-scripts.yaml:925-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L925-L943)
- [tab5-scripts.yaml:998-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L998-L1010)

## Conclusion
The Tab5 voice assistant services provide two complementary response modes:
- Simple text responses via tab5_maj_reponse_vocale for quick feedback in the central banner.
- Rich Markdown responses via tab5_assist_reponse with optional images and automatic popup opening for detailed information.

The system integrates seamlessly with Home Assistant’s Wyoming-based STT/TTS pipeline, offering local-first operation with optional cloud paths. The assistant popup delivers a polished, accessible interface for complex responses, while maintaining performance and usability constraints suitable for embedded hardware.

[No sources needed since this section summarizes without analyzing specific files]