# 🚜 Worx ROS 2 Autonomous Mower - Project Wiki

Welcome to the official wiki for the **Worx ROS 2 Autonomous Mower** project. This documentation covers the architecture, hardware, current status, and codebase for converting a Worx Landroid into an autonomous ROS 2-based robot.

---

## 📋 Table of Contents
1. [Project Overview & Architecture](#1-project-overview--architecture)
2. [Current Status (What is Working)](#2-current-status-what-is-working)
3. [Pending Tasks (To-Do)](#3-pending-tasks-to-do)
4. [Hardware Wiring & Pinouts](#4-hardware-wiring-reference--pinouts)
5. [CI/CD & Automated Deployment](#5-cicd--automated-deployment)
6. [Codebase & File Structure](#6-codebase--file-structure)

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

## 2. Current Status (What is Working)
The following phases have been fully developed and implemented in the codebase:

1. **Host OS:** The Ubuntu server is debloated. I2C, SPI, and Docker are configured with the correct hardware-passthrough permissions.
2. **Docker Infrastructure:** The entire ROS 2 environment runs in Docker Compose using `network_mode: "host"`, allowing containers to share topics seamlessly. An automated CI/CD pipeline is set up via GitHub Actions to build ARM64/AMD64 multi-arch containers.
3. **YOLO AI Emergency Stop:** Runs the YOLO26 Nano model. To save CPU cycles on the main brain, it is hardcoded to run at 1 FPS. It automatically triggers the `/e_stop` ROS 2 topic when danger is detected. The Docker image has been heavily optimized (CPU-only PyTorch, headless OpenCV) to reduce size.
4. **ToF Sensor Node:** Reads the I2C multiplexer and compresses the 8x8 (64 zones) 3D distance data down to a flat 1D `LaserScan` signal (8 columns) that Nav2 natively understands.
5. **Micro-ROS ESP32 Logic:** The C++ code (PlatformIO) listens to drive commands (`/cmd_vel`) and E-stops (`/e_stop`). It features a hardware interrupt for the bumper. If either the AI or the bumper reports an error, the VESC motors are instantly forced to 0 RPM. It also includes an "Anti-Lawn-Tearing" filter to prevent zero-radius turns, and dynamic kinematic updates via `/robot_config`.

---

## 3. Pending Tasks (To-Do)
Before the robot is fully operational on the lawn, the following tasks must be completed:

### 3.1 VESC Tool Setup & Calibration (Hardware)
* **Task:** The ESP32 is sending CAN data, but the VESCs need to be calibrated.
* **Action:** Connect the VESCs to a PC via USB (VESC Tool). Run "Motor Detection", set current limits (Amps) to protect the Worx motors from burning out, and activate the CAN-bus receiver. Map VESC ID 1 (Right) and VESC ID 2 (Left) to match the C++ code.

### 3.2 Odometry (Software/ESP32 Loop)
* **Task:** Currently, the system runs in an "Open Loop". Nav2 sends speed commands but doesn't know if the wheels are actually turning.
* **Action:** Update the ESP32 C++ code to request actual RPM data from the VESCs. Convert these RPMs back into movement metrics and publish them to ROS 2 on the `/odom` topic. Nav2 requires this feedback to navigate.

### 3.3 RTK-GPS & Nav2 Core (Software)
* **Task:** In `docker-compose.yml`, the `ros2_nav` service is currently just a placeholder running `tail -f /dev/null`.
* **Action:** Write the `nav2_params.yaml` configuration and set up nodes to receive NMEA data from the RTK-GPS. Define the routing map and "No-Go" zones for the lawn. *Crucial:* Disable "Spin" recovery behaviors and configure the local planner (e.g., Regulated Pure Pursuit) to enforce a minimum forward velocity to prevent turf tearing.

### 3.4 AI Fine-Tuning (Optional)
* **Task:** The model `yolo26n.pt` currently recognizes standard COCO classes (0=Person, 15=Cat, 16=Dog).
* **Action:** To detect custom hazards (like specific garden toys), record a dataset from the mower's perspective, label it via Label Studio, train a new `.pt` model, and deploy it to the robot.

---

## 4. Hardware Wiring Reference & Pinouts

### ESP32 to VESC (CAN-bus via SN65HVD230 Transceiver 3.3V)
* `ESP32 3.3V` -> `Transceiver VCC`
* `ESP32 GND` -> `Transceiver GND`
* `ESP32 GPIO 5` -> `Transceiver TX`
* `ESP32 GPIO 4` -> `Transceiver RX`
* `Transceiver CAN H & CAN L` -> `VESC 1` -> `VESC 2` *(Daisy chained)*

### ESP32 to Bumper (Physical E-Stop)
* `Bumper Switch Pin 1` -> `ESP32 GPIO 15`
* `Bumper Switch Pin 2` -> `ESP32 GND`

### Raspberry Pi to ToF Sensor (TCA9548A Multiplexer)
* `Pi Pin 1 (3.3V)` -> `MUX VIN`
* `Pi Pin 6 (GND)` -> `MUX GND`
* `Pi Pin 3 (GPIO 2 - SDA)` -> `MUX SDA`
* `Pi Pin 5 (GPIO 3 - SCL)` -> `MUX SCL`

---

## 5. CI/CD & Automated Deployment
The project utilizes a GitHub Actions workflow to automatically cross-compile (via QEMU) multi-architecture Docker images (ARM64 and AMD64). 

When code is pushed to the `main` branch or a release tag is created, GitHub automatically builds the YOLO, ToF, and ROSbridge containers and pushes them directly to Docker Hub. 

The Raspberry Pi runs a simplified `docker-compose.yml` that pulls these pre-built images, eliminating the need to compile heavy C++ or Python packages on the Pi's limited hardware.

---

## 6. Codebase & File Structure

To ensure the code is always up to date (Single Source of Truth), here is an overview of the most important files with direct links to them in the repository:

*(Note: You might need to adjust the `../blob/main/...` links below so they point correctly depending on your Wiki's location relative to the repository)*

### 6.1 Infrastructure & Setup
* **[prepare_host.sh](../blob/main/prepare_host.sh)**
  * *Description:* Run this script once on a fresh Ubuntu 24.04 machine. It debloats the system, enables I2C/SPI hardware, installs Docker, pulls the containers, and sets up Portainer.
* **[docker-compose.yml](../blob/main/docker-compose.yml)**
  * *Description:* Runs on the main brain (Raspberry Pi/Intel). Pulls the pre-built images (YOLO, ToF, ROSbridge, Micro-ROS) and runs them all efficiently via `network_mode: "host"`.

### 6.2 AI & Safety (YOLO)
* **[yolo_safety_node/Dockerfile](../blob/main/yolo_safety_node/Dockerfile)** - This image is uniquely configured to force the CPU version of PyTorch and headless OpenCV, reducing the image size from 35GB down to ~2GB.
* **[yolo_safety_node/yolo_node.py](../blob/main/yolo_safety_node/yolo_node.py)** - Main logic for the AI. Reads the USB camera and intentionally runs at only 1 FPS to save CPU power for Nav2. Triggers E-stop for people, cats, and dogs.

### 6.3 Sensors (ToF)
* **[tof_sensor_node/Dockerfile](../blob/main/tof_sensor_node/Dockerfile)** - Setup for the ToF sensor (includes `i2c-tools` and `smbus2`).
* **[tof_sensor_node/tof_node.py](../blob/main/tof_sensor_node/tof_node.py)** - Node that reads via the I2C multiplexer and compresses the full 64-zone 3D data down to a flat 1D `LaserScan` signal.

### 6.4 Motor Control & Microcontroller (ESP32)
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

### 6.5 CI/CD Pipeline
* **[.github/workflows/docker-build.yml](../blob/main/.github/workflows/docker-build.yml)**
  * *Description:* Our GitHub Actions workflow. Automatically cross-compiles ARM64 and AMD64 Docker images when new code is pushed to `main`, and pushes the finished builds to Docker Hub.
