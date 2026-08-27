
To ensure the code is always up to date (Single Source of Truth), here is an overview of the most important files with direct links to them in the repository.

### Environment Variables (`system_setup/.env`)
Generated automatically by `host_setup.sh`:

* `AI_MODE`: `cloud` or `local`
* `UPLOAD_RAW_FRAMES`: `true` (saves frames) or `false` (standalone mode)
* `LOCAL_STORAGE_PATH`: Local mount point (`/mnt/local_ai_server` or `/dev/null`)
* `RAW_UPLOAD_FOLDER`: Subfolder for raw images on the NFS share (default: `incoming_raw`)

### Core Services (`docker-compose.yaml`)
* **`microros_agent`**: Bridge for ESP32 microcontrollers over USB serial.
* **`stereo_vision`**: Stereo depth estimation, virtual LiDAR `/scan`, and RKNN YOLO inference.
* **`rosbridge`**: WebSocket interface for companion apps (Port 9090).
* **`watchtower`**: Auto-updater active in Cloud Mode.

## 1. Infrastructure & Setup
* **[host_setup.sh](https://github.com/Ragsie/OpenMow-AI/blob/main/system_setup/host_setup.sh)**
  * *Description:* Run this script once on a fresh Ubuntu 24.04 machine. It debloats the system, enables I2C/SPI hardware, installs Docker, pulls the containers, and sets up Portainer.
* **[docker-compose.yml](../blob/main/system_setup/docker-compose.yml)**
  * *Description:* Runs on the main brain (Raspberry Pi/Intel/orange pi). Pulls the pre-built images (YOLO, ROSbridge, Micro-ROS) and runs them all efficiently via `network_mode: "host"`.

## 2. AI & Safety (YOLO)
* **[stereo_vision_node/Dockerfile](../blob/main/stereo_vision_node/Dockerfile)** - This image is uniquely configured to force the CPU version of PyTorch and headless OpenCV, reducing the image size from 35GB down to ~2GB.
* **[stereo_vision_node/stereo_node.py](../blob/main/stereo_vision_node/stereo_node.py)** - Main logic for the AI. Reads the USB camera and intentionally runs at only 1 FPS to save CPU power for Nav2. Triggers E-stop for people, cats, and dogs.

## 4. Drive Motor Control & Microcontroller (ESP32)
* **[src/main.cpp](https://github.com/Ragsie/OpenMow-AI/blob/main/esp32_code/Drive_Controller/src/main.cpp)** - The Micro-ROS node that handles CAN-bus communication (via SN65HVD230) with the VESC controllers and listens to the bumper's physical hardware interrupt.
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
## 5. Cutter Motor Control & Microcontroller (ESP32)
* **[src/main.cpp](https://github.com/Ragsie/OpenMow-AI/blob/main/esp32_code/Cutter_Controller/src/main.cpp)** - The Micro-ROS node that handles CAN-bus communication (via SN65HVD230) with the VESC controllers

## 6. CI/CD Pipeline
* **[.github/workflows/docker-build.yml](../blob/main/.github/workflows/docker-build.yml)**
  * *Description:* Our GitHub Actions workflow. Automatically cross-compiles ARM64 and AMD64 Docker images when new code is pushed to `main`, and pushes the finished builds to Docker Hub.