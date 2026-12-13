# Project 2 - IoT-Based Smart Parking Space Rental System

BCA152 Microcontrollers — Project No. 2

## Overview

An educational single-bay smart parking prototype built on **ESP-IDF** and **FreeRTOS** via PlatformIO. The system monitors parking bay occupancy using an ultrasonic sensor, controls a miniature servo-actuated barrier, guides users via an SSD1306 OLED display and common-cathode RGB LED, and releases an occupied bay only after a session-bound sandbox payment is cryptographically verified.

### End-to-End Rental Workflow
1. **Available:** The bay is vacant (`GREEN` LED) and the barrier remains closed until a valid push-button entry request is pressed.
2. **Entry & Occupancy:** The barrier opens (`CYAN` LED), the simulated vehicle enters, and stable ultrasonic measurements confirm occupancy before closing the barrier (`YELLOW` LED).
3. **Checkout & Payment:** The OLED displays a unique session reference and scannable checkout QR code (`BLUE` LED). The barrier stays locked while unpaid or offline.
4. **Verified Release:** Once the backend verifier confirms a valid, single-use sandbox payment matching the active session, the barrier opens for exit (`MAGENTA` LED) and returns to the available state after confirmed vehicle departure.

> **Disclaimer:** This is a tabletop educational prototype using sandbox test payments. It is not a certified vehicle barrier or production payment terminal.

## Hardware & Pin Mapping (ESP32)

| Component | Signal | ESP32 Pin | Notes |
| :--- | :--- | :--- | :--- |
| HC-SR04 Ultrasonic | `VCC` | `5V` (`VIN`) | Sensor supply rail |
| HC-SR04 Ultrasonic | `GND` | `GND` | Common ground |
| HC-SR04 Ultrasonic | `TRIG` | `GPIO5` | $10\,\mu\text{s}$ trigger pulse ($3.3\,\text{V}$ logic) |
| HC-SR04 Ultrasonic | `ECHO` | `GPIO18` | Stepped down from $5\,\text{V}$ to $3.3\,\text{V}$ via resistive divider ($1\,\text{k}\Omega / 2\,\text{k}\Omega$) |
| SG90/MG90S Servo | `VCC` | External `5V` | Dedicated $5\,\text{V}$ supply (do not power from ESP32 `3V3`) |
| SG90/MG90S Servo | `GND` | `GND` | Shared common ground with ESP32 |
| SG90/MG90S Servo | `PWM` | `GPIO13` | LEDC $50\,\text{Hz}$ PWM barrier control |
| Push Button | `PIN 1` | `GPIO14` | Entry request input (`INPUT_PULLUP`, $50\,\text{ms}$ debounce) |
| Push Button | `PIN 2` | `GND` | Active-low closure to common ground |
| Common-Cathode RGB LED | `R` / `G` / `B` | `GPIO25` / `GPIO26` / `GPIO27` | Current-limited via individual $220\,\Omega$ resistors |
| Common-Cathode RGB LED | `CATHODE` | `GND` | Common ground |
| SSD1306 OLED ($128\times64$) | `VCC` | `3V3` | Display power |
| SSD1306 OLED ($128\times64$) | `GND` | `GND` | Common ground |
| SSD1306 OLED ($128\times64$) | `SDA` | `GPIO21` | $\text{I}^2\text{C}$ data |
| SSD1306 OLED ($128\times64$) | `SCL` | `GPIO22` | $\text{I}^2\text{C}$ clock |

The firmware initializes the SSD1306 OLED at $\text{I}^2\text{C}$ address `0x3C`. Strapping pins (`GPIO0`, `GPIO2`, `GPIO12`, `GPIO15`) are avoided for critical peripherals.

## State Machine & Indicator Mapping

| State | Barrier | RGB LED | SSD1306 OLED Display | Trigger to Next State |
| :--- | :--- | :--- | :--- | :--- |
| `AVAILABLE` | Closed | Green | `BAY AVAILABLE` + Entry prompt | Valid debounced button press |
| `ENTRY_OPEN` | Open | Cyan | `PROCEED TO BAY` | Stable ultrasonic presence ($< 12\,\text{cm}$) |
| `OCCUPIED_UNPAID` | Closed | Yellow | `BAY OCCUPIED` + Generating session | Backend creates unique session ID |
| `PAYMENT_PENDING` | Closed | Blue | Scannable checkout QR + Session ID | TLS-verified sandbox payment authorization |
| `EXIT_AUTHORIZED` | Opening | Magenta | `PAYMENT VERIFIED` | Servo reaches open duty cycle |
| `EXIT_OPEN` | Open | Magenta | `EXIT OPEN - CLEAR BAY` | Stable ultrasonic clearance ($> 18\,\text{cm}$) |
| `FAULT` | Closed (Safe) | Red | Fault code + recovery status | Sensor/network recovery or reset |

## FreeRTOS Task Architecture

| Task | Priority | Stack | Role |
| :--- | :--- | :--- | :--- |
| `ctrl_fsm` | 5 | 4096 B | Sole owner of the gate state machine and servo PWM commands |
| `sensing` | 4 | 3072 B | Periodic ultrasonic time-of-flight sampling ($100\,\text{ms}$) and button debounce |
| `ui_oled` | 3 | 4096 B | Updates SSD1306 status/checkout QR code and RGB LED indicators |
| `pay_net` | 2 | 6144 B | Verifies session-bound sandbox payment authorization over TLS |

## Payment Verification & Security Boundary

* **Backend Verifier:** Validates PayPal Sandbox webhook/order status (`COMPLETED`), merchant ID, expected currency/amount, and single-use session reference before signing an authorization token.
* **ESP32 Checks:** Verifies TLS server identity, matches the returned `session_id` against the active parking session, rejects expired/replayed/unverified responses, and keeps the barrier locked during Wi-Fi or server outages.

## Build Requirements

* Visual Studio Code + PlatformIO IDE (`platform = espressif32`, `framework = espidf`)
* Board: `esp32dev` (update to your exact board ID and revision if using ESP32-S3 or another variant)
* Third-party native components: `espressif/qrcode` (Apache-2.0), native ESP-IDF SSD1306 $\text{I}^2\text{C}$ driver (MIT)

## Configuration Procedure

1. Create `include/secrets.h` from `include/secrets.h.example`.
2. Enter your lab Wi-Fi credentials, sandbox verifier endpoint URL, and device signing secret in `include/secrets.h`. Git ignores this file.
3. Recheck `DIST_OCCUPIED_CM`, `DIST_VACANT_CM`, `SERVO_OPEN_DUTY`, and `SERVO_CLOSED_DUTY` in `include/app_config.h` after mounting the ultrasonic sensor and miniature barrier. Calibrate thresholds using at least 30 empty-bay and 30 occupied readings so hysteresis prevents false transitions.

## Build, Flash, and Monitor in VS Code

1. Open the `bca152-smart-parking-esp32` folder in VS Code and connect the ESP32 via USB.
2. Click **PlatformIO: Build** (checkmark icon) or **PlatformIO: Upload** (right-arrow icon) in the bottom VS Code status bar.
3. Open **PlatformIO: Serial Monitor** at `115200` baud. Verify the startup hardware diagnostics log (`TRIG/ECHO`, servo closed position, RGB sweep, OLED status, and free heap) before testing entry and payment states.

## Troubleshooting

* **ESP32 resets when servo moves:** Servo transient current draw is brownouting the $3.3\,\text{V}$ regulator. Move servo `VCC` to an external $5\,\text{V}$ supply and verify common `GND` between the supply and ESP32.
* **Ultrasonic reads `0 cm` or times out:** Check that `TRIG` and `ECHO` are not swapped and verify the $5\,\text{V} \to 3.3\,\text{V}$ resistor divider continuity on `ECHO`.
* **OLED screen stays blank:** Confirm $\text{I}^2\text{C}$ address (`0x3C` vs `0x3D`) and verify `SDA`/`SCL` pull-ups and `3V3` supply.
* **Payment rejected despite QR scan:** Confirm the backend session ID matches the active session displayed on the OLED and that the ESP32 system clock/TLS certificate validation succeeded[cite: 10, 11, 13, 14, 15].