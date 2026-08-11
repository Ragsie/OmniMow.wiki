# 💻 Software Installation

This guide will take you through setting up the software on the main brain (Raspberry Pi/Intel Mini PC) and flashing the microcontroller (ESP32).

## 1. Host Preparation (Main Brain)
Before running the Docker containers, the host machine needs to be debloated and configured to allow hardware passthrough for I2C and USB devices.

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

---

## 2. Flashing the ESP32 Drive Controller
The ESP32 translates ROS 2 `/cmd_vel` topics into CAN-bus RPM commands for the VESCs, and handles the physical bumper interrupts.

1. Open Visual Studio Code on your PC.
2. Install the PlatformIO extension.
3. Open the `esp32_drive_controller` folder from this repository in VS Code.
4. Connect your ESP32 via USB.
5. Click the **Build (✓)** button in the bottom PlatformIO toolbar.
6. Once compiled successfully, click the **Upload (→)** button to flash the firmware.