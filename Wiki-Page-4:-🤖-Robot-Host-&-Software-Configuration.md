### 4.1 Radxa Dragon Q6A Host System Setup
The Radxa Dragon Q6A runs Ubuntu 24.04 LTS (Noble Numbat) for ARM64. Install the Docker Engine and Docker Compose using the official Docker repository to enable containerized operations.

```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu   $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 4.2 Persistent USB Device Assignment (udev rules)
To prevent the Linux kernel from randomly swapping the device nodes (e.g., swapping `/dev/ttyUSB0` and `/dev/ttyUSB1` between the ESP32 Drive, ESP32 Cutter, and the Quectel LC29H GPS module on boot), create a static udev configuration:

```bash
sudo nano /etc/udev/rules.d/99-omnimow.rules
```

Write the following rules based on the unique Vendor ID (ID_VENDOR_ID) and Product ID (ID_MODEL_ID) or Serial Numbers of your CP210x/CH340 chips:

```udev
# ESP32 Drive Controller (Matched by unique Serial Number)
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{serial}=="0001_DRIVE", SYMLINK+="ttyUSB_DRIVE", MODE="0666"

# ESP32 Cutter Controller (Matched by unique Serial Number)
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{serial}=="0002_CUTTER", SYMLINK+="ttyUSB_CUTTER", MODE="0666"

# Quectel LC29H RTK-GPS Receiver
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="ttyUSB_GPS", MODE="0666"
```

Apply and reload the rules:
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

This guarantees that the USB devices will always map to `/dev/ttyUSB_DRIVE`, `/dev/ttyUSB_CUTTER`, and `/dev/ttyUSB_GPS` respectively.

### 4.3 NFS Storage Automount (fstab)
To support active learning, raw images flagged with low inference confidence are automatically dumped to a central TrueNAS directory. To make this file transfer robust against network dropouts, configure an NFS mount with automatic recovery:

```bash
sudo mkdir -p /incoming_raw
sudo nano /etc/fstab
```

Append the following line pointing to your TrueNAS pool path (replace `192.168.1.100` with your TrueNAS IP):

```fstab
192.168.1.100:/mnt/Meta-pool/yolo_training/incoming_raw /incoming_raw nfs rw,bg,soft,intr,rsize=8192,wsize=8192,timeo=14,x-systemd.automount 0 0
```

Mount the file system:
```bash
sudo systemctl daemon-reload
sudo mount -a
```

### 4.4 ESP32 micro-ROS Compilation Setup (PlatformIO)
To compile the C++ firmware, the PlatformIO CLI tool is used. Due to micro-ROS's custom build system, caching issues can occur during build adjustments. To compile cleanly, execute a forced clean and build:

```bash
# Navigate to the Drive Controller project directory
cd /workspace/src/esp32_code/Drive_controller

# Force a clean and wipe PlatformIO cache
pio run --target clean
rm -rf .pio/build

# Load environmental variables from omnimow.env and compile
export OMNIMOW_TRACK_WIDTH=0.325
export OMNIMOW_VESC_LEFT_ID=1
export OMNIMOW_VESC_RIGHT_ID=2
pio run

# Flash the firmware over the USB port
pio run --target upload --upload-port /dev/ttyUSB_DRIVE
```

### 4.5 Multi-Container Orchestration (`docker-compose.yml`)
The entire software stack is packaged into lightweight containers and orchestrated via Docker Compose. The `depth_fusion` service is configured to mount the native Qualcomm SNPE SDK directory from the host to utilize hardware NPU acceleration:

```yaml
version: '3.8'

services:
  # 1. Binocular Stereo Depth Vision Module
  stereo_vision:
    image: ghcr.io/ragsie/omnimow/stereo_vision:latest
    container_name: stereo_vision
    restart: unless-stopped
    devices:
      - "/dev/video0:/dev/video0"
      - "/dev/video1:/dev/video1"
    environment:
      - ROS_DOMAIN_ID=15
    volumes:
      - ./config:/app/config

  # 2. Qualcomm NPU-Accelerated Instance Segmentation Node
  depth_fusion:
    image: ghcr.io/ragsie/omnimow/depth_fusion:latest
    container_name: depth_fusion
    restart: unless-stopped
    ipc: host
    environment:
      - ROS_DOMAIN_ID=15
      - SNPE_ROOT=/opt/qcom/snpe
      - LD_LIBRARY_PATH=/opt/qcom/snpe/lib/aarch64-ubuntu-c++-clang:/opt/qcom/snpe/lib:/usr/lib/aarch64-linux-gnu:${LD_LIBRARY_PATH}
      - PYTHONPATH=/opt/qcom/snpe/lib/python:${PYTHONPATH}
    volumes:
      - /opt/qcom/snpe:/opt/qcom/snpe:ro
      - /models:/models:ro
      - /incoming_raw:/incoming_raw
    devices:
      - "/dev/kgsl:/dev/kgsl" # Direct access to Qualcomm Hexagon GPU/NPU hardware acceleration

  # 3. Autonom 2-Stage Docking Controller
  docking_control:
    image: ghcr.io/ragsie/omnimow/docking_control:latest
    container_name: docking_control
    restart: unless-stopped
    environment:
      - ROS_DOMAIN_ID=15
      - OMNIMOW_DOCK_STAGING_X=5.20
      - OMNIMOW_DOCK_STAGING_Y=2.45
      - OMNIMOW_DOCK_STAGING_YAW=1.57
      - OMNIMOW_DOCK_SPEED=0.05
      - OMNIMOW_DOCK_MAX_DISTANCE=2.0

  # 4. App Backend & API Gateway (FastAPI Web Server)
  app_backend:
    image: ghcr.io/ragsie/omnimow/app_backend:latest
    container_name: app_backend
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      - ROS_DOMAIN_ID=15
    volumes:
      - /opt/omnimow/stats.json:/opt/omnimow/stats.json

  # 5. ROSbridge Server WebSocket Gateway
  rosbridge_websocket:
    image: ghcr.io/ragsie/omnimow/rosbridge_websocket:latest
    container_name: rosbridge_websocket
    restart: unless-stopped
    ports:
      - "9090:9090"
    environment:
      - ROS_DOMAIN_ID=15
```

---
