# 🚜 OmniMow Wiki

Welcome to the wiki for **OmniMow**: an old Worx Landroid robotic lawn mower turned into an autonomous
robot with ROS 2 Jazzy, a stereo camera, visual SLAM and an AI model running on an NPU.

> 🚧 **ALPHA software and hardware.** You can damage your equipment (and your lawn). Always test with
> the blade removed, and keep a hand on the emergency stop.

---

## What is OmniMow?

OmniMow strips all the original electronics out of a Worx Landroid chassis (tested on the M600 Plus) and
rebuilds it with off-the-shelf components:

| Part | Role |
|------|------|
| **Radxa Dragon Q6A** (Qualcomm QCS6490) | Main computer. Runs the whole ROS 2 stack in Docker and the AI model on the Hexagon NPU (12 TOPS). An x86 mini PC also works (AI on the CPU, USB cameras) |
| **8MP IMX219 binocular camera** (2 × IMX219, 60 mm baseline) | Stereo depth, virtual LiDAR, visual SLAM and the images for the AI |
| **2 × ESP32** with micro-ROS | *Drive Controller* (wheels, IMU, BMS, bumper, rain sensor, emergency relay) and *Cutter Controller* (blade motor) |
| **Autoro VESC 6.7** (3 pcs.) | Motor control for the left/right wheels and the blade over CAN bus |
| **Daly BMS** | Battery data to the ESP32 over UART |

### Features
* **No GPS / RTK, no boundary wire:** localization with RTAB-Map visual SLAM against landmarks in the garden.
* **AI vision:** a YOLO26n-seg model, trained on your own dataset, runs on the NPU and finds dogs,
  dog poo, toys, trees, walls, grass and pavement. When it sees a dog, the blade stops.
* **AI lawn edge:** everything that is not grass (pavement, soil, gravel) is marked as an obstacle, so
  the mower stays on the lawn.
* **Nav2:** path planning, obstacle avoidance and a collision monitor.
* **Automatic mapping:** the mower can drive along the lawn edge by itself and save it as a mowing zone.
* **Continuous AI improvement (active learning):** uncertain images are sent to your training server,
  annotated automatically, reviewed by you and used to train a new model. The new model is rolled out
  through a GitHub release while the mower is running.
* **100 % Docker:** each part of the system runs in its own container.
* **One-command install that finds the hardware:** Radxa (NPU, MIPI cameras) or x86 mini PC (CPU, USB
  cameras); the right AI model and camera setup are chosen automatically.
* **Software updates from the app:** publish a GitHub release from `main`, and the app tells you and
  installs it on the mower with one tap.
* **Companion app:** [OmniMow App](https://github.com/Ragsie/OmniMow_App) (Flutter) for control and monitoring.

---

## 📚 Contents

### Getting started
1. [Architecture](Architecture): how the parts fit together (containers, ROS topics, data flow)
2. [Hardware](Hardware): parts list, wiring and ESP32 pins
3. [Installation](Installation): from a new board to a running stack with one script, and software updates
4. [Configuration](Configuration): every setting, and your own robot's measurements in `robot.env`
5. [Stereo calibration](Stereo-Calibration): calibrating the cameras on first boot
6. [ESP32 firmware](ESP32-Firmware): build and flash the two microcontrollers

### Usage
7. [Mapping and mowing](Mapping-and-Mowing): SLAM map, zones, mowing missions and docking
8. [App and API](App-and-API): REST/WebSocket API and the companion app

### The AI model
9. [AI model: overview](AI-Model-Overview): classes, running on the NPU and the whole MLOps loop
10. [Training server](Training-Server): set up the GPU server with the QNN SDK (the `export_setup` repository)
11. [Training the AI model](Training-the-AI-Model): dataset, auto-annotation, review and training
12. [Exporting the AI model](Exporting-the-AI-Model): `.pt` → ONNX → INT8 QNN → Hexagon `.bin`
13. [Deploying the AI model](Deploying-the-AI-Model): GitHub release, automatic updates and rollback
14. [Testing the AI model](Testing-the-AI-Model): check a model on a PC and on the Radxa
15. [Custom classes](Custom-Classes): add or change the objects the model knows

### Help
16. [Troubleshooting](Troubleshooting): NPU, cameras, Docker, ESP32 and model

---

## Repositories

| Repository | Contents |
|------------|----------|
| **OmniMow** (this repo) | Everything installed on the mower: the Docker stack, ROS 2 nodes, ESP32 firmware and the install script |
| **[export_setup](https://github.com/Ragsie/export_setup)** | The training server: `mlops_master.py` (active learning, auto-annotation, training) and `export.py` (QNN export for the NPU) |
| **[OmniMow_App](https://github.com/Ragsie/OmniMow_App)** | The Flutter companion app |

## License and credits
OmniMow is and will remain **100 % free and open source** under the **GNU GPLv3**.
Thanks to [OpenMower](https://github.com/ClemensElflein/OpenMower) (GPL-3.0),
[Ultralytics YOLO](https://github.com/ultralytics/ultralytics) (AGPL-3.0),
[ROS 2](https://www.ros.org/) and [micro-ROS](https://micro.ros.org/) (Apache 2.0),
[RTAB-Map](https://github.com/introlab/rtabmap_ros), [Nav2](https://nav2.org/) and
[FusionCore](https://github.com/manankharwar/fusioncore).
