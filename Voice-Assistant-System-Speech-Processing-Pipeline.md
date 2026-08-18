# Speech Processing Pipeline

<cite>
**Referenced Files in This Document**
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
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
This document explains the complete speech processing pipeline from microphone input to audio output on the Tab5 device. It covers:
- I2S-based audio capture and ES8388 DAC playback
- Wake-word detection and real-time streaming to Home Assistant’s Voice pipeline
- STT (Whisper) and TTS (Piper or cloud) integration via ESPHome’s voice assistant component
- UI state feedback through microphone icon color coding
- Configuration for network, service endpoints, audio quality, and fallback behavior when services are unavailable

The pipeline is designed so that wake-word detection runs locally with no network traffic until a wake word is detected. At that point, audio streams over Wi‑Fi to Home Assistant, which performs STT, intent processing, and TTS, then returns an audio stream played back on the device.

**Section sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Project Structure
The speech pipeline spans firmware configuration and documentation:
- Firmware configuration defines I2S audio, microphone, speaker, media player, wake-word model, and voice assistant callbacks that drive UI state changes
- Documentation describes capture parameters, playback format, pipeline states, and mode selection

```mermaid
graph TB
A["Microphone (I2S)<br/>ES7210 ADC"] --> B["Wake Word Detection<br/>micro_wake_word"]
B --> C["Voice Assistant<br/>ESPHome voice_assistant"]
C --> D["Home Assistant Voice Pipeline<br/>STT Whisper / TTS Piper or Cloud"]
D --> E["Media Player<br/>announcement_pipeline"]
E --> F["Speaker (I2S)<br/>ES8388 DAC"]
```

**Diagram sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [tab5-hardware.yaml:290-401](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L401)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

**Section sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [tab5-hardware.yaml:290-401](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L401)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Core Components
- I2S Audio Capture: Configured with ES7210 ADC at 16 kHz, 16-bit mono; gain staged in analog to preserve SNR and avoid digital clipping
- Wake Word Detection: micro_wake_word runs continuously on-device; triggers voice_assistant.start on wake word
- Voice Assistant Integration: ESPHome voice_assistant component streams audio to Home Assistant, handles STT/TTS lifecycle, and drives UI state via callbacks
- Media Player and Playback: announcement_pipeline declares preferred format (FLAC, 24 kHz, mono); speaker uses ES8388 DAC with buffered streaming
- UI State Feedback: Microphone icon color reflects pipeline state (grey idle, green listening, orange processing, blue speaking, red error)

Key behaviors:
- Gain staging prioritizes analog gain (mic_gain: 30dB) and keeps digital gain_factor at 1
- Noise suppression level set to 0 to avoid distorting natural speech expected by Whisper
- Playback buffer_duration: 500ms to absorb network jitter during streamed TTS

**Section sources**
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)
- [tab5-hardware.yaml:176-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L176-L198)
- [tab5-hardware.yaml:203-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L220)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)

## Architecture Overview
The end-to-end flow:
1. Wake-word model listens locally on I2S audio frames
2. On detection, voice_assistant.start begins streaming audio to Home Assistant
3. Home Assistant performs STT (Whisper), processes intent, and synthesizes TTS (Piper or cloud)
4. TTS audio is streamed back and played via the media_player entity to the ES8388 DAC
5. UI updates reflect current pipeline state through callback-driven icon coloring

```mermaid
sequenceDiagram
participant Mic as "Microphone (I2S)"
participant MW as "micro_wake_word"
participant VA as "voice_assistant"
participant HA as "Home Assistant Voice Pipeline"
participant MP as "media_player"
participant Spk as "Speaker (ES8388)"
Mic->>MW : Continuous audio frames
MW-->>VA : Wake word detected
VA->>HA : Stream audio (STT Whisper)
HA-->>VA : Text + Intent
VA->>HA : Request TTS (Piper/Cloud)
HA-->>MP : Stream TTS audio (FLAC, 24kHz)
MP->>Spk : Play via I2S
VA-->>VA : Callbacks update UI colors
```

**Diagram sources**
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)

## Detailed Component Analysis

### Audio Capture (I2S and ES7210)
- Sample rate: 16 kHz, bit depth: 16-bit, channels: mono
- Interface: I2S with dedicated pins for DIN, BCLK, LRCLK
- Analog gain: mic_gain set to 30dB before ADC to improve SNR; digital gain_factor kept at 1 to avoid clipping
- DC offset correction enabled to handle any bias from ES7210

```mermaid
flowchart TD
Start(["Audio Capture Init"]) --> ADC["ES7210 ADC<br/>16kHz, 16-bit, Mono"]
ADC --> Gain["Analog Gain Stage<br/>mic_gain: 30dB"]
Gain --> Stream["I2S Stream<br/>DIN/BCLK/LRCLK"]
Stream --> MW["micro_wake_word<br/>Continuous Listening"]
MW --> |Wake Detected| VA["voice_assistant.start"]
```

**Diagram sources**
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

**Section sources**
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

### Wake-Word Detection and Interruption
- micro_wake_word runs continuously with task stack in PSRAM to save SRAM
- Models include default “okay_nabu” and optional “Stop” model for local control
- On wake word, device either interrupts ongoing TTS/response or starts voice_assistant session
- During alarm ringing, wake words stop the alarm; “Stop” can also halt shutter movement locally

```mermaid
flowchart TD
Listen["Wake Word Listening"] --> Detect{"Wake Word?"}
Detect --> |No| Listen
Detect --> |Yes| CheckAlarm{"Alarm Ringing?"}
CheckAlarm --> |Yes| StopAlarm["Stop Alarm"]
CheckAlarm --> |No| CheckStop{"'Stop' Model?"}
CheckStop --> |Yes| LocalAction["Local Action<br/>e.g., stop shutter"]
CheckStop --> |No| Interrupt{"Interrupt TTS/Response?"}
Interrupt --> |Yes| InterruptAction["Stop Session + Re-listen"]
Interrupt --> |No| StartVA["Start Voice Assistant"]
```

**Diagram sources**
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:303-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L303-L394)

**Section sources**
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:303-394](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L303-L394)

### Voice Assistant Integration (STT/TTS)
- voice_assistant ties microphone, media player, and wake-word components together
- noise_suppression_level set to 0 to preserve natural speech for Whisper
- auto_gain configured on HA side to optimize levels
- Callbacks update UI state and manage scripts for arm/disarm logic

```mermaid
classDiagram
class VoiceAssistant {
+microphone
+media_player
+micro_wake_word
+noise_suppression_level
+auto_gain
+on_listening()
+on_stt_end()
+on_tts_start()
+on_end()
+on_error()
}
class Microphone {
+i2s_audio
+sample_rate
+bits_per_sample
}
class MediaPlayer {
+announcement_pipeline
+on_announcement()
+on_idle()
}
class WakeWord {
+models
+on_wake_word_detected()
}
VoiceAssistant --> Microphone : "uses"
VoiceAssistant --> MediaPlayer : "plays TTS"
VoiceAssistant --> WakeWord : "integrates"
```

**Diagram sources**
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)

**Section sources**
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)

### Audio Playback (ES8388 DAC)
- Announcement pipeline declares preferred format: FLAC, 24 kHz, mono
- Speaker configured with ES8388 DAC, stereo channel capability, 500ms buffer duration
- Boot sequence ensures amplifier enable after backlight and volume setup to avoid pops
- Traffic pacing prevents LVGL pushes from colliding with active audio DMA

```mermaid
flowchart TD
TTSStream["TTS Stream (FLAC, 24kHz)"] --> MP["media_player"]
MP --> Buffer["Buffer Duration: 500ms"]
Buffer --> DAC["ES8388 DAC"]
DAC --> Amp["Amplifier"]
Amp --> Speaker["Built-in Speaker"]
```

**Diagram sources**
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:203-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L220)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

**Section sources**
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:203-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L220)
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)

### Pipeline State Machine and Visual Feedback
The microphone icon color indicates pipeline state:
- Grey: Idle (wake word listening)
- Green: Listening (actively capturing speech)
- Orange: Processing (analyzing command)
- Blue: Speaking (TTS playing)
- Red: Error (no result or failure)
- Dim grey: Wake word disabled

Callbacks in voice_assistant directly set icon color via LVGL styling tokens.

```mermaid
stateDiagram-v2
[*] --> Idle : "Grey"
Idle --> Listening : "Green"
Listening --> Processing : "Orange"
Processing --> Speaking : "Blue"
Speaking --> Idle : "Grey"
Processing --> Error : "Red"
Error --> Idle : "Grey"
Idle --> Disabled : "Dim Grey"
Disabled --> Idle : "Re-enable"
```

**Diagram sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:85-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L98)

**Section sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:85-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L98)

### Assistant Mode Selection
Two modes available:
- Home Assistant mode: standard conversation agent for automation tasks
- Discussion/LLM mode: routes to a fast chat path via vromvrom-engine

Mode is stored in a global bool and reflected in UI and HA entities.

**Section sources**
- [voice_assistant.md:102-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L111)

## Dependency Analysis
Component relationships:
- micro_wake_word depends on microphone and triggers voice_assistant
- voice_assistant depends on microphone, media_player, and micro_wake_word
- media_player depends on speaker and announcement_pipeline settings
- UI callbacks depend on LVGL components and UIColor tokens

```mermaid
graph TB
MW["micro_wake_word"] --> VA["voice_assistant"]
VA --> MP["media_player"]
MP --> SPK["speaker"]
VA --> UI["LVGL UI<br/>icon_mic_status"]
MW --> MIC["microphone"]
SPK --> DAC["es8388_dac"]
```

**Diagram sources**
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-hardware.yaml:203-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L220)
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)

**Section sources**
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-hardware.yaml:203-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L203-L220)
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)

## Performance Considerations
- Wake-word CPU usage: ~5–8% on ESP32-P4 at 400 MHz; acceptable headroom remains for LVGL, I2S, and Wi‑Fi
- I2S DMA activity during TTS playback consumes CPU and memory bandwidth; traffic pacing delays prevent collisions with large payload pushes
- Playback buffer_duration: 500ms absorbs network jitter; lowering risks audible gaps
- Format choice (FLAC, 24 kHz) balances fidelity and bandwidth; revisit when TTS engines change

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- STT/TTS broken with duplicate entity warnings: check Home Assistant logs for unique ID conflicts across automations/sensors/climate/calendar entities
- Network hiccups causing micro-gaps in TTS: ensure buffer_duration remains at 500ms; avoid lowering
- Wake-word false positives or missed detections: verify analog gain staging and consider adjusting noise suppression only if recognition degrades in noisy environments
- Amplifier pop on boot: confirm amplifier enable occurs after backlight and media_player volume setup

**Section sources**
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)

## Conclusion
The Tab5 speech pipeline integrates local wake-word detection, real-time audio streaming to Home Assistant, and high-quality TTS playback. Careful gain staging, buffering, and callback-driven UI feedback ensure reliable operation. The design supports two assistant modes and adapts to different TTS engines while maintaining audio fidelity and responsiveness.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Summary
- Audio capture: 16 kHz, 16-bit, mono, I2S with ES7210 ADC
- Wake word: micro_wake_word with models “okay_nabu” and optional “Stop”
- Voice assistant: noise_suppression_level 0, auto_gain 15dBFS
- Playback: announcement_pipeline FLAC, 24 kHz, mono; speaker buffer 500ms
- UI state: icon color reflects pipeline state via callbacks

**Section sources**
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)
- [tab5-hardware.yaml:290-301](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L301)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:85-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L98)