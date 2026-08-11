# 🚜 Worx ROS 2 Autonomous Mower - Project Wiki

Welcome to the official wiki for the **Worx ROS 2 Autonomous Mower** project. This documentation covers the architecture, hardware, current status, roadmap, and codebase for converting a Worx Landroid into an autonomous ROS 2-based robot.

---

## 📋 Table of Contents
1. [Project Overview & Architecture](#1-project-overview--architecture)
2. [Hardware & Components (BOM)](#2-hardware--components-bill-of-materials)
3. [Project Roadmap](#3-project-roadmap)
4. [System Diagrams](#4-system-diagrams)
5. [Current Status (What is Working)](#5-current-status-what-is-working)
6. [Pending Tasks (To-Do)](#6-pending-tasks-to-do)
7. [Installation & Wiring Guide](#7-installation--wiring-guide)
8. [CI/CD & Automated Deployment](#8-cicd--automated-deployment)
9. [Codebase & File Structure](#9-codebase--file-structure)

---

## 1. Project Overview & Architecture
This project involves converting a Worx Landroid robotic lawnmower into a fully autonomous, AI-driven robot. The original proprietary control board has been bypassed, and the robot is now driven by an advanced ROS 2 (Humble/Jazzy) network running 100% containerized via Docker.

**Key Technologies:**
* **RTK-GPS:** Ensures millimeter-precise navigation via Nav2.
* **VESC Motor Control:** Drives the propulsion via CAN-bus.
* **ToF (Time-of-Flight) Sensors:** Handles near-field obstacle avoidance.
* **AI Vision (YOLO26):** A USB webcam paired with a YOLO26 AI model provides real-time emergency stops (E-stop). The model recognizes hazards like humans and pets (e.g., the dog or the outdoor cats) and halts the machine instantly.

### 1.1 Hardware Stack
* **Main Brain:** Raspberry Pi 4/5 or Intel N100 Mini PC running Ubuntu Server 24.04 LTS.
* **Microcontroller (The Arms):** ESP32 Development Board (handles hardware I/O and translates ROS 2 commands to CAN-bus).
* **Motor Control:** 2x VESC controllers (networked via CAN-bus using a 3.3V SN65HVD230 Transceiver).
* **Vision / AI Safety:** Standard USB Webcam.
* **Near-Field Sensors:** VL53L5X (8x8 3D) ToF sensors via a TCA9548A I2C Multiplexer.
* **Physical Safety:** The original Worx bumper switch mapped to a GPIO ground interrupt on the ESP32.

---

## 2. Hardware & Components (Bill of Materials)

Here is the complete overview of all components, controllers, and wiring used for the mower and the RTK base station.

*(PARTS LIST IS NOT FINAL!)*

| Category | Component / Model | Qty | Purpose in Project | Link |
| :--- | :--- | :---: | :---: | :--- |
| **GNSS / RTK** | Quectel LC29H(BS) | 1 | Fixed base station module (generates RTCM3). | [Link](https://www.aliexpress.com/item/1005009996916880.html) |
| **GNSS / RTK** | Quectel LC29H(DA) | 1 | Mounted in the rover for cm-precise positioning. | [Link](https://www.aliexpress.com/item/1005009996916880.html) |
| **GNSS / RTK** | Harxon Helix HX-103B | 2 | L1/L5 Dual-Band antennas (1x Base, 1x Rover). | [Link](https://www.aliexpress.com/item/1005011805699218.html) |
| **Communication** | EBYTE E32-900T20D-V8 | 2 | LoRa Transceiver (868/915 MHz transparent UART link). | [Link](https://www.aliexpress.com/item/1005001781777362.html) |
| **Motor Control** | Autoro Single ESC V6.7 BLDC FOC | 1 | Controls the mower motor. | [Link](https://www.aliexpress.com/item/1005012438738094.html) |
| **Motor Control** | Autoro Dual ESC V6.7 BLDC FOC | 1 | Controls the wheels motors. | [Link](https://www.aliexpress.com/item/1005010188792018.html) |
| **Power & Logic** | PLR Mini560 / Pro | 2 | Steps down battery voltage (18-28V) to clean 5V/3.3V. | [Link](https://www.aliexpress.com/item/1005005986412127.html) |
| **Power & Logic** | 230V to 5V USB Power Supply | 1 | Permanent power supply for the indoor base station. | - |
| **Power** | YOUME 5200mAh LiPo 6S 22.2V XT60 | 1 | Main battery power for the robot. | [Link](https://www.aliexpress.com/item/1005009973865436.html) |
| **Power & Logic** | Daly Smart BMS 60A | 1 | Battery Management System for safe charging/discharging. | [Link](https://www.aliexpress.com/item/1005010106629071.html) |
| **Safety** | 40A Car Relay + Blade Fuse Holder | 1 | Hardware E-Stop (cuts main power when Worx shield is hit). | - |
| **Cables & Plugs** | XT60 + 12-14 AWG Silicone Wire | 1 | High-current power distribution from battery to motors. | - |
| **Cables & Plugs** | Dupont / JST Wires (24-26 AWG) | 1 | Signal lines and data connections (UART, TX/RX, I2C). | - |
| **Enclosure** | IP65/IP67 Plastic Junction Box | 1 | Waterproof housing for the outdoor base station electronics. | - |
| **Navigation** | Raspberry Pi Camera Module 3 12 MP | 1 | Camera module used for visual navigation/obstacle detection. | [Link](https://www.aliexpress.com/item/1005007870760347.html) |
| **Navigation** | VL53L5X V2 ToF Laser (8x8) | 2 | Time-of-Flight sensors for short-range obstacle avoidance. | [Link](https://www.aliexpress.com/item/1005006864257651.html) |
| **Navigation** | BNO085 IMU | 1 | 9-axis motion sensor for accurate heading and odometry. | [Link](https://www.aliexpress.com/item/1005008036466921.html) |
| **Logic** | ESP32 Microcontroller | 2 | Low-level hardware controller (VESC communication & sensors). | [Link](https://www.aliexpress.com/item/1005009127564554.html) |
| **Logic** | SN65HVD230 CAN Communication Module | 3 | ESP TWAI Can bus converter. | [Link](https://www.aliexpress.com/item/1005009260778505.html) |
| **Logic** | Raspberry Pi 4B | 1 | The central brain running ROS 2 and Nav2. | - |
| **Logic** | TCA9548A | 1 | Multiplexer for I2C sensors. | [Link](https://www.aliexpress.com/item/1005008790013244.html) |
| **Tools / Test** | CP2102 USB-to-UART Adapter | 1 | Used for initial PC configuration of GPS and LoRa modules. | [Link](https://www.aliexpress.com/item/1005008880984585.html) |

---

## 3. Project Roadmap

For now to keep things manageable, I have divided the build into logical phases:

### Phase 1: Teardown & Power Routing
- [ ] Strip the Worx M600 of its original mainboard.
- [ ] Map out the original wiring (motors, Hall sensors).
- [ ] Install the 6S BMS and route power safely through fuses.
- [ ] Install Mini560 Pro buck converters for clean 5V to the Pi and GPS.
- [ ] Look at motors to verify hall sensors.

### Phase 2: RTK-GPS Base Station
- [ ] Configure Quectel LC29H as Base (Survey-in/Fixed mode) via PC.
- [ ] Configure EBYTE LoRa modules (matching baud rate and channel).
- [ ] Direct hardware wiring: Base GPS (TX) -> Base LoRa (RX). No microcontroller needed.

### Phase 3: Rover Low-Level (ESP32)
- [ ] Code PlatformIO on ESP32 to communicate with VESC controllers.
- [ ] Wire the Worx floating shield's Hall sensors directly to the ESP32 for hardware E-stop.
- [ ] Direct hardware wiring: Rover LoRa (TX) -> Rover GPS UART2 (RX).

### Phase 4: Rover High-Level (ROS 2 & Pi 4)
- [x] Code and make docker for pi.
- [ ] Install ROS 2 and configure Nav2 on the Raspberry Pi.
- [ ] Feed RTK-fixed NMEA data from the Quectel GPS to ROS via USB.
- [x] Implement Smac Planner to allow for reversing (Y-turns in sharp corners).

### Phase 5: Field Testing & Tuning
- [ ] Record the first geofence polygon using a controller.
- [ ] Test the physical collision detection (floating shield vs. objects).
- [ ] Fine-tune the 90-degree corner navigation.
- [ ] Reverse or try from another way (to prevent dig in addon to step above).

### Phase 6: Advanced Vision & AI (Stop & Think)
*Instead of running resource-heavy live video AI, I am prioritizing safety through a "Stop and Think" architecture. The Pi 4B is perfectly capable of running AI models on its CPU if it is allowed to take its time.*

- [ ] Create a custom ROS 2 node that listens to the VL53L5X ToF sensors.
- [ ] Implement "Pause Routing": When ToF and video detects an anomaly if it takes too long processing, halts the mower completely to prevent accidents.
- [ ] Continuos 1-2fps camera to stream.
- [ ] Run lightweight object detection (e.g., YOLOv26-Nano) directly on the Pi 4B CPU.
- [ ] Dynamic logic: If the AI confirms a hazard (toy/animal), route around it. If it's a false alarm (tall dandelion), resume straight path.
- [ ] Train YOLO26 on dog toys, poo, humans, cats, lawn edge to enhance voidance.

### Extras that did not fit phase 1-6
- [ ] Implement Web view / app view (if possible).

---

## 4. System Diagrams

### 🔌 Power Distribution (Power Bus)
```text
=================================================================================
                            POWER DISTRIBUTION (POWER BUS)
=================================================================================

  [ 6S LiPo Battery (22.2V nominal / 25.2V full) ]
               │
               ▼
      [ Daly 6S BMS (60A) ]
               │
               ▼
      [ 40A Main Fuse ]
               │
      ┌────────┴────────────────────────┬─────────────────────────────────┐
      │ (22.2V Main Bus)                │                                 │
      ▼                                 ▼                                 ▼
 [ Autoro Dual ESC ]          [ Automotive Relay / E-Stop ]     [ Optional 3A-5A Fuse ]
 (Drive Motors L + R)                   │                                 │
                                        ▼                         ┌───────┴───────┐
                              [ Autoro Single ESC ]               ▼               ▼
                              (Mower Motor)               [ Mini560 Pro ]  [ Mini560 Pro ]
                                                           (For Pi 4B)     (Electronics)
                                                                  │               │
                                                                  ▼               ▼
                                                          [ Pi 4B (5V) ]   [ ESP32/Sens ]
```

### 🔀 Data & Signal Flow
```text
=================================================================================
                      DATA & SIGNAL FLOW (ROS 2 & SENSORS)
=================================================================================

 BASE STATION (Stationary in garden/house):
 [ 230V -> 5V ] ──> [ Quectel LC29H (BS) ] ──> [ E32 LoRa Tx ] ──( 868 MHz Radio )──┐
                          │                                                       │
                     (Harxon Ant.)                                                │
                                                                                  │
──────────────────────────────────────────────────────────────────────────────────│
 ROVER / ROBOT:                                                                   │
                     (Harxon Ant.)                                                │
                          │                                                       │
 [ EBYTE E32 LoRa Rx ] ───┴──> [ Quectel LC29H (DA) ]                             │
                                       │                                          │
                                  (USB / NMEA)                                    │
                                       ▼                                          │
 [ Pi Camera IMX219 ] ──(CSI Cable)──> [ Raspberry Pi 4B ] <──────────────────────┘
 [ BNO085 IMU ] ───────(I2C - Pin 3,5)─>   (ROS 2 / Nav2)
 [ 2x VL53L5X ToF ] ───(I2C + XSHUT)──>      │
                                             │ (USB Serial - micro-ROS @ 921600 baud)
                                             ▼
                                    [ ESP32 Drive MCU ]
                                             │
                                       (CAN-bus / TWAI)
                                             │
                                ┌────────────┴────────────┐
                                ▼                         ▼
                       [ Autoro Dual ESC ]       [ Autoro Single ESC ]
                       (Wheels L+R Encoder)       (Mower Telemetry)
```

---

## 5. Current Status (What is Working)
The following phases have been fully developed and implemented in the codebase:

1. **Host OS:** The Ubuntu server is debloated. I2C, SPI, and Docker are configured with the correct hardware-passthrough permissions.
2. **Docker Infrastructure:** The entire ROS 2 environment runs in Docker Compose using `network_mode: "host"`, allowing containers to share topics seamlessly. An automated CI/CD pipeline is set up via GitHub Actions to build ARM64/AMD64 multi-arch containers.
3. **YOLO AI Emergency Stop:** Runs the YOLO26 Nano model. To save CPU cycles on the main brain, it is hardcoded to run at 1 FPS. It automatically triggers the `/e_stop` ROS 2 topic when danger is detected. The Docker image has been heavily optimized (CPU-only PyTorch, headless OpenCV) to reduce size.
4. **ToF Sensor Node:** Reads the I2C multiplexer and compresses the 8x8 (64 zones) 3D distance data down to a flat 1D `LaserScan` signal (8 columns) that Nav2 natively understands.
5. **Micro-ROS ESP32 Logic:** The C++ code (PlatformIO) listens to drive commands (`/cmd_vel`) and E-stops (`/e_stop`). It features a hardware interrupt for the bumper. If either the AI or the bumper reports an error, the VESC motors are instantly forced to 0 RPM. It also includes an "Anti-Lawn-Tearing" filter to prevent zero-radius turns, and dynamic kinematic updates via `/robot_config`.

---

## 6. Pending Tasks (To-Do)
Before the robot is fully operational on the lawn, the following tasks must be completed:

### 6.1 VESC Tool Setup & Calibration (Hardware)
* **Task:** The ESP32 is sending CAN data, but the VESCs need to be calibrated.
* **Action:** Connect the VESCs to a PC via USB (VESC Tool). Run "Motor Detection", set current limits (Amps) to protect the Worx motors from burning out, and activate the CAN-bus receiver. Map VESC ID 1 (Right) and VESC ID 2 (Left) to match the C++ code.

### 6.2 Odometry (Software/ESP32 Loop)
* **Task:** Currently, the system runs in an "Open Loop". Nav2 sends speed commands but doesn't know if the wheels are actually turning.
* **Action:** Update the ESP32 C++ code to request actual RPM data from the VESCs. Convert these RPMs back into movement metrics and publish them to ROS 2 on the `/odom` topic. Nav2 requires this feedback to navigate.

### 6.3 RTK-GPS & Nav2 Core (Software)
* **Task:** In `docker-compose.yml`, the `ros2_nav` service is currently just a placeholder running `tail -f /dev/null`.
* **Action:** Write the `nav2_params.yaml` configuration and set up nodes to receive NMEA data from the RTK-GPS. Define the routing map and "No-Go" zones for the lawn. *Crucial:* Disable "Spin" recovery behaviors and configure the local planner (e.g., Regulated Pure Pursuit) to enforce a minimum forward velocity to prevent turf tearing.

### 6.4 AI Fine-Tuning (Optional)
* **Task:** The model `yolo26n.pt` currently recognizes standard COCO classes (0=Person, 15=Cat, 16=Dog).
* **Action:** To detect custom hazards (like specific garden toys), record a dataset from the mower's perspective, label it via Label Studio, train a new `.pt` model, and deploy it to the robot.

---

## 7. Installation & Wiring Guide

### 7.1 Host Preparation (Main Brain)
Before running the Docker containers, the host machine (Raspberry Pi or Mini PC) needs to be debloated and configured to allow hardware passthrough for I2C and USB devices.

1. Install Ubuntu Server 24.04 LTS on your device.
2. Connect via SSH and download the provisioning script:
   ```bash
   # 1. Clone the repository as a shallow copy (lightweight)
   git clone --depth 1 https://github.com/Ragsie/worx-ros2-mower.git
   cd worx-ros2-mower/system_setup

   # 2. Run the script
   chmod +x host_setup.sh
   ./host_setup.sh
   ```
3. The system will automatically reboot when finished.

### 7.2 Flashing the ESP32 Drive Controller
The ESP32 translates ROS 2 `/cmd_vel` topics into CAN-bus RPM commands for the VESCs, and handles the physical bumper interrupts.

1. Open Visual Studio Code on your PC.
2. Install the PlatformIO extension.
3. Open the `esp32_drive_controller` folder from this repository in VS Code.
4. Connect your ESP32 via USB.
5. Click the Build (✓) button in the bottom PlatformIO toolbar.
6. Once compiled successfully, click the Upload (→) button to flash the firmware.

### 7.3 Hardware Wiring Reference & Pinouts

**ESP32 to VESC (CAN-bus via SN65HVD230 Transceiver 3.3V)**
* `ESP32 3.3V` -> `Transceiver VCC`
* `ESP32 GND` -> `Transceiver GND`
* `ESP32 GPIO 5` -> `Transceiver TX`
* `ESP32 GPIO 4` -> `Transceiver RX`
* `Transceiver CAN H & CAN L` -> `VESC 1` -> `VESC 2` *(Daisy chained)*

**ESP32 to Bumper (Physical E-Stop)**
* `Bumper Switch Pin 1` -> `ESP32 GPIO 15`
* `Bumper Switch Pin 2` -> `ESP32 GND`

**Raspberry Pi to ToF Sensor (TCA9548A Multiplexer)**
* `Pi Pin 1 (3.3V)` -> `MUX VIN`
* `Pi Pin 6 (GND)` -> `MUX GND`
* `Pi Pin 3 (GPIO 2 - SDA)` -> `MUX SDA`
* `Pi Pin 5 (GPIO 3 - SCL)` -> `MUX SCL`

---

## 8. CI/CD & Automated Deployment
The project utilizes a GitHub Actions workflow to automatically cross-compile (via QEMU) multi-architecture Docker images (ARM64 and AMD64). 

When code is pushed to the `main` branch or a release tag is created, GitHub automatically builds the YOLO, ToF, and ROSbridge containers and pushes them directly to Docker Hub. 

The Raspberry Pi runs a simplified `docker-compose.yml` that pulls these pre-built images, eliminating the need to compile heavy C++ or Python packages on the Pi's limited hardware.

---

## 9. Codebase & File Structure

To ensure the code is always up to date (Single Source of Truth), here is an overview of the most important files with direct links to them in the repository:

*(Note: You might need to adjust the `../blob/main/...` links below so they point correctly depending on your Wiki's location relative to the repository)*

### 9.1 Infrastructure & Setup
* **[prepare_host.sh](../blob/main/prepare_host.sh)**
  * *Description:* Run this script once on a fresh Ubuntu 24.04 machine. It debloats the system, enables I2C/SPI hardware, installs Docker, pulls the containers, and sets up Portainer.
* **[docker-compose.yml](../blob/main/docker-compose.yml)**
  * *Description:* Runs on the main brain (Raspberry Pi/Intel). Pulls the pre-built images (YOLO, ToF, ROSbridge, Micro-ROS) and runs them all efficiently via `network_mode: "host"`.

### 9.2 AI & Safety (YOLO)
* **[yolo_safety_node/Dockerfile](../blob/main/yolo_safety_node/Dockerfile)** - This image is uniquely configured to force the CPU version of PyTorch and headless OpenCV, reducing the image size from 35GB down to ~2GB.
* **[yolo_safety_node/yolo_node.py](../blob/main/yolo_safety_node/yolo_node.py)** - Main logic for the AI. Reads the USB camera and intentionally runs at only 1 FPS to save CPU power for Nav2. Triggers E-stop for people, cats, and dogs.

### 9.3 Sensors (ToF)
* **[tof_sensor_node/Dockerfile](../blob/main/tof_sensor_node/Dockerfile)** - Setup for the ToF sensor (includes `i2c-tools` and `smbus2`).
* **[tof_sensor_node/tof_node.py](../blob/main/tof_sensor_node/tof_node.py)** - Node that reads via the I2C multiplexer and compresses the full 64-zone 3D data down to a flat 1D `LaserScan` signal.

### 9.4 Motor Control & Microcontroller (ESP32)
* **[src/main.cpp](../blob/main/src/main.cpp)** - The Micro-ROS node that handles CAN-bus communication (via SN65HVD230) with the VESC controllers and listens to the bumper's physical hardware interrupt.
  * *Code Highlight (Anti-Lawn-Tearing filter):* The code includes logic to prevent the mower from rotating sharply in place and destroying the lawn:
    ```cpp
    // --- ANTI-LAWN-TEARING FILTER ---
    if (abs(linear_x) < 0.05 && abs(angular_z) > 0.0) {
        // If it ABSOLUTELY MUST turn in place, force ultra-slow rotation
        if (angular_z > 0) {
            angular_z = 0.2; 
        } else {
            angular_z = -0.2; 
        }
    }
    ```

### 9.5 CI/CD Pipeline
* **[.github/workflows/docker-build.yml](../blob/main/.github/workflows/docker-build.yml)**
  * *Description:* Our GitHub Actions workflow. Automatically cross-compiles ARM64 and AMD64 Docker images when new code is pushed to `main`, and pushes the finished builds to Docker Hub.