# IoT-Based Intelligent Fleet Management System

An ESP32-based IoT prototype for monitoring vehicle location, motion, temperature, and wheel-rotation events, with cellular communication intended for remote reporting and alerts.

> **Project paper:** *An IoT-Driven Framework for Intelligent Fleet Management*  
> **Project type:** Academic research / hardware prototype  
> **Institution:** MKSSS Cummins College of Engineering for Women, Nagpur, Maharashtra, India

## Table of contents

- [Overview](#overview)
- [Problem statement](#problem-statement)
- [Objectives](#objectives)
- [System architecture](#system-architecture)
- [Hardware components](#hardware-components)
- [Software and libraries](#software-and-libraries)
- [Proposed pin connections](#proposed-pin-connections)
- [How the system works](#how-the-system-works)
- [Getting started](#getting-started)
- [Testing and current prototype status](#testing-and-current-prototype-status)
- [Safety and implementation notes](#safety-and-implementation-notes)
- [Limitations](#limitations)
- [Future scope](#future-scope)
- [Adding hardware photographs to GitHub](#adding-hardware-photographs-to-github)
- [Project team](#project-team)
- [References](#references)

## Overview

Fleet operators need timely information about vehicle position, movement, operating conditions, and unusual events. Manual monitoring and reactive maintenance can make it difficult to identify problems early or respond quickly to delays and unsafe driving conditions.

This project explores an Internet of Things (IoT) framework that collects data from sensors installed in a vehicle. An **ESP32** acts as the in-vehicle controller. A GPS receiver supplies location information, an accelerometer/gyroscope measures motion, a temperature sensor monitors temperature, and a Hall-effect sensor detects magnetic pulses that can be used to estimate wheel rotation. A SIM800L GSM/GPRS module is included for cellular communication and alert delivery.

The longer-term framework described in the research paper includes cloud ingestion, MQTT messaging, analytics, and a fleet-manager dashboard. These application-layer services are intended extensions and should be treated as implemented only after they have been integrated and tested in this repository.

## Problem statement

Traditional fleet operations can face several challenges:

- Limited visibility of vehicle location and status while vehicles are on the road.
- Difficulty identifying harsh motion events or potentially unsafe driving patterns.
- Limited monitoring of temperature-sensitive cargo.
- Delayed communication of abnormal conditions to fleet operators.
- Maintenance and operational decisions that rely on manual reports rather than continuous data.

The project investigates how low-cost embedded hardware and IoT communication can help address these challenges.

## Objectives

1. Collect vehicle-related data using an ESP32 and connected sensors.
2. Obtain latitude and longitude from a GPS/GNSS receiver.
3. Measure acceleration and angular motion for driving-event analysis.
4. Monitor temperature for applications such as refrigerated or temperature-sensitive transport.
5. Detect magnetic pulses from a rotating wheel or shaft and use pulse counts to estimate rotation.
6. Provide a cellular communication path for remote data transmission and alerts.
7. Establish a foundation for cloud-based monitoring, reporting, and future analytics.

## System architecture

The proposed design is organised into three layers.

### 1. Perception layer — in-vehicle data collection

The ESP32 interfaces with the GPS receiver and sensors. It reads location, motion, temperature, and Hall-effect pulse data.

### 2. Network layer — data communication

The SIM800L can provide SMS and GPRS communication where compatible 2G service is available. The paper also discusses MQTT as a lightweight publish/subscribe protocol for transferring telemetry to cloud services. MQTT/cloud transmission is an integration step, not something established merely by connecting the GSM module.

### 3. Application layer — monitoring and analytics

A future cloud service and dashboard can store telemetry, show vehicle locations, display sensor values, and notify fleet managers about configured events. Predictive-maintenance analytics, route optimisation, and fleet-wide reporting require additional software, suitable data, and validation.

```text
 GPS / GNSS ─────────────┐
 MPU6050 ────────────────┤
 DS18B20 ────────────────┤
 Hall-effect sensor ─────┼──> ESP32 ──> SIM800L GSM/GPRS ──> Remote service
                        │                              (planned cloud / MQTT path)
                        └──────────────────────────────────────────────────────>
                                                       Dashboard / alerts
```

## Hardware components

| Component | Role in the prototype | Notes |
|---|---|---|
| ESP32 DevKit V1 (38-pin) | Main microcontroller; reads sensors and manages serial communication | Includes Wi-Fi and Bluetooth; programmed with Arduino IDE. |
| NEO-6M GPS module with antenna | Provides latitude, longitude, and other GNSS data | Requires a suitable view of the sky for a reliable fix. |
| MPU6050 (GY-521) | 3-axis accelerometer and 3-axis gyroscope | Motion data can support detection of sudden acceleration, braking, tilt, or impact-like events after calibration. |
| DS18B20 temperature sensor/module | Digital temperature measurement | A pull-up resistor on the 1-Wire data line may be required, depending on the module. |
| A3144 Hall-effect sensor module | Detects a nearby magnetic field | With a magnet attached to a rotating part, pulse counts can be used to estimate rotational speed. It does not measure vehicle speed by itself. |
| SIM800L EVB GSM/GPRS module and antenna | Cellular communication, including SMS and GPRS where supported | Requires a suitable SIM and a stable power supply appropriate for the exact EVB revision. |
| LM2596 buck converter | Adjustable DC-DC step-down supply | Used to provide a regulated supply when correctly configured and adequately powered. |
| Breadboard, terminal adapter, jumper wires | Prototyping and interconnections | Verify pin labels and continuity before applying power. |

## Software and libraries

### Development environment

- Arduino IDE 2.x
- ESP32 board package by Espressif Systems
- Board selection used during development: **ESP32 Dev Module**

### Arduino libraries

Install these through **Sketch → Include Library → Manage Libraries** (or install the official ZIP where Library Manager does not show the package):

| Library | Purpose |
|---|---|
| `Adafruit MPU6050` | Read acceleration and gyroscope data from the MPU6050. |
| `Adafruit Unified Sensor` | Sensor abstraction dependency used by Adafruit libraries. |
| `OneWire` | 1-Wire communication for DS18B20. |
| `DallasTemperature` | Read temperature values from DS18B20 sensors. |
| `TinyGPSPlus` | Parse NMEA messages received from the GPS module. |

`Wire` and `HardwareSerial` are provided by the ESP32 Arduino core; they do not need to be installed separately. The Hall sensor can be read with the built-in `digitalRead()` function. The SIM800L can be controlled using AT commands over a hardware serial port; a dedicated GSM library is optional.

## Proposed pin connections

The following is a **suggested consolidated pin plan** for the ESP32 DevKit V1. It keeps the GPS, GSM, and sensor signals on separate pins. The pin assignments must match the constants in the final integrated sketch.

| Module pin | ESP32 connection | Signal / purpose |
|---|---:|---|
| Hall sensor `S` / `OUT` | GPIO 5 | Digital magnetic-event input |
| Hall sensor `+` | 3V3 (if supported by the specific module) | Sensor power |
| Hall sensor `-` | GND | Ground |
| DS18B20 `S` / `DATA` | GPIO 4 | 1-Wire data |
| DS18B20 `+` | 3V3 | Sensor power |
| DS18B20 `-` | GND | Ground |
| MPU6050 `SDA` | GPIO 21 | I²C data |
| MPU6050 `SCL` | GPIO 22 | I²C clock |
| MPU6050 `VCC` | 3V3 | Sensor power |
| MPU6050 `GND` | GND | Ground |
| GPS `TX` | GPIO 16 (ESP32 UART RX) | GPS-to-ESP32 serial data |
| GPS `RX` | GPIO 17 (ESP32 UART TX) | ESP32-to-GPS serial data; optional for receive-only tests |
| GPS `VCC` | Supply supported by the GPS breakout board | Check the board's printed rating/documentation |
| GPS `GND` | GND | Common ground |
| SIM800L `TXD` | GPIO 26 (ESP32 UART RX) | GSM-to-ESP32 serial data |
| SIM800L `RXD` | GPIO 27 (ESP32 UART TX) | ESP32-to-GSM serial data |
| SIM800L `VDD` / power input | Separate regulated supply suitable for the exact EVB revision | Do not assume it can be powered from an ESP32 GPIO or 3V3 pin |
| SIM800L `GND` | Common GND with ESP32 and supply | Required signal reference |

**Important:** This is a consolidated wiring proposal, not proof that every module has been integrated simultaneously. In the individual tests, the Hall sensor and DS18B20 may have used the same GPIO at different times; use the distinct pins in this table when combining them. Check the exact module labels before connecting anything.

## How the system works

1. **Power-up and initialisation:** The ESP32 starts, configures its I²C and UART interfaces, and initialises the connected sensors.
2. **Location acquisition:** The NEO-6M receives satellite signals and outputs serial NMEA data. TinyGPSPlus parses the data to obtain location information when a valid fix is available.
3. **Motion measurement:** The MPU6050 provides acceleration and angular-velocity measurements. Thresholds and calibration can be applied to identify events such as harsh braking or sudden movement.
4. **Temperature measurement:** The ESP32 requests a temperature reading from the DS18B20 over the 1-Wire interface.
5. **Rotation-event detection:** The Hall sensor changes its digital output when a magnet passes nearby. Counting pulses over time, with a known wheel circumference and magnet arrangement, can estimate rotational speed.
6. **Communication:** The ESP32 can send configured messages or telemetry through the SIM800L. SMS and GPRS availability depend on the SIM, network coverage, and the module's supported bands and network technology.
7. **Remote monitoring:** In the proposed full architecture, a remote service stores and analyses incoming telemetry and presents it through a fleet dashboard. This requires the cloud/backend and dashboard components to be implemented separately.

## Getting started

### 1. Install Arduino IDE and ESP32 support

1. Install Arduino IDE from the official Arduino software page: <https://www.arduino.cc/en/software>.
2. In **File → Preferences**, add the Espressif ESP32 package index if it is not already configured:  
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
3. Open **Tools → Board → Boards Manager**, search for **esp32**, and install **esp32 by Espressif Systems**.
4. Select **Tools → Board → ESP32 Arduino → ESP32 Dev Module** (menu wording may vary slightly by IDE version).
5. Connect the ESP32 using a USB data cable and select its COM port under **Tools → Port**. A USB-to-UART driver may be needed depending on the board's USB bridge chip.

### 2. Install the libraries

Install the libraries listed in [Software and libraries](#software-and-libraries). Restart Arduino IDE if a newly installed library is not detected.

### 3. Test each module separately

Before running a combined sketch, test one module at a time:

- ESP32 serial output test.
- Hall sensor digital input test with a magnet.
- MPU6050 I²C connection and motion-reading test.
- DS18B20 temperature-reading test.
- GPS serial-data and satellite-fix test outdoors or near a clear view of the sky.
- SIM800L AT-command and network-registration test with a correctly powered module.

### 4. Combine the modules

After the individual tests pass, wire the modules according to the consolidated pin plan, update the pin constants in the sketch, and test the integrated system in stages. Do not connect every module at once before confirming its supply voltage and pinout.

## Testing and current prototype status

The prototype has been developed through individual module tests. Based on the development work recorded for this project:

- **ESP32:** USB serial communication and sketch upload were demonstrated.
- **A3144 Hall-effect module:** Magnet detection was demonstrated; using it for wheel-speed estimation requires a magnet arrangement and pulse-count calibration.
- **MPU6050:** Sensor readings were demonstrated over I²C.
- **DS18B20:** Temperature readings were demonstrated after resolving a sensor-detection / pull-up wiring issue.
- **NEO-6M GPS:** GPS wiring and software setup were attempted, but a successful location fix and stable integrated operation still need to be confirmed.
- **SIM800L:** The module and antenna are part of the hardware prototype, but power stability, network registration, and SMS/GPRS operation need to be verified before claiming successful communication.
- **Cloud dashboard / MQTT / analytics:** Described in the research framework; implementation and end-to-end testing should be documented here when completed.

Update this section as further tests are completed. In particular, record the test conditions, observed readings, screenshots, and any limitations rather than claiming performance that has not been measured.

## Safety and implementation notes

- **SIM800L power:** Cellular modules can draw short, high-current bursts while transmitting. Use a separate, adequately rated regulated supply for the exact SIM800L EVB revision. Do not power it from an ESP32 GPIO or assume that the ESP32 3V3 output is sufficient. Confirm the EVB's input-voltage rating from its markings or datasheet, measure the supply with a multimeter before connecting it, and connect the supply ground to ESP32 ground.
- **Do not assume every SIM800L board has the same input requirement.** Bare SIM800L modules and EVB/breakout boards can have different power circuitry and input specifications.
- **Logic levels:** ESP32 GPIOs are 3.3 V logic and are not 5 V tolerant. Check UART signal levels on breakout boards; use level shifting where required.
- **GPS antenna:** Attach the correct antenna connector gently. A GPS receiver usually needs an outdoor or clear-sky location for a first fix; indoor reception may be poor.
- **DS18B20 pull-up:** The 1-Wire data line normally needs a pull-up to 3.3 V. Some modules include this component and some do not. Check the board or circuit before adding another resistor.
- **Hall sensor:** Secure the magnet firmly and keep it aligned with the sensor. The output pulse rate depends on the number of magnets and wheel revolutions.
- **Power down before rewiring.** Disconnect USB and external supplies before moving jumper wires. Check VCC and GND carefully to avoid short circuits.
- Test the prototype on a bench first. Do not install it in a moving vehicle or use it as a safety-critical device without electrical, mechanical, and environmental validation.

## Limitations

- GPS accuracy and availability depend on satellite visibility, antenna placement, and environmental conditions.
- GSM/GPRS operation depends on local 2G network availability, SIM activation, signal strength, and adequate peak-current supply.
- MPU6050 motion readings require mounting alignment, calibration, filtering, and event thresholds. A sudden acceleration reading alone does not prove that an accident occurred.
- A Hall sensor detects magnetic events; wheel speed must be calculated from calibrated pulse counts and wheel geometry.
- A temperature sensor measures its local temperature. Its placement and thermal coupling determine whether the reading represents cargo, cabin, or engine temperature.
- Predictive maintenance requires suitable vehicle diagnostics or historical sensor data and validated analytics. It is not achieved by sensor installation alone.
- The research paper discusses OBD-II/CAN-BUS, LoRaWAN, cloud analytics, and route optimisation as architectural options or extensions. They are not listed as tested hardware features of this prototype unless separately implemented.

## Future scope

- Integrate a cloud backend and MQTT broker for telemetry ingestion.
- Develop a web dashboard with live vehicle maps, sensor trends, trip history, and alerts.
- Add local buffering so readings can be stored during network outages and forwarded later.
- Integrate OBD-II/CAN-BUS data for vehicle speed, RPM, fuel-related parameters, and diagnostic trouble codes where supported by the vehicle.
- Apply calibrated event-detection algorithms and machine learning to historical data for driver scoring and predictive maintenance.
- Evaluate newer cellular technologies where 2G coverage is unavailable or being phased out.
- Add authentication, encrypted transport, secure device provisioning, and privacy controls before any production deployment.

## Adding hardware photographs to GitHub

The easiest approach is to create an `assets` folder in the root of your GitHub repository and upload your photographs there.

### Option A — Upload using the GitHub website

1. Open your repository on GitHub.
2. Select **Add file → Create new file**.
3. Name the file `assets/.gitkeep` and commit it. This creates the folder.
4. Open the `assets` folder, select **Add file → Upload files**, and upload your photos.
5. Use simple filenames, for example:
   - `hardware-prototype.jpg` — complete assembled prototype.
   - `components-overview.jpg` — individual components laid out clearly.
   - `esp32-wiring.jpg` — close-up of ESP32 connections.
   - `serial-monitor-output.png` — verified serial readings.
6. Commit the uploaded images.

### Option B — Upload using Git on your computer

Place your photos in a folder named `assets` beside `README.md`, then run these commands in the repository folder:

```bash
mkdir assets
# Copy your project photos into the assets folder first
git add README.md assets/
git commit -m "Add project README and hardware photos"
git push
```

### Display the photographs inside this README

Add Markdown image lines where you want the photos to appear. The paths are relative to the repository root:

```markdown
## Hardware prototype

![Complete fleet management prototype](assets/hardware-prototype.jpg)

## Components used

![Project components](assets/components-overview.jpg)
```

For two or more images, add a separate image line for each one. GitHub renders these images automatically when the file paths and capitalisation match exactly. Use compressed JPG or PNG files so the repository stays reasonably small.

## Project team

- **Nitika Padmakar**
- **Rohini Bhalavi**
- **Sharvari Shahane**
- **Khushi Doye**

**Project guide:** Prof. Gaurav Agrawal  
**Department:** Computer Engineering  
**Institution:** MKSSS Cummins College of Engineering for Women, Nagpur

## References

1. Espressif Systems, *ESP32 Series Datasheet* and ESP32 documentation: <https://www.espressif.com/en/products/socs/esp32>
2. u-blox, *NEO-6 Series Data Sheet*: <https://www.u-blox.com/en/product/neo-6-series>
3. SIMCom, *SIM800 Series* product information and documentation: <https://www.simcom.com/>
4. TinyGPSPlus library by Mikal Hart: <https://github.com/mikalhart/TinyGPSPlus>
5. Adafruit MPU6050 library: <https://github.com/adafruit/Adafruit_MPU6050>
6. OneWire library: <https://github.com/PaulStoffregen/OneWire>
7. DallasTemperature library: <https://github.com/milesburton/Arduino-Temperature-Control-Library>
8. OASIS, *MQTT Version 5.0*: <https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html>
9. IETF, *The Constrained Application Protocol (CoAP), RFC 7252*: <https://datatracker.ietf.org/doc/html/rfc7252>

---

**Note:** This repository describes an academic prototype and a proposed fleet-management framework. Any measured performance improvements, successful cloud deployment, GPS/GSM integration, or production-readiness claims should be added only after they have been experimentally verified.
