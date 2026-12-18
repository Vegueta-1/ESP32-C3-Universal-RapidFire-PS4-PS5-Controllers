<img width="1280" height="720" alt="Rapid Fire Phoenix Rebirth Edition BANNER" src="https://github.com/user-attachments/assets/5b1589b4-544a-4ccb-aaa1-0bab799ee455" />

Project: Free hardware modification (final firmware and guide provided free for the community) for PlayStation 4 and PlayStation 5 controllers

Current Version: V1.2 (Rebirth Edition)

Author: Vegueta1

Platform: ESP32-C3 (Super Mini / Seeed Studio XIAO)

**1. Overview**

RapidFire Phoenix Rebirth Edition V1.2 is a free internal hardware modification for PlayStation 4 and PlayStation 5 controllers that adds advanced rapid-fire functionality, button remapping, tactical assists, macros, and controller-side feature management without requiring external adapters or dongles.

The project uses an ESP32-C3 microcontroller installed inside the controller and interfaces directly with the R2 trigger circuit, allowing highly configurable rapid-fire operation while maintaining compatibility across multiple controller revisions.

Unlike traditional rapid-fire mods, RapidFire Phoenix includes  trigger calibration, a wireless configuration dashboard, configurable sleep management, crash diagnostics, backup and restore capabilities, and multiple tactical gameplay assists.

The firmware has been tested extensively on real PlayStation hardware and is designed to support both casual and competitive players who want a low-cost DIY alternative to commercial controller modification systems.

The project supports a wide range of controller revisions, including the PS4 DualShock 4 (JDM-001 through JDM-055) and PS5 DualSense (BDM-010 through BDM-060).

**2. Key Features**

Rapid-Fire Modes: Continuous (adjustable shots per second) and Burst (adjustable shot count).

Button Remapping: Map tactile buttons to Square, Triangle, Circle, or Cross.

Tactical Assists: Drop Shot, Jump Shot, Auto Reload, and Bunny Hop.

Macro Playback: Up to 6-step button sequences.

Randomized Timing (Jitter): Adds humanization to reduce repetitive firing patterns.

NEW - Controller Button Combos: Enable, disable, and manage features directly from the controller without opening the Web UI.

Web-Based Configuration: The ESP32-C3 creates its own Wi-Fi access point, allowing configuration through a browser on any phone or PC.

Custom Wi-Fi Credentials: Change the access point name and password directly from the Web UI.

Calibration: The firmware learns the exact idle and fully-pressed voltages of your controller's R2 potentiometer.

ADC Rail Offset Adjustment: Fine-tune trigger sleep for difficult hardware revisions.

Configuration Backup & Restore: Save and restore all settings using JSON configuration files.

Diagnostics Export: Export system information for troubleshooting.

Crash Recovery Logging: Breadcrumb logging helps identify unexpected resets.

Low-Memory Monitoring: Firmware warns when system resources become low.

Persistent Settings: Configuration is stored in NVS and survives power cycles.

Wi-Fi Sleep & Deep Sleep Modes: Configurable power-saving modes to extend battery life.

**3. Compatibility**

Supported Controllers

| Console | Controller | Revisions |
|---|---|---|
| PS4 | DualShock 4 | JDM-001 / 011 / 020 / 030 / 040 / 050 / 055 |
| PS5 | DualSense | BDM-010 / 020 / 030 / 040 / 050 / 060 |

Supported ESP32-C3 Boards

· ESP32-C3 Super Mini (budget-friendly option).

<img width="411" height="537" alt="esp32-c3-super-mini" src="https://github.com/user-attachments/assets/5dc80786-d5af-4eed-8933-a7bb4ab44912" />

· Seeed Studio XIAO ESP32-C3. (Compact premium installation option.)

<img width="520" height="640" alt="Seeed-Studio-XIAO-ESP32-C3" src="https://github.com/user-attachments/assets/93179e63-77cd-47e4-8f9d-b5f600200640" />

**4. How It Works (Technical Principle)**

Inside every PS4 DualShock 4 and PS5 DualSense controller, the R2 trigger is not a simple digital on/off switch. It is an analog potentiometer connected to a 3.3 V reference line. The ESP32-C3 reads this signal as an analog voltage, not a digital state.

This approach provides two major advantages:

**1. Universal Compatibility:** It works with any potentiometer value used across all PS4/PS5 controller revisions.

**2. Automatic Calibration:** The calibration routine learns the controller’s exact idle and fully-pressed voltages, ensuring accurate trigger detection regardless of hardware variation.

The ESP32-C3 sits between the controller’s board and the console, intercepting the R2 signal and injecting rapid-fire or remapped inputs as needed.

**5. Hardware & Wiring**

Look at the guide for wiring diagrams! [Rapid Fire Phoenix Rebirth Edition 1.2v Complete Guide.pdf](https://github.com/Vegueta-1/ESP32-C3-Universal-RapidFire-PS4-PS5-Controllers/blob/main/Rapid%20Fire%20Phoenix%20Rebirth%20Edition%201.2v%20Complete%20Guide.pdf)

**GPIO Mapping – ESP32-C3 Super Mini**

| GPIO | Function |
|---|---|
| GPIO0 | R2 Trigger sense (ADC + Output) |
| GPIO1 | Square button output |
| GPIO2 | Triangle button output |
| GPIO3 | Circle button output |
| GPIO4 | X button output |
| GPIO5 | Tactile Switch A (input) |
| GPIO10 | Tactile Switch B (input) |

**GPIO Mapping – Seeed Studio XIAO ESP32-C3**

| GPIO | Function |
|---|---|
| D0 | R2 Trigger (ADC + Output) |
| D1 | Square button test point (Output) |
| D2 | Triangle button test point (Output) |
| D4 | Circle button test point (Output) |
| D5 | X button test point (Output) |
| D3 | Tactile switch A (to GND, input with pull-up) |
| D10 | Tactile switch B (to GND, input with pull-up) |

<img width="3060" height="4080" alt="Easy Remap For PS4 Controller" src="https://github.com/user-attachments/assets/642f7e6d-ccbd-4d2b-876b-0ad99834c2eb" />

<img width="1000" height="1000" alt="Easy Remap For Ps5 Controller" src="https://github.com/user-attachments/assets/126a11ea-6384-4db8-a7c7-9cef34e75832" />

For other boards, follow the pinout from the ESP32-C3 to the “easy remap” flex cable.

**6. Installation & Web UI Setup**

**1. Flash the Firmware**

      Use the web flasher:

      https://vegueta-1.github.io/ESP32-C3-Universal-RapidFire-PS4-PS5-Controllers/web_flasher.html

 https://vegueta-1.github.io/ESP32-C3-Universal-RapidFire-PS4-PS5-Controllers/web_flasher.html
 
> ⚠️ **Flashing safety:** Never connect the ESP32-C3 to a PC while the controller is powered on or the battery is connected. Turn the controller **OFF**, disconnect the controller battery, then connect the ESP32-C3 to the PC and flash. Flashing any other way may damage the controller, the ESP32-C3, or the USB port.

**Direct firmware downloads — pick the bin that matches your board** (Super Mini bin on a XIAO, or the other way, will not work right):

| Board | Firmware | SHA-256 |
|---|---|---|
| ESP32-C3 Super Mini | [Phoenix_Rebirth_V1.2-r29_SUPERMINI.bin](https://github.com/Vegueta-1/ESP32-C3-Universal-RapidFire-PS4-PS5-Controllers/raw/main/Phoenix_Rebirth_V1.2-r29_SUPERMINI.bin) | `2aa257800821d0ceabd1cef0e38d8343f06f076f4c9e52b57d0045b11fef8de2` |
| Seeed Studio XIAO ESP32-C3 | [Phoenix_Rebirth_V1.2-r29_XIAO.bin](https://github.com/Vegueta-1/ESP32-C3-Universal-RapidFire-PS4-PS5-Controllers/raw/main/Phoenix_Rebirth_V1.2-r29_XIAO.bin) | `4e3996868853aa02be38e45fedc3ebeeb38e6c6eea0b8f258a4a0618f8defcfc` |

> V1.2-r29: periodic serial diagnostic output removed for release (development-only). No feature, timing, GPIO, or Web UI changes from r28.

User Guide
See the [Complete User Guide (PDF)](https://github.com/Vegueta-1/ESP32-C3-Universal-RapidFire-PS4-PS5-Controllers/blob/main/Rapid%20Fire%20Phoenix%20Rebirth%20Edition%201.2v%20Complete%20Guide.pdf) in this repository.

**2. Power the ESP32-C3**

      The device will create a Wi-Fi access point.

**3. Connect to the Wi-Fi Network**

SSID: RAPIDFIRE PHOENIX_v1.2

Password: 12345678

**4. Open the Web Interface**

      Navigate to http://192.168.4.1 in a browser. The themed dashboard will load.
<img width="2559" height="1439" alt="Rapid Fire Phoenix Rebirth Edition top UI" src="https://github.com/user-attachments/assets/8396a651-dd8c-4d34-b9c6-b2f6765997b3" />

<img width="2557" height="1435" alt="Rapid Fire Phoenix Rebirth Edition Bottom UI" src="https://github.com/user-attachments/assets/49c277d8-dade-4d97-bbcb-6b610aba7aa5" />

**5. Configure & Calibrate**

      Use the web UI to set rapid-fire modes, remap buttons, adjust jitter, and run the calibration routine.

Online Play Advisory: When playing online, it is recommended to use Jitter at 17% as an additional layer of protection against pattern detection. Refer to the example test in the attached user guide.

NEW - Controller Button Combos (V1.2)

Version 1.2 introduces direct controller button combinations that allow feature control without opening the Web UI.

| Combo | Function |
|---|---|
| Circle + A | Disable All Features |
| Square + A | Toggle Macro |
| X + A | Toggle Continuous Rapid-Fire |
| Triangle + A | Toggle Burst Mode |
| Circle + B | Toggle Drop Shot |
| Square + B | Toggle Auto Reload |
| Triangle + B | Toggle Jump Shot |
| X + B | Toggle Bunny Hop |
| Triangle + A + B | Enter Wi-Fi Sleep |
| X + A + B | Enter Deep Sleep |
| Circle + A + B | Restore Default Wi-Fi Credentials |

**7. Version History (V1.2 Rebirth Edition)**
   
Version 1.2 is a major feature update introducing new tactical assists, controller-side feature management, advanced diagnostics, backup tools, and enhanced power management while maintaining the stable rapid-fire behavior users expect.

New Features

NEW Controller Button Combo System

Bunny Hop Tactical Assist

Configurable Wi-Fi Sleep

Configurable Deep Sleep

Custom Wi-Fi AP Name & Password

ADC Rail Offset Adjustment

Configuration Backup & Restore

Diagnostics Export

Crash Breadcrumb Logging

Low Memory Detection

Improvements

Enhanced configuration management

Improved power-saving behavior

Better system recovery after unexpected resets

Improved diagnostic visibility

More flexible calibration options

What Has NOT Changed

Rapid-Fire timing and responsiveness

Burst-fire operation

Human Behavior (Jitter) system

Trigger calibration methodology

GPIO button assignments

Macro engine functionality

Remap system behavior

**8. Validation & Testing**
   
The firmware has been validated on real hardware across extended testing sessions.

PS5 DualSense (BDM-010) + ESP32-C3 Super Mini
Validated during development and hardware integration testing.

PS4 DualShock 4 (JDM-055) + Seeed Studio XIAO ESP32-C3
Primary daily development platform used throughout development and gameplay testing.

Stress Test Results

Extended rapid-fire testing

35,567 shots fired non-stop with the web UI open and tracking live — no freeze, no crash

Long-duration gameplay sessions

Web UI active during testing

Configuration save/load validation

Macro validation testing

Results

No Guru Meditation errors

No watchdog resets

No WebSocket crashes

No hard crashes observed during testing

Stable operation across supported hardware

Disclaimer

This project is intended for educational and hobbyist electronics purposes. Users assume all responsibility for modifications performed to their controllers. Installation requires soldering and electronics experience. Improper installation may damage hardware.
