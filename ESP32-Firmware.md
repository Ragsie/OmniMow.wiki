# ESP32 firmware

OmniMow has two ESP32s, both talking **micro-ROS** over USB serial to their own agent container on the
Radxa.

| Project | Folder | Baud | Job |
|---------|--------|------|-----|
| **Drive Controller** | `esp32_code/Drive_Controller` | 921600 | Wheel VESCs over CAN, wheel odometry, BNO085 IMU, Daly BMS, bumper/STOP, rain sensor, motor relay and watchdog |
| **Cutter Controller** | `esp32_code/Cutter_Controller` | 115200 | Blade VESC (CAN ID 3) and watchdog |

## ROS 2 interface

**Drive Controller**

| Direction | Topic | Type |
|-----------|-------|------|
| subscribes | `/cmd_vel` | `geometry_msgs/Twist` |
| subscribes | `/mower/heartbeat` | `std_msgs/Empty` |
| publishes | `/battery_state` | `sensor_msgs/BatteryState` |
| publishes | `/mower/state` | `std_msgs/Int32` (e.g. 4 = stuck, 5 = emergency stop) |
| publishes | `/battery/charge_cycles` | `std_msgs/Int32` |
| publishes | `/drive/current` | `std_msgs/Float32` |
| publishes | `/mower/rain` | `std_msgs/Bool` |
| publishes | `/imu/data_raw` | `sensor_msgs/Imu` (50 Hz) |
| publishes | `/wheel/odom` | `nav_msgs/Odometry` (20 Hz) |

**Cutter Controller**

| Direction | Topic | Type |
|-----------|-------|------|
| subscribes | `/cutter/speed` | `std_msgs/Int32` (ERPM) |
| subscribes | `/mower/heartbeat` | `std_msgs/Empty` |
| publishes | `/cutter/status`, `/cutter/rpm` | `std_msgs/Int32` |
| publishes | `/cutter/current` | `std_msgs/Float32` |

Timestamps are synchronized with the agent (`rmw_uros_epoch_nanos`), so FusionCore can match IMU, wheels
and visual odometry.

## Build and flash

Requires [PlatformIO](https://platformio.org/) (VS Code extension or CLI). micro-ROS (`jazzy`, serial
transport) is fetched automatically through `micro_ros_platformio`.

The Drive Controller reads `OMNIMOW_TRACK_WIDTH`, `OMNIMOW_VESC_LEFT_ID` and `OMNIMOW_VESC_RIGHT_ID` from
the environment at build time, so load `omnimow.env` and your `robot.env` first:

```bash
cd ~/omnimow
set -a; . system_setup/omnimow.env; [ -f /etc/omnimow/robot.env ] && . /etc/omnimow/robot.env; set +a

pio run -d esp32_code/Drive_Controller  -t upload --upload-port /dev/ttyUSB0
pio run -d esp32_code/Cutter_Controller -t upload --upload-port /dev/ttyUSB1
```

Building on a PC instead of the mower? Copy `/etc/omnimow/robot.env` from the mower and load it the same
way, otherwise the firmware gets the Worx track width and VESC IDs.

Stop the micro-ROS agents while you flash on the Radxa, because they hold the serial port:

```bash
docker stop omnimow_microros_drive omnimow_microros_cutter
```

### Debugging with serial prints

The serial port is used by micro-ROS, so plain `Serial.print` corrupts the protocol. Build with
`-D OMNIMOW_DEBUG_SERIAL` (in `build_flags`) **only** when testing without the micro-ROS agent.

## Before the first run

1. Calculate `ERPM_PER_MPS` in `Drive_Controller/src/main.cpp`:
   `motor_pole_pairs * gear_ratio * 60 / (PI * wheel_diameter_m)`.
2. Set `OMNIMOW_CUTTER_ERPM` for your blade motor.
3. Configure the udev rules (see [Installation](Installation#6-connect-the-esp32s)).
4. Test with **the blade removed** and the mower lifted off the ground.

## Start-up and the blade command

At start, each ESP32 waits until its micro-ROS agent answers before it connects. The agents are Docker
containers, which start after the ESP32s when the mower boots (and after `omnimow-esp32-reset.service`
restarted them following a software update); a session created without the agent would never connect.

The Cutter Controller repeats the blade command to its VESC every 100 ms. `/cutter/speed` arrives about
once a second, which is the VESC's default command timeout (VESC Tool: *App → Timeout*, 1 s), so the
blade could otherwise stop between two messages.

## Watchdog

Both ESP32s expect `/mower/heartbeat` from `app_backend` (every 200 ms). If nothing arrives for
**500 ms** (the Radxa froze, a container is down, or the cable came loose), the Drive Controller switches
off the motor relay and the Cutter Controller stops the blade. The bumper/STOP button triggers an
emergency stop through a hardware interrupt.

The Drive Controller's emergency stop **locks**: the relay stays off, even when the heartbeat comes back,
until the ESP32 is restarted. This also happens on purpose during a
[software update](Installation#how-the-mower-updates), so the mower cannot drive while its services
restart; afterwards the mower reboots and restarts both ESP32s by itself (`omnimow-esp32-reset.service`,
through the RTS line of the USB serial port). By hand: `sudo omnimow-reset-esp32`, or switch the mower
off and on. The Cutter Controller starts again by itself when the heartbeat returns.
