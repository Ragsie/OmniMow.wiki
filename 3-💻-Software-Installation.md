
This guide walks you through setting up the host computer (Orange Pi / Raspberry Pi / Ubuntu Server) using the automated `host_setup.sh` script, flashing the ESP32 microcontrollers, and choosing between **Cloud Mode** or **Local Training Mode**.

---

## 1. Automated Host Setup (`host_setup.sh`)

The `host_setup.sh` script automates debloating, hardware permission configuration (NPU, Video, I2C, Serial), Docker setup, and dynamic networking/storage mounting.

### Installation Steps

1. Log into your host SBC via SSH.
2. Clone your repository:
   ```bash
   git clone [https://github.com/Ragsie/OpenMow-AI.git](https://github.com/Ragsie/OpenMow-AI.git)
   cd OpenMow-AI/system_setup
   ```
3. run host_setup.sh
   ```bash
   chmod +x host_setup.sh
   sudo ./host_setup.sh
   ```

2. The system will automatically reboot when finished.

### 1.1 How to Use Portainer (Docker UI)
The `host_setup.sh` script automatically installs Portainer, giving you a powerful graphical web interface to manage your mower's Docker containers instead of using the command line.

1. **Access the Web UI:** Open a web browser on your PC or phone and go to `https://<YOUR_PI_IP_ADDRESS>:9443` (Note: You must use `https://`).
2. **First Login:** You will be prompted to create an admin username and password.
3. **Connect to Local Environment:** Click on "Get Started" and select your local Docker environment.
4. **Manage Containers:** Navigate to the "Containers" tab. From here, you can easily:
   * **Start/Stop:** Reboot the AI or ToF sensors individually without restarting the whole mower.
   * **View Logs:** Click the "Document" icon next to `yolo_safety` to see real-time AI detections, or check Nav2 for routing errors.
   * **Access Console:** Click the ">_" icon to open a terminal directly inside a running container.

---

## 3. Flashing the ESP32 Drive Controller
The ESP32 translates ROS 2 `/cmd_vel` topics into CAN-bus RPM commands for the VESCs, and handles the physical bumper interrupts.

1. Open Visual Studio Code on your PC.
2. Install the PlatformIO extension.
3. Open the `esp32_drive_controller` folder from this repository in VS Code.
4. Connect your ESP32 via USB.
5. Click the **Build (✓)** button in the bottom PlatformIO toolbar.
6. Once compiled successfully, click the **Upload (→)** button to flash the firmware.

---

## 4. ROSBridge & Control Apps (Web UI)
The `worx-rosbridge` Docker container acts as a WebSocket server (running on port `9090` by default). This allows external applications, smartphones, and web browsers to communicate securely with the ROS 2 network on the mower.

### Supported Apps & Dashboards
To monitor the mower, view the ToF sensor data, or send manual drive commands (Teleop), you can connect using the following tools:

* **[Foxglove Studio](https://foxglove.dev/) (Highly Recommended):** 
  Available as a desktop app or directly in the browser. It is the ultimate dashboard for ROS 2. You can create a custom layout with a virtual joystick, camera feed, and a 3D view of the Nav2 map and ToF laser scans. 
  * *Connection:* Add a new "Rosbridge" connection and point it to `ws://<YOUR_PI_IP_ADDRESS>:9090`.

* **ROS Control (Android / iOS):**
  A lightweight mobile app perfect for manual override and joystick control from your phone while standing in the garden.

* **Custom Web Dashboard (roslibjs):**
  If you want to build your own HTML/JavaScript web-app to control the Landroid, you can use the `roslibjs` library to send and receive topics directly to the ROSBridge websocket.

### Verifying the Connection
If the connection is successful, you will see a log entry in Portainer under the `rosbridge` container stating: `Client connected. 1 clients total.` You can then subscribe to `/tof_scan` or publish to `/cmd_vel` instantly.