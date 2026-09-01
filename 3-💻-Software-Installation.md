
This guide walks you through setting up the host computer (Orange Pi / Raspberry Pi / Ubuntu Server) using the automated `host_setup.sh` script, flashing the ESP32 microcontrollers, and choosing between **Cloud Mode** or **Local Training Mode**.

---

## 🚀 Booting Orange Pi 5 Pro from an M.2 SATA SSD

This guide provides a complete, step-by-step process for configuring your Orange Pi 5 Pro to run its operating system from an M.2 SATA SSD.

### ⚠️ Important Hardware Notice for Orange Pi 5 Pro
Unlike some other Orange Pi models, the **Orange Pi 5 Pro does not come with a pre-installed SPI Flash chip by default**. 
This means the board cannot boot entirely from the M.2 slot on its own. **You will always need a MicroSD card (or eMMC module) installed to hold the bootloader (`/boot`).** However, the entire Root File System (the OS, your apps, and your data) will run from the blazing-fast M.2 SATA SSD.

### 🛠️ Prerequisites
*   **Orange Pi 5 Pro** board.
*   **M.2 SATA SSD** (Ensure it is a SATA drive. The M-Key slot supports both NVMe and SATA, but this guide focuses on SATA).
*   **MicroSD Card** (8GB or larger) for the bootloader.
*   **Power Supply** (5V/5A USB-C is highly recommended).
*   Your preferred OS Image (e.g., [Armbian](https://www.armbian.com/orangepi-5-pro/) or [Joshua Riek's Ubuntu for Rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip)).
*   A PC with [BalenaEtcher](https://balena.io/etcher) or [Rufus](https://rufus.ie/) installed.

---

## 1. Automated Host Setup (`host_setup.sh`)

The `host_setup.sh` script automates debloating, hardware permission configuration (NPU, Video, I2C, Serial), Docker setup, and dynamic networking/storage mounting.

### Installation Steps

1. Log into your host SBC via SSH.
2. Clone your repository:
   ```bash
   git clone [https://github.com/Ragsie/NuroMow-AI.git](https://github.com/Ragsie/NuroMow-AI.git)
   cd NuroMow-AI/system_setup
   ```
3. run host_setup.sh
   ```bash
   chmod +x host_setup.sh
   sudo ./host_setup.sh
   ```
4. The system will automatically reboot when finished.

### 1.1 How to Use Portainer (Docker UI)
The setup script automatically deploys Portainer for container monitoring.

1. Access Web UI: Open a browser and visit https://<ROBOT_IP>:9443

2. First Login: Create an admin password and connect to the local Docker socket.

3. Monitor Services: View real-time logs for stereo_vision, rosbridge, and microros_agent.

---
## 2. Deployment Profiles: Cloud vs. Local Mode


| Feature | Option 1: Cloud Mode | Option 2: Local Mode |
|---|---|---|
| ***Primary Use Case*** | Autonomous operation & OTA updates | Active learning, dataset collection & custom model training|
| ***Updates*** | Automatic background updates via Watchtower from Docker Hub | Manual or custom container deployments |
| ***Image Upload*** | Disabled (UPLOAD_RAW_FRAMES=false) | Uploads uncertain frames (UPLOAD_RAW_FRAMES=true) |
| ***Storage Requirement*** | Standalone (no local server needed) | Network NFS share mounted to your custom server path |
| ***Network Dependency*** | Works completely offline on the law | Connects to home Wi-Fi/NFS share to upload frames |

Setting Up Local Mode
If you select Option 2 (Local Mode), the script prompts for:

1. Server IP / Hostname: (e.g. 192.168.1.100)

2. Server NFS Export Path: (e.g. /mnt/Meta-pool/yolo_training)

3. Upload Subfolder Name: (default: incoming_raw)

The script automatically mounts the NFS share persistently in /etc/fstab and generates a .env file configuring docker-compose.yaml.

## 3. Flashing the ESP32 Drive Controller
The ESP32 translates ROS 2 `/cmd_vel` topics into CAN-bus RPM commands for the VESCs, and handles the physical bumper interrupts.

1. Open Visual Studio Code on your PC.
2. Install the PlatformIO extension.
3. Open the `esp32_drive_controller` folder from this repository in VS Code.
4. Connect your ESP32 via USB.
5. Click the **Build (✓)** button in the bottom PlatformIO toolbar.
6. Once compiled successfully, click the **Upload (→)** button to flash the firmware.

---

### Verifying the Connection
If the connection is successful, you will see a log entry in Portainer under the `rosbridge` container stating: `Client connected. 1 clients total.` You can then subscribe to `/tof_scan` or publish to `/cmd_vel` instantly.