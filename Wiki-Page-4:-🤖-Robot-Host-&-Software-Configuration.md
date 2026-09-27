### 4.1 Automated Host Provisioning via `host_setup.sh`

Rather than executing manual configuration steps line-by-line, the entire host operating system on the **Radxa Dragon Q6A** is automatically provisioned using the provided `system_setup/host_setup.sh` script.

#### Deployment Steps:

1. **Flash Ubuntu 24.04 LTS** onto the Radxa Dragon Q6A NVMe SSD or eMMC storage.
2. **Clone the repository and configure environment variables (`omnimow.env`):**  
```  
git clone https://github.com/Ragsie/OmniMow.git  
cd OmniMow/system_setup  
nano omnimow.env  # Adjust track width, sensor offsets, and TrueNAS NFS IP  
```
3. **Execute the automated provisioning script:**  
```  
sudo bash system_setup/host_setup.sh  
```

#### What `host_setup.sh` Automates:

* **Docker Engine &amp; Compose:** Automatically installs official Docker, Docker Buildx, and Docker Compose plugin.
* **Persistent USB Symlinks (udev):** Automatically generates `/etc/udev/rules.d/99-omnimow.rules` to assign fixed symlinks (`/dev/ttyUSB_DRIVE`, `/dev/ttyUSB_CUTTER`, `/dev/ttyUSB_GPS`), preventing port swapping across reboots.
* **TrueNAS NFS Automount:** Configures `/etc/fstab` with optimized mount flags for automated active learning image dumps to your TrueNAS AI Trainer.
* **Qualcomm DSP &amp; NPU Drivers:** Sets up FastRPC and `cdsprpcd` user-space drivers for Hexagon Tensor Processor (12 TOPS NPU) execution.
* **System Directories &amp; Performance:** Provisions `/opt/omnimow/models`, `/opt/omnimow/config`, and locks CPU scaling governors to performance mode across all Kryo cores.

### 4.2 ESP32 micro-ROS Compilation Setup (PlatformIO)

To compile the C++ firmware, the PlatformIO CLI tool is used. Due to micro-ROS's custom build system, caching issues can occur during build adjustments. To compile cleanly, execute a forced clean and build:

```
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

```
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

  # 4. App Backend &amp; API Gateway (FastAPI Web Server)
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