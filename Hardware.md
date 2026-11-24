# Hardware

OmniMow is built **100 % from off-the-shelf components**. All the original electronics in the Worx
chassis are removed.

## Parts list

| Component | Qty | Note |
|-----------|-----|------|
| Worx Landroid chassis (tested: M600 Plus) | 1 | 0.40 m track width, 0.18 m cutting width, blade on the right-hand side (cut-to-edge) |
| Radxa Dragon Q6A (Qualcomm QCS6490) | 1 | Hexagon v68 NPU, Adreno GPU. An NVMe SSD is recommended. **Alternative:** an x86 mini PC (the AI runs on the CPU, slower than the NPU) |
| 8MP IMX219 binocular camera | 1 | Two IMX219 with a 60 mm baseline on the CSI ports CAM2 (right) and CAM3 (left). **Alternative** (any computer, required on x86): two identical USB cameras side by side; the left one goes in the first USB port, see [Installation](Installation#supported-hardware) |
| ESP32 DevKit (ESP32-DevKitC / `esp32dev`) with CP2102 USB-UART | 2 | Drive Controller and Cutter Controller |
| CAN transceiver (e.g. SN65HVD230) | 2 | One per ESP32 (TWAI on GPIO 21/22) |
| Autoro VESC 6.7 ESC | 3 | Left wheel (CAN ID 1), right wheel (ID 2), blade (ID 3) |
| BNO085 IMU | 1 | I2C on ESP32 Drive |
| Daly BMS (UART) | 1 | Battery data to ESP32 Drive |
| Relay for motor power | 1 | Controlled by ESP32 Drive (watchdog/emergency stop) |
| Bumper / STOP button | 1+ | Digital input on ESP32 Drive |
| Rain sensor (digital) | 1 | Optional |
| A4 checkerboard for calibration | 1 | 11 × 8 squares (10 × 7 inner corners), 25 mm squares, see [Stereo calibration](Stereo-Calibration) |

## ESP32 Drive Controller: pins

| Function | GPIO |
|----------|------|
| CAN TX / RX (to VESC left + right) | 21 / 22 |
| Bumper / STOP (interrupt) | 15 |
| Motor relay | 4 |
| BNO085 SDA / SCL | 25 / 26 |
| Rain sensor (internal pull-up) | 32 |
| Daly BMS RX / TX (Serial2) | 16 / 17 |
| micro-ROS (USB serial) | 921600 baud |

## ESP32 Cutter Controller: pins

| Function | GPIO |
|----------|------|
| CAN TX / RX (to the blade VESC, ID 3) | 21 / 22 |
| micro-ROS (USB serial) | 115200 baud |

## CAN bus and VESC

* Each ESP32 has its own CAN bus: the Drive bus with VESC 1 and 2, the Cutter bus with VESC 3.
* Set the VESC IDs in VESC Tool so they match `OMNIMOW_VESC_LEFT_ID` / `OMNIMOW_VESC_RIGHT_ID` in
  `robot.env` (the blade is fixed at ID 3 in `Cutter_Controller/src/main.cpp`). `configure_robot.sh`
  asks for them, see [Configuration](Configuration#your-own-robot-configure_robotsh).
* Remember 120 Ω termination at both ends of each bus.

## Camera mounting

The camera position relative to the robot's centre of rotation (`base_link`). The defaults below are for the
Worx Landroid; `configure_robot.sh` asks for your own (in cm and degrees) and saves them in `robot.env`:

| Variable | Default | Meaning |
|----------|---------|---------|
| `OMNIMOW_CAMERA_HEIGHT_Z` | `0.10` | Height above the ground (m) |
| `OMNIMOW_CAMERA_OFFSET_X` | `0.25` | Distance forward of the centre of rotation (m) |
| `OMNIMOW_CAMERA_PITCH_Y` | `0.0` | Tilt in radians (positive = downward) |
| `OMNIMOW_CAMERA_UPSIDE_DOWN` | `false` | `true` if the camera pair is mounted upside down. The images are turned 180° and left/right are swapped automatically. Recalibrate after changing it |

These measurements are used both by the URDF (TF) and by `depth_fusion` when it projects AI pixels onto
the ground. Wrong measurements put obstacles in the wrong place on the map.

## Chassis and safety margins

```
OMNIMOW_TRACK_WIDTH=0.40                     # Track width (m)
OMNIMOW_ROBOT_RADIUS=0.28
OMNIMOW_FOOTPRINT="[[0.30, 0.20], [0.30, -0.20], [-0.25, -0.20], [-0.25, 0.20]]"
OMNIMOW_NAV2_INFLATION_RADIUS=0.48           # Extra margin, because the blade sits on the right-hand side
```

## Wheel calibration

In `esp32_code/Drive_Controller/src/main.cpp`:

```cpp
// ERPM_PER_MPS = motor_pole_pairs * gear_ratio * 60 / (PI * wheel_diameter_m)
#define ERPM_PER_MPS 3000.0
```

Calculate the value for your motors and wheels. It is used both for speed commands and for the wheel
odometry that localization depends on.

The blade speed is set with `OMNIMOW_CUTTER_ERPM` (blade RPM × the motor's pole pairs).
**Check it for your motor.**
