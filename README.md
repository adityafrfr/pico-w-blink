# Raspberry Pi Pico W LED Blink

A simple "Hello World" project for the Raspberry Pi Pico W that blinks the onboard LED and prints messages over USB Serial.

---

## 📖 Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Building and Flashing](#building-and-flashing)
- [Serial Monitor](#serial-monitor)
- [Troubleshooting](#troubleshooting)
- [Customization](#customization)

---

## Overview

This project demonstrates:
- Controlling the Pico W's onboard LED
- USB Serial communication
- PlatformIO build system with Arduino framework

### What It Does

1. Initializes the LED pin and Serial communication
2. Enters an infinite loop:
   - Turn LED **ON**
   - Print "Hello from Pico W!" to Serial
   - Wait 500ms
   - Turn LED **OFF**
   - Wait 500ms
   - Repeat

---

## Hardware Requirements

| Item | Notes |
|------|-------|
| Raspberry Pi **Pico W** | Must be the "W" variant (has WiFi chip with LED) |
| USB Micro-B cable | For programming and serial communication |

> **Important**: The regular Pico (non-W) has the LED on GPIO 25. The Pico W has the LED connected to the CYW43 WiFi chip, which the Arduino framework handles transparently via `LED_BUILTIN`.

---

## Software Requirements

- **PlatformIO** (CLI or VSCode extension)
- **Linux** (tested), macOS, or Windows

### Installing PlatformIO

```bash
# Via pip
pip install platformio

# Or use the VSCode extension: "PlatformIO IDE"
```

### Linux: USB Permissions

```bash
# Add udev rules for Pico
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/master/scripts/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules

# Reload udev
sudo udevadm control --reload-rules && sudo udevadm trigger

# Add yourself to dialout group (for serial access)
sudo usermod -a -G dialout $USER
# Log out and back in for group change to take effect
```

---

## Project Structure

```
├── platformio.ini      # Build configuration
├── README.md           # This file
└── src/
    └── main.cpp        # Main application code
```

### platformio.ini

```ini
[env:picow]
platform = https://github.com/maxgerhardt/platform-raspberrypi.git
board = rpipicow
framework = arduino

build_flags = 
    -DPIO_FRAMEWORK_ARDUINO_ENABLE_CDC   ; Enable USB Serial
    -DUSBCON                             ; USB support
    
monitor_speed = 115200
```

**Key settings:**
- `platform`: Uses maxgerhardt's RP2040 platform (better Pico W support than official)
- `board`: `rpipicow` for Pico W
- `framework`: Arduino (simplifies LED and Serial handling)
- `build_flags`: Enables USB CDC for Serial over USB

### src/main.cpp

```cpp
#include <Arduino.h>

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);  // Initialize LED pin
    Serial.begin(115200);          // Initialize USB Serial
}

void loop() {
    digitalWrite(LED_BUILTIN, HIGH);  // LED on
    Serial.println("Hello from Pico W!");
    delay(500);
    
    digitalWrite(LED_BUILTIN, LOW);   // LED off
    delay(500);
}
```

---

## How It Works

### The Pico W LED

The Pico W's LED is **not** directly connected to an RP2040 GPIO pin. Instead, it's connected to the **CYW43439 WiFi chip**:

```
RP2040 ──SPI/PIO──► CYW43439 ──► LED
```

The Arduino framework abstracts this complexity. When you write:
```cpp
pinMode(LED_BUILTIN, OUTPUT);
digitalWrite(LED_BUILTIN, HIGH);
```

Internally, the framework:
1. Initializes the CYW43 driver
2. Sends commands to the WiFi chip to toggle its GPIO

`LED_BUILTIN` is defined as `64` for Pico W (a virtual pin number that the framework interprets specially).

### USB Serial

The Pico's USB port can act as a **CDC (Communications Device Class)** serial port. The build flags enable this:
- `-DPIO_FRAMEWORK_ARDUINO_ENABLE_CDC`: Enables CDC support
- `-DUSBCON`: General USB support

When the Pico runs, it appears as `/dev/ttyACM0` (Linux) or a COM port (Windows).

---

## Building and Flashing

### First Time Setup

```bash
cd /path/to/project
pio run                    # Downloads toolchains and builds
```

First build takes ~2 minutes (downloads ~300MB of toolchains).

### Build Only

```bash
pio run
```

Output:
```
RAM:   [===       ]  26.8% (used 70260 bytes from 262144 bytes)
Flash: [==        ]  15.3% (used 320568 bytes from 2093056 bytes)
======================== [SUCCESS] ========================
```

### Flash to Pico W

**Method 1: BOOTSEL Mode (First time or recovery)**
1. Unplug the Pico
2. Hold the **BOOTSEL** button
3. Plug in USB while holding BOOTSEL
4. Release BOOTSEL (Pico appears as USB drive)
5. Run: `pio run -t upload`

**Method 2: Automatic (After first flash)**
```bash
pio run -t upload
```
PlatformIO triggers a reboot into BOOTSEL mode automatically via the serial port.

---

## Serial Monitor

### Using PlatformIO

```bash
pio device monitor
```

Press `Ctrl+C` to exit.

### Using cat (Linux)

```bash
cat /dev/ttyACM0
```

### Expected Output

```
Hello from Pico W!
Hello from Pico W!
Hello from Pico W!
...
```

---

## Troubleshooting

### LED not blinking

| Symptom | Solution |
|---------|----------|
| No LED at all | Verify you have Pico **W** (not regular Pico) |
| LED stays on/off | Check your code uploaded successfully |
| Build failed | Run `pio run -t clean` and rebuild |

### Serial not working

| Symptom | Solution |
|---------|----------|
| `/dev/ttyACM0` not found | Wait ~3 seconds after boot for USB enumeration |
| Permission denied | Add yourself to `dialout` group (see above) |
| No output | Check `build_flags` include `-DPIO_FRAMEWORK_ARDUINO_ENABLE_CDC` |

### Upload fails

| Symptom | Solution |
|---------|----------|
| "No device found" | Put Pico in BOOTSEL mode manually |
| "Access denied" | Run `sudo pio run -t upload` or fix udev rules |

---

## Customization

### Change Blink Speed

Modify the `delay()` values in `main.cpp`:
```cpp
delay(1000);  // 1 second instead of 500ms
```

### Add More Serial Output

```cpp
void loop() {
    static int count = 0;
    count++;
    
    digitalWrite(LED_BUILTIN, HIGH);
    Serial.printf("Blink #%d\n", count);
    delay(500);
    
    digitalWrite(LED_BUILTIN, LOW);
    delay(500);
}
```

### Use WiFi

The Pico W has WiFi! Add to your code:
```cpp
#include <WiFi.h>

void setup() {
    WiFi.begin("YourSSID", "YourPassword");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
    }
    Serial.println(WiFi.localIP());
}
```

---

## License

Public domain. Do whatever you want with this code.
