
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

### 📝 Step-by-Step Instructions

**Step 1:** Flash the OS to your MicroSD Card
1. Download your preferred OS image for the Orange Pi 5 Pro.
2. Insert your MicroSD card into your PC.
3. Open BalenaEtcher or Rufus, select the downloaded `.img` or `.img.xz` file, select your MicroSD card, and click **Flash!**
4. Once the flash and validation are finished, safely eject the MicroSD card.

**Step 2:** Initial Boot and Hardware Setup
1. Insert the newly flashed MicroSD card into your Orange Pi 5 Pro.
2. Install your M.2 SATA SSD into the **M.2 M-Key slot** on the bottom of the board and secure it with the mounting screw.
3. Connect your network cable (optional), monitor, and keyboard.
4. Plug in the power supply to boot up.
5. Complete the initial OS setup (create a username, set a password, and connect to Wi-Fi if needed).

**Step 3:** Verify the M.2 SATA SSD is Detected
Open a terminal and list your block devices to ensure the system recognizes your SATA SSD:
```bash
lsblk
```
*You should see your MicroSD card (usually named `mmcblk0`) and your M.2 SATA drive (usually named `sda` or `sdb`). Take note of the SATA drive's name.*

> **Troubleshooting Note:** If your SATA drive doesn't show up in `lsblk` on certain Orange Pi OS/Ubuntu builds, you might need to enable the SATA device tree overlay. You can typically do this by editing `/boot/orangepiEnv.txt` (or `/boot/firmware/orangepiEnv.txt`), adding `overlays=ssd-sata`, and rebooting. In Armbian, you can enable `rk3588-ssd-sata` via `sudo armbian-config` under System -> Hardware.
 
**Step 4:** Transfer the Root File System to the SSD
The easiest and most reliable way to migrate your OS is by using the built-in configuration tools available in most Rockchip Linux distributions.

1. In your terminal, launch the installation tool with root privileges:
   ```bash
   sudo armbian-install
   ```
   *(Note: If you are using official Orange Pi OS, use `sudo orangepi-config` instead and navigate to System settings).*
2. Select the option to **Install to/Update bootloader on SATA/NVMe/USB**.
3. When prompted for the boot strategy, select:
   **"Boot from SD - system on SATA, USB or NVMe"**
4. Choose your M.2 SATA SSD (e.g., `/dev/sda`) from the list of available target drives.
5. Select `ext4` as the filesystem format.
6. Confirm the operation. The script will format the SSD and clone your entire OS. This will take a few minutes.

**Step 5:** Reboot and Finalize
Once the script confirms the transfer was successful:
1. Exit the configuration tool.
2. Reboot the system:
   ```bash
   sudo reboot
   ```
> **CRITICAL:** Do NOT remove the MicroSD card! It must remain in the board to jump-start the boot process and hand it off to the SATA SSD.

**Step 6:** Verify the Setup
After the board reboots, open a terminal and run the block list command again:
```bash
lsblk
```
You should now see that the main mount point `/` (the root filesystem) is located on your M.2 SATA drive partition (e.g., `sda1`), and only the boot partition (`/boot` or `/boot/efi`) is mounted from the MicroSD card (`mmcblk0p1`). 

🎉 **Congratulations!** Your Orange Pi 5 Pro is now running its OS from the M.2 SATA SSD, providing significantly faster read/write speeds, better longevity, and improved overall system responsiveness!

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