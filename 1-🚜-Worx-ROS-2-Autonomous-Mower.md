## 1. Project Overview & Architecture
This project involves converting a Worx Landroid robotic lawnmower into a fully autonomous, AI-driven robot. The original proprietary control board has been bypassed, and the robot is now driven by an advanced ROS 2 (Humble/Jazzy) network running 100% containerized via Docker.

The robot uses RTK-GPS for navigation (Nav2), VESC motor controllers via CAN-bus for propulsion, and a GXIVISION 3D Stereo USB Camera. The Orange Pi 5 Pro's onboard NPU (Neural Processing Unit) accelerates both YOLO AI object detection and Stereo Depth calculation for real-time obstacle avoidance.

**Key Technologies:**
* **RTK-GPS:** Ensures millimeter-precise navigation via Nav2.
* **VESC Motor Control:** Drives the propulsion via CAN-bus.
* **ToF (Time-of-Flight) Sensors:** Handles near-field obstacle avoidance.
* **AI Vision (YOLO26):** A USB webcam paired with a YOLO26 AI model provides real-time emergency stops (E-stop). The model recognizes hazards like humans and pets (e.g., the dog or the outdoor cats) and halts the machine instantly.

### 1.1 Hardware Stack
*   **Main Brain:** Orange Pi 5 Pro (8GB) running Ubuntu (Rockchip optimized).
*   **Microcontroller (The Arms):** ESP32 Development Board (handles hardware I/O and translates ROS 2 commands to CAN-bus).
*   **Motor Control:** 2x VESC controllers (networked via CAN-bus using a 3.3V SN65HVD230 Transceiver).
*   **Vision & Depth:** GXIVISION 3D Stereo USB Camera Module 720P.
*   **Physical Safety:** The original Worx bumper switch mapped to a GPIO ground interrupt on the ESP32.

---

## 2. Current Status (What is Workingish)
1.  **Host OS:** The Orange Pi Ubuntu server is debloated. Docker is configured with NPU (`/dev/rknn`) and Video (`/dev/video*`) passthrough permissions.
2.  **Docker Infrastructure:** The entire ROS 2 environment runs in Docker Compose using `network_mode: "host"`. An automated CI/CD pipeline is set up via GitHub Actions to build ARM64 containers.
3.  **Stereo Vision & NPU YOLO Node:** A unified Python node that reads side-by-side frames from the stereo camera. It calculates depth mapping (OpenCV StereoSGBM) and runs a `.rknn` converted YOLO model using the Orange Pi's NPU via `rknnlite`. It triggers `/e_stop` if an object is too close or if a dangerous class (pets/humans) is detected.
4.  **Micro-ROS ESP32 Logic:** The C++ code (PlatformIO) listens to drive commands (`/cmd_vel`) and E-stops (`/e_stop`). It features a hardware interrupt for the bumper, an "Anti-Lawn-Tearing" filter, and dynamic kinematic updates via `/robot_config`.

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

### 3.4 AI Fine-Tuning
* **Task:** The model `yolo26n.pt` currently recognizes standard COCO classes (0=Person, 15=Cat, 16=Dog).
* **Action:** To detect custom hazards (like specific garden toys), record a dataset from the mower's perspective, label it via Label Studio, train a new `.pt` model, and deploy it to the robot.

### 3.5 Model Conversion (Crucial Next Step)
*   **Task:** The Orange Pi NPU cannot run native PyTorch (`.pt`) models. 
*   **Action:** Install the `rknn-toolkit2` on a desktop PC (Linux/Windows WSL), convert the trained `yolo26n.pt` model to `yolo26n.rknn`, and place it in the `stereo_vision_node` directory.

## 4. ROSBridge & Control Apps (Web UI)
The `worx-rosbridge` Docker container acts as a WebSocket server (running on port `9090` by default). This allows external applications, smartphones, and web browsers to communicate securely with the ROS 2 network on the mower.

### Supported Apps & Dashboards
To monitor the mower, send manual drive commands (Teleop), you can connect using the following tools:

* **[Foxglove Studio](https://foxglove.dev/) (Highly Recommended):** 
  Available as a desktop app or directly in the browser. It is the ultimate dashboard for ROS 2. You can create a custom layout with a virtual joystick, camera feed, and a 3D view of the Nav2 map. 
  * *Connection:* Add a new "Rosbridge" connection and point it to `ws://<YOUR_PI_IP_ADDRESS>:9090`.

* **ROS Control (Android / iOS):**
  A lightweight mobile app perfect for manual override and joystick control from your phone while standing in the garden.

* **Custom Web Dashboard (roslibjs):**
  If you want to build your own HTML/JavaScript web-app to control the Landroid, you can use the `roslibjs` library to send and receive topics directly to the ROSBridge websocket.
