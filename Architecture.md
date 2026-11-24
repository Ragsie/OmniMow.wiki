# Architecture

OmniMow has three layers:

1. **Radxa Dragon Q6A** (Ubuntu 24.04 / 26.04, ROS 2 Jazzy in Docker) is the "brain". It handles
   vision, AI, localization, navigation, mowing missions and the app API.
2. **Two ESP32s** (micro-ROS over USB serial) drive the three VESC motor controllers over CAN bus and
   read the IMU, BMS, bumper and rain sensor.
3. **The training server** (optional, x86_64 with an NVIDIA GPU) receives uncertain images from the
   mower, trains new AI models and compiles them for the NPU. See [AI model: overview](AI-Model-Overview).

```
                     ┌──────────────────────── Radxa Dragon Q6A (Docker, ROS_DOMAIN_ID=1) ──────────────────────────┐
 2 × IMX219  ──CSI──▶│ stereo_vision ──/stereo/left|right/image_rect──▶ slam (RTAB-Map) ──TF map→odom──┐            │
                     │      │  ├─/stereo/depth_image ─────────┐                     │                   │            │
                     │      │  ├─/stereo/left/image_rect_color/compressed          │ /rtabmap/stereo_odometry       │
                     │      │  └─/scan (virtual LiDAR)         ▼                     ▼                   │            │
                     │      │                           depth_fusion (NPU)    localization (FusionCore)  │            │
                     │      │                             ├─/vision/obstacle_points   │ TF odom→base_link│            │
                     │      │                             ├─/vision/boundary_points   │ /fusion/odom     │            │
                     │      │                             ├─/vision/hazard            ▼                  ▼            │
                     │      │                             └─/vision/detections   navigation (Nav2) ◀── mowing_control │
                     │      └─────────────────────────────────────────────────────────▶ │  ▲              docking_control│
                     │                                                                   │  │                         │
                     │   app_backend (:9000)  rosbridge_websocket (:8000)  video_stream (:8889)  portainer (:9443)    │
                     └───────────────────────────────────────────────────────────────────┼──┼─────────────────────────┘
                                                                         /cmd_vel        ▼  │ /wheel/odom, /imu/data_raw,
                                                                  microros_drive / microros_cutter   /battery_state ...
                                                                                 │ USB serial
                                                     ESP32 Drive ──CAN──▶ VESC left (ID 1) / right (ID 2)
                                                     ESP32 Cutter ─CAN──▶ VESC blade (ID 3)
```

## Docker containers

All services are defined in `system_setup/docker-compose.yml` and run with `network_mode: host`,
`restart: unless-stopped` and `ROS_DOMAIN_ID=1`. All but `app_backend` and `rosbridge_websocket` read their settings from `system_setup/omnimow.env` (defaults), `/etc/omnimow/robot.env` (this mower's values) and `/etc/omnimow/hardware.env`.

| Service | Folder | Job |
|---------|--------|-----|
| `stereo_vision` | `stereo_vision/` | Opens the two IMX219s through libcamera (with GPU debayer), calibrates on first boot, rectifies the images, computes depth (OpenCV SGBM) and a virtual `LaserScan`. Also publishes the robot TF (URDF) |
| `depth_fusion` | `depth_fusion/` | Runs the YOLO segmentation model on the Hexagon NPU and combines the mask with the stereo depth into point clouds for Nav2. Saves uncertain images for active learning |
| `slam` | `slam/` | RTAB-Map stereo odometry and SLAM. The garden map lives in `/opt/omnimow/maps/rtabmap.db` |
| `localization` | `system_setup/localization/` | [FusionCore](https://github.com/manankharwar/fusioncore) fuses IMU, wheel odometry and visual odometry (TF `odom → base_link`, `/fusion/odom`) |
| `navigation` | `navigation/` | Nav2: planner, controller, behaviors, velocity smoother, collision monitor and BT navigator |
| `mowing_control` | `mowing_control/` | Mowing missions: zones, coverage paths, edge following, blade control, hazard pause and return on low battery |
| `docking_control` | `docking_control/` | Drives to a staging pose in front of the charging station (found by the mower itself, `/opt/omnimow/dock.json`), then slowly forward until charging current is measured. Can be stopped at any time |
| `app_backend` | `app_backend/` | FastAPI REST + WebSocket (port 9000) for the app: status, schedule, zones, calibration. Sends the heartbeat to the ESP32s |
| `rosbridge_websocket` | `rosbridge_websocket/` | rosbridge on port 8000 |
| `video_stream` | `video_stream/` | Live video for the app: the left camera image with the AI detections drawn on top, over WebRTC (aiortc) on port 8889. Only encodes while the app's live view is open |
| `microros_drive` / `microros_cutter` | (image `microros/micro-ros-agent:jazzy`) | Connect the ESP32s to ROS 2. Only started with the `esp32` profile |
| `portainer` | (outside compose) | Web UI for containers and logs at `https://<mower-ip>:9443` |

## Important ROS 2 topics

| Topic | Type | From → To |
|-------|------|-----------|
| `/stereo/left/image_rect`, `/stereo/right/image_rect` | `Image` mono8 | stereo_vision → slam |
| `/stereo/left/camera_info` | `CameraInfo` | stereo_vision → slam, depth_fusion |
| `/stereo/left/image_rect_color/compressed` | `CompressedImage` (JPEG, 800 px wide) | stereo_vision → depth_fusion, video_stream |
| `/stereo/depth_image` | `Image` 16UC1 (mm, half size) | stereo_vision → depth_fusion |
| `/scan` | `LaserScan` (closest obstacle per angle) | stereo_vision → Nav2 costmaps + collision monitor, mowing_control |
| `/scan_free` | `LaserScan` (farthest ground seen per angle) | stereo_vision → Nav2 costmaps (only clears: obstacles that are gone leave the map) |
| `/vision/segmented_mask` | `Image` mono8 | depth_fusion → (debug) |
| `/vision/obstacle_points` | `PointCloud2` (base_link) | depth_fusion → Nav2 costmaps + collision monitor |
| `/vision/boundary_points` | `PointCloud2` (base_link) | depth_fusion → Nav2 costmaps, edge following |
| `/vision/hazard` | `Bool` | depth_fusion → mowing_control (stops the blade) |
| `/vision/detections` | `String` (JSON) | depth_fusion → video_stream (overlay), debug |
| `/fusion/odom` | `Odometry` | localization → Nav2 |
| `/cmd_vel` | `Twist` | collision_monitor → ESP32 Drive |
| `/wheel/odom`, `/imu/data_raw` | `Odometry`, `Imu` | ESP32 Drive → localization |
| `/battery_state`, `/battery/charge_cycles` | `BatteryState`, `Int32` | ESP32 Drive → app, mowing, docking |
| `/mower/state`, `/mower/rain`, `/drive/current` | `Int32`, `Bool`, `Float32` | ESP32 Drive → app, mowing |
| `/cutter/speed` | `Int32` (ERPM) | mowing_control → ESP32 Cutter |
| `/cutter/status`, `/cutter/rpm`, `/cutter/current` | `Int32`, `Int32`, `Float32` | ESP32 Cutter → app |
| `/mower/heartbeat` | `Empty` (5 Hz) | app_backend → both ESP32s (watchdog) |
| `/mower/mission` | `String` (JSON) | mowing_control → app |

## Command path to the motors

```
Nav2 controller/behaviors ─▶ cmd_vel_nav ─▶ velocity_smoother ─▶ cmd_vel_smoothed ─▶ collision_monitor ─▶ /cmd_vel ─▶ ESP32 Drive ─▶ VESC
                                             mowing_control (edge following) ─▶ cmd_vel_smoothed ┘
```

The collision monitor has stop and slowdown polygons that use both `/scan` and the AI obstacles, so even
a command coming straight from edge following is stopped in front of an obstacle.

`docking_control` is the exception: the slow approach into the charging station and the backing out
publish `/cmd_vel` directly, because the collision monitor would stop the mower in front of the
station itself. They pause while a hazard is in view and stop at once on Stop or an emergency stop.

## Safety layers

1. **AI hazard** (`/vision/hazard`): a dog in the image stops the blade. Mowing only resumes
   `OMNIMOW_MOW_HAZARD_CLEAR_SEC` seconds after the dog is gone. If the AI stops reporting (no
   `/vision/hazard` for 3 s, e.g. `depth_fusion` is down or has no model), the blade stops too and the
   mower waits.
2. **Collision monitor** in Nav2 stops or slows the mower near obstacles.
3. **Bumper/STOP button** on ESP32 Drive (interrupt on GPIO 15) triggers an immediate emergency stop.
4. **IMU:** detects tilt and lift.
5. **Heartbeat watchdog:** if no `/mower/heartbeat` arrives from the Radxa for 500 ms, ESP32 Drive
   switches off the motor relay and ESP32 Cutter stops the blade. ESP32 Drive stays stopped until it is
   restarted; after a software update the mower does that itself (see [ESP32 firmware](ESP32-Firmware#watchdog)).

## Localization (no GPS)

```
ESP32: IMU + wheels ─┐
                     ├─▶ FusionCore ──TF odom→base_link──┬─▶ RTAB-Map stereo_odometry ──/rtabmap/stereo_odometry──┐
                     │                                   │                                                          │
                     └───────────────────────────────────┼──────────────────────────────────────────────────────────┘
                                                         └─▶ RTAB-Map SLAM (loop closures) ──TF map→odom
```

The map origin is where the first session started. **So always start from the charging station.**
See [Mapping and mowing](Mapping-and-Mowing).

## Data on the mower (`/opt/omnimow`)

| Path | Contents |
|------|----------|
| `models/MowerAIn_seg_htp_context.bin` | The AI model (NPU context binary, Radxa) |
| `models/MowerAIn_seg.onnx` | The AI model for the CPU (x86, Raspberry Pi) |
| `models/*.previous` | The previous model (for rollback) |
| `models/model_version.json` | Repo, tag and asset of the installed release |
| `calibration/left.yaml`, `right.yaml`, `status.json` | The stereo calibration |
| `maps/rtabmap.db` | The SLAM map of the garden |
| `zones.json`, `mowing_progress.json` | Mowing zones and how far the mission has got |
| `dock.json` | Where the charging station is on the map (saved by `docking_control` each time the mower docks or leaves the dock) |
| `incoming_raw/` | Uncertain images for active learning (optionally an NFS mount to the training server) |
| `stats.json` | Total distance driven and operating hours |
| `software_update.json` | Installed version, newest release and update progress (shown in the app) |
| `update_request`, `check_request` | Written by `app_backend` when the app asks to install or check for an update |

Outside `/opt/omnimow`: `/etc/omnimow/omnimow.env` (link to the repository's `omnimow.env`, the
defaults), `/etc/omnimow/robot.env` (this mower's own settings, kept by software updates),
`/etc/omnimow/hardware.env` (platform, cameras and model found by `host_setup.sh`) and the repository
itself in `~/omnimow`, which a software update checks out at the release tag.
