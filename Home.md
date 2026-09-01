
# 🚜 OpenMow AI - Project Wiki

Welcome to the official wiki for **OpenMow AI**. This documentation covers the architecture, hardware, current status, roadmap, and codebase for converting a robotic lawnmower into an autonomous ROS 2-based robot.

[![Status: ALPHA](https://img.shields.io/badge/Status-ALPHA-red.svg)](#) [![Build Worx Mower Containers](https://github.com/Ragsie/worx-ros2-mower/actions/workflows/docker_build.yml/badge.svg)](https://github.com/Ragsie/worx-ros2-mower/actions/workflows/docker_build.yml) [![ROS 2](https://img.shields.io/badge/ROS_2-Humble-blue?logo=ros)](https://docs.ros.org/en/humble/index.html) [![CI Pipeline](https://github.com/Ragsie/worx-ros2-mower/actions/workflows/code_check.yml/badge.svg)](https://github.com/Ragsie/worx-ros2-mower/actions/workflows/code_check.yml) [![Docker YOLO](https://img.shields.io/docker/pulls/ragsie/worx-yolo-safety?logo=docker&label=YOLO)](https://hub.docker.com/r/ragsie/worx-yolo-safety) [![Docker ROSBridge](https://img.shields.io/docker/pulls/ragsie/worx-rosbridge?logo=docker&label=ROSBridge)](https://hub.docker.com/r/ragsie/worx-rosbridge) [![Docker ToF](https://img.shields.io/docker/pulls/ragsie/worx-tof-sensors?logo=docker&label=ToF)](https://hub.docker.com/r/ragsie/worx-tof-sensors)


📱 **Looking for the mobile app?** Check out the official [OpenMow AI App repository](https://github.com/Ragsie/OpenMow-AI_app) to control and monitor your mower in real-time.

---

## 1. Project Overview & Architecture
This project involves converting a robotic lawnmower into a fully autonomous, AI-driven robot. The original proprietary control board has been bypassed, and the robot is now driven by an advanced ROS 2 (Humble/Jazzy) network running 100% containerized via Docker.

**Key Technologies:**
* **RTK-GPS:** Ensures millimeter-precise navigation via Nav2.
* **VESC Motor Control:** Drives the propulsion via CAN-bus.
* **ToF (Time-of-Flight) Sensors:** Handles near-field obstacle avoidance.
* **AI Vision (YOLO):** A USB webcam paired with a custom YOLO AI model provides real-time emergency stops (E-stop). The model recognizes hazards like humans, pets, and toys, halting the machine instantly.

# DO NOT USE DEV OR TESTING/TRAINING BRANCHES!


# Credits & Attributions 💖

This project is built upon the incredible work of the open-source robotics and AI community. We would like to extend our deepest gratitude to the following projects and creators:

### 🚜 Core Robotics & Control
*   **[OpenMow](https://github.com/ClemensElflein/OpenMow) by Clemens Elflein:** For the foundational architecture, concepts, and pioneering work on open-source RTK robotic lawnmowers (licensed under GPL-3.0).
*   **[ROS 2 (Robot Operating System)](https://www.ros.org/)**: The robust middleware framework that powers our entire message-passing and node architecture (licensed under Apache 2.0).
*   **[micro-ROS](https://micro.ros.org/)**: For bringing ROS 2 seamlessly onto our ESP32 microcontroller (licensed under Apache 2.0).

### 🧠 Artificial Intelligence & Vision
*   **[YOLO26n-seg by Ultralytics](https://github.com/ultralytics/ultralytics)**: For the high-performance real-time segmentation and object detection model (licensed under AGPL-3.0).

---
If you like this project and want to support its development, donations are welcome! However, please note that this project is, and will always remain, **100% free and open-source** under the **GNU GPLv3 License** in accordance with the licenses of our upstream dependencies.