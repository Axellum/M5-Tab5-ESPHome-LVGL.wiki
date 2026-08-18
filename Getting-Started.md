# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [installation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md)
- [demo_mode.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [HomeAssistant_Config/README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [demo_pusher.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py)
- [requirements.txt](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/requirements.txt)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites Checklist](#prerequisites-checklist)
3. [Project Structure Overview](#project-structure-overview)
4. [Step-by-Step Installation](#step-by-step-installation)
5. [Demo Mode Without Home Assistant](#demo-mode-without-home-assistant)
6. [WiFi Configuration](#wifi-configuration)
7. [Home Assistant Integration Setup](#home-assistant-integration-setup)
8. [Initial Device Verification](#initial-device-verification)
9. [Troubleshooting Common Issues](#troubleshooting-common-issues)
10. [Expected Outcomes and Next Steps](#expected-outcomes-and-next-steps)

## Introduction
This guide helps you set up the M5Stack Tab5 V2 as a Home Assistant dashboard using ESPHome and LVGL. You will:
- Prepare hardware and software prerequisites
- Configure user entities and secrets
- Flash the device via USB, then update wirelessly via OTA
- Optionally test with a standalone demo script without installing Home Assistant
- Connect to Home Assistant and verify everything works
- Troubleshoot common issues like connection problems, compilation errors, and OTA failures

The project is push-only: the device never polls for data; it only reacts to service calls from Home Assistant or any client that speaks the ESPHome native API.

**Section sources**
- [README.md:82-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L87)
- [installation.md:9-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L9-L20)

## Prerequisites Checklist
Before starting, ensure you have:
- A working Home Assistant instance (any installation method)
- ESPHome add-on or standalone CLI installed
- ESPHome version at least 2026.7.0 (enforced by the main configuration file)
- M5Stack Tab5 V2 (ESP32-P4 variant)
- Optional but commonly used:
  - Weather integration (e.g., Météo-France if you are in France)
  - Google Calendar integration (for planning screen)
  - Home Assistant Voice pipeline configured (for voice assistant features)

Expected outcome: Your environment can compile and run ESPHome projects targeting the Tab5 V2.

**Section sources**
- [installation.md:9-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L9-L20)
- [tab5-ha-hmi.yaml:12-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L15)

## Project Structure Overview
Key files for getting started:
- Entry point: tab5-ha-hmi.yaml includes all packages and sets boot behavior
- User entity mapping: Tab5/user_entities.example.yaml (copy to user_entities.yaml)
- Secrets: secrets.yaml at repository root (Wi-Fi, encryption key, OTA password)
- Home Assistant examples: HomeAssistant_Config/ (automations, scripts, templates, packages)
- Demo mode: tools/demo/demo_pusher.py (standalone script to drive the device without HA)

```mermaid
graph TB
A["tab5-ha-hmi.yaml"] --> B["Tab5/user_entities.yaml"]
A --> C["secrets.yaml"]
A --> D["Tab5/tab5-lvgl.yaml"]
A --> E["Tab5/tab5-api-logic.yaml"]
A --> F["Tab5/tab5-hardware.yaml"]
G["HomeAssistant_Config/*"] --> H["Automations & Scripts"]
I["tools/demo/demo_pusher.py"] --> J["Device via ESPHome API"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L192)
- [HomeAssistant_Config/README.md:20-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L20-L38)
- [demo_mode.md:19-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L19-L35)

**Section sources**
- [tab5-ha-hmi.yaml:10-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L192)
- [HomeAssistant_Config/README.md:20-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L20-L38)

## Step-by-Step Installation
Follow these steps to install and flash the Tab5:

1. Clone the repository and locate the entry point
   - The main file is tab5-ha-hmi.yaml at the repository root
   - All other YAML files in Tab5/ are included as packages by this entry point

2. Create your entity substitutions file
   - Copy Tab5/user_entities.example.yaml to Tab5/user_entities.yaml
   - Replace placeholder entity IDs with your Home Assistant entities
   - These substitutions propagate throughout all packages

3. Create your secrets file
   - Create secrets.yaml at the repository root
   - Add Wi-Fi SSID/password, api_encryption_key, and ota_password
   - Generate a valid api_encryption_key using the provided Python command

4. Set up Home Assistant automations
   - Copy example files from HomeAssistant_Config/ into your Home Assistant configuration
   - Merge automations, scripts, and template sensors into your existing configuration
   - Replace placeholder entity names with your actual entities

5. First flash via USB
   - Connect the Tab5 to your computer via USB-C
   - Compile and flash using ESPHome CLI or Dashboard
   - The first flash must be done over USB; subsequent updates can use OTA

Expected outcomes after each step:
- After step 1: You have the correct entry point identified
- After step 2: Your device knows which Home Assistant entities to display
- After step 3: Your device has network credentials and security keys
- After step 4: Home Assistant can push data to your device
- After step 5: Your Tab5 is running the firmware and connected to Wi-Fi

**Section sources**
- [installation.md:23-117](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L23-L117)
- [user_entities.example.yaml:9-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L9-L12)

## Demo Mode Without Home Assistant
If you want to test the device without setting up Home Assistant, use the standalone demo mode:

1. Flash normally but keep user_entities.example.yaml unmodified
   - Copy it to user_entities.yaml without changes
   - You still need secrets.yaml with Wi-Fi credentials and api_encryption_key

2. Find your device's IP address
   - Check ESPHome dashboard, router, or use esphome logs

3. Install demo dependencies and run the script
   - Install aioesphomeapi from requirements.txt
   - Run demo_pusher.py with your device IP and encryption key
   - The script connects using the same ESPHome API library that Home Assistant uses

4. Watch the screen cycle through demo scenes
   - Weather, climate, planning, plant moisture, and alerts
   - Every ~20 seconds, different scenes are pushed to demonstrate functionality

5. Stop the script with Ctrl+C when done
   - Nothing persists outside the device itself

The demo mode is purely additive and doesn't modify any firmware files. It proves the touchscreen and UI work before investing time in full Home Assistant setup.

**Section sources**
- [demo_mode.md:7-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L7-L35)
- [demo_pusher.py:16-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L16-L22)
- [requirements.txt:1-4](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/requirements.txt#L1-L4)

## WiFi Configuration
WiFi settings are stored in secrets.yaml and referenced by the ESPHome configuration:

- wifi_ssid: Your Wi-Fi network name
- wifi_password: Your Wi-Fi password  
- api_encryption_key: Base64-encoded 32-byte key for secure communication
- ota_password: Password for wireless updates

Generate the encryption key using the Python command provided in the installation documentation. The device will connect to your network during the flashing process and register with ESPHome's OTA server for future updates.

Expected outcome: Your Tab5 connects to Wi-Fi and appears in your ESPHome dashboard.

**Section sources**
- [installation.md:69-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L69-L86)
- [installation.md:121-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L121-L130)

## Home Assistant Integration Setup
After flashing, configure Home Assistant to communicate with your Tab5:

1. Enable the ESPHome integration in Home Assistant
   - Your device should appear automatically once connected to Wi-Fi
   - If not, add it manually using the device's IP address

2. Copy Home Assistant configuration files
   - Move automations_examples.yaml.example content to your automations.yaml
   - Include scripts_examples.yaml in your scripts section
   - Add template_sensors_examples.yaml to your template configuration
   - Enable packages directory if using package-based configuration

3. Replace placeholder entities
   - Update city names, climate entities, calendar integrations
   - Ensure all entity IDs match your actual Home Assistant setup

4. Test the connection
   - Check that Home Assistant can see the Tab5 device
   - Verify that service calls work from Developer Tools
   - Monitor device logs for successful connections

Expected outcome: Home Assistant can push data to your Tab5, and the device responds to commands.

**Section sources**
- [HomeAssistant_Config/README.md:20-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L20-L38)
- [HomeAssistant_Config/README.md:118-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L118-L135)

## Initial Device Verification
Verify your Tab5 is working correctly with these checks:

1. Physical verification
   - Screen displays the dashboard interface
   - Touchscreen responds to taps and gestures
   - Device shows stable Wi-Fi connection in diagnostics

2. Network verification
   - Device appears in ESPHome dashboard
   - Can connect via `esphome logs` command
   - OTA updates work for subsequent flashes

3. Home Assistant verification
   - Device entity exists in Home Assistant
   - Service calls succeed from Developer Tools
   - Push notifications update the display

4. Feature verification
   - Clock and basic sensors display correctly
   - Weather data updates (if weather integration configured)
   - Climate controls respond to commands

Expected outcome: Your Tab5 is fully operational and integrated with Home Assistant.

**Section sources**
- [installation.md:105-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L105-L130)
- [HomeAssistant_Config/README.md:138-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L138-L157)

## Troubleshooting Common Issues

### Connection Problems
**Symptom**: Device won't connect to Wi-Fi or Home Assistant
- Check that secrets.yaml contains correct Wi-Fi credentials
- Verify the device is on the same network as Home Assistant
- Ensure firewall rules allow ESPHome API port 6053
- Check for exhausted API connections from previous debugging sessions

**Fix**: 
- Regenerate api_encryption_key if corrupted
- Close orphaned `esphome logs` processes
- Restart both device and Home Assistant

### Compilation Errors
**Symptom**: ESPHome compilation fails
- Verify ESPHome version is 2026.7.0 or later
- Check that user_entities.yaml exists and is properly formatted
- Ensure all required files are included in the build

**Fix**:
- Update ESPHome to required version
- Validate YAML syntax in user_entities.yaml
- Check include paths for custom components

### OTA Flashing Failures
**Symptom**: OTA updates fail or device becomes unresponsive
- Perform a full power cycle (unplug USB-C for 15 seconds)
- Check that Wi-Fi co-processor came up successfully
- Verify network connectivity between development machine and device

**Fix**:
- Use USB cable for initial flashing if OTA fails
- Power cycle the device completely
- Check serial console output for detailed error messages

### Black Screen After Reboot
**Symptom**: Device reboots but screen stays black
- This is a known issue with the display reset sequence
- Requires a delay before resetting the display through the GPIO expander

**Fix**:
- The firmware includes a built-in delay to handle this
- If modifying boot sequences, preserve the critical delay
- Full power cycle may be necessary in some cases

### Missing Data Updates
**Symptom**: Device is online but weather/planning/climate data not updating
- Check that Home Assistant push automations are enabled
- Verify the primary active flag is turned on
- Ensure no condition guards are blocking the automation flow

**Fix**:
- Enable the shared state flag that gates push automations
- Manually trigger the push automation once
- Check for disabled guard automations that should auto-enable on HA boot

**Section sources**
- [troubleshooting.md:13-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L21)
- [troubleshooting.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L31)
- [troubleshooting.md:73-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L81)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)
- [troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)

## Expected Outcomes and Next Steps

### Basic Users
After completing the setup, you should have:
- A functioning Tab5 displaying your Home Assistant dashboard
- Working touch controls for lights, climate, and media
- Real-time weather information and forecasts
- Ability to control smart home devices from the tablet

Next steps for basic users:
- Customize entity mappings in user_entities.yaml
- Explore different screens and features
- Set up automations for your specific needs

### Advanced Users
For customization and advanced features:
- Modify LVGL components in ui_components/ directory
- Extend functionality with custom C++ code in tab5_custom.cpp
- Integrate additional sensors and devices
- Customize the voice assistant pipeline
- Implement custom games and applications

Advanced next steps:
- Study the architecture documentation for deep customization
- Experiment with different weather integrations
- Build custom automations for your specific use case
- Contribute to the project by sharing improvements

### Performance Considerations
- The device uses near-zero CPU when idle (push-only architecture)
- PSRAM enables smooth 60 FPS rendering of the LVGL interface
- Audio streaming shares bandwidth with data pushes, so traffic is paced
- Offline resilience keeps the device functional even without Home Assistant

**Section sources**
- [README.md:151-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L151-L158)
- [hardware.md:17-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L17-L23)