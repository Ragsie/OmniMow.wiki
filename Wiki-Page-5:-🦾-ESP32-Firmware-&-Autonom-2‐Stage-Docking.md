### 5.1 Daly Smart BMS Integration & Async 3-Way Polling
To avoid blocking the main wheel motor control execution loops during serial read/write latencies, the ESP32 firmware communicates with the Daly Smart BMS using an asynchronous **3-way polling rotation**. Every `1000ms` (defined by `BMS_INTERVAL`), the firmware requests one specific command register sequentially:

*   **Command 0x90 (Basic Status):** Retrieves the aggregate battery voltage (Float), charging/discharging current (Float), and State of Charge percentage (Float).
*   **Command 0x91 (Battery Life):** Retrieves the accumulated charge cycles integer.
*   **Command 0x92 (Maximum Temperature):** Retrieves the peak cell temperature reading with a raw 40°C offset.

The BMS returns charging current as a positive value. During local docking operations, the high-level ROS 2 system reads `/battery_state`. When the charge current exceeds **80mA**, the robot registers a successful physical connection, and instantly stops its drive motors to prevent over-forcing the charging tower.

### 5.2 Drive Motor Control and Anti-Lawn-Tearing (ALT) Filter
The drive controller micro-ROS node subscribes to the `/cmd_vel` ROS 2 topic. It transforms linear velocity (`v_x`) and angular velocity (`w_z`) into ERPM commands sent over CAN-bus via TWAI to VESC ID 1 (Left) and VESC ID 2 (Right) using the standard differential drive kinematics:

$$	ext{Speed}_{	ext{Left}} = v_x - rac{w_z \cdot T_w}{2}$$

$$	ext{Speed}_{	ext{Right}} = v_x + rac{w_z \cdot T_w}{2}$$

*(Where $T_w$ is the physical track width, set to 0.325m).*

#### Anti-Lawn-Tearing (ALT) Algorithm:
When a differential drive robot performs a zero-radius spin on wet grass (high angular $w_z$, zero linear $v_x$), the tires rotate in opposite directions, slicing and tearing the turf. To prevent this, the ALT filter intercepts pure rotation commands and smooths the turn into a gentle forward-rolling curve:

```cpp
// Anti-Lawn-Tearing Filter Implementation in ESP32 Drive Controller
double linear_x = msg->linear.x;
double angular_z = msg->angular.z;

if (abs(angular_z) > 0.5 && abs(linear_x) < 0.05) {
    angular_z = (angular_z > 0) ? 0.2 : -0.2; // Dampen the aggressive rotation
    linear_x = 0.08;                          // Inject a slight forward crawl to roll the turn
}
```

### 5.3 Rain Delay Timer & Drying Mode (State 9)
To prevent mowing wet, heavy grass—which clogs the cutting deck, increases cutter motor current draw, and damages the lawn turf—OmniMow features an intelligent, software-defined **Rain Delay Timer** [cite: 18]:

*   **State 8 (RAIN):** Triggered as long as the digital rain sensor (GPIO 32) is pulled LOW. The API gateway immediately overrides any running path, turns off the cutter blade, and triggers the `/omnimow/dock` service [cite: 18].
*   **State 9 (DRYING):** Once the sensor goes dry, the API gateway starts a drying countdown timer based on a configurable `rain_delay_duration` (default is 7200 seconds / 2 hours) [cite: 18]. The robot remains safely docked in this state until the timer expires.
*   **Skip Delay Override:** Users can bypass the drying delay at any time using the app. This calls the REST API `/api/schedule/skip_delay` endpoint, resets the drying timer, and restores the mower to an idle/ready state instantly.

### 5.4 Weekly Scheduler & FastAPI REST API
To ensure complete hands-off autonomy, OmniMow integrates a persistent weekly scheduler evaluated directly on the Radxa Dragon Q6A host [cite: 18].

#### FastAPI REST Endpoints:
*   `GET /api/schedule`: Retrieves current scheduler rules, default delay duration, and remaining drying time.
*   `POST /api/schedule`: Updates the schedule matrix and saves it persistently to the NVMe SSD (`/opt/omnimow/stats.json`) [cite: 18].
*   `POST /api/schedule/rain_delay`: Updates default rain delay duration.
*   `POST /api/schedule/skip_delay`: Manually cancels the active drying delay.

#### Scheduler JSON Configuration Payload:
```json
{
  "enabled": true,
  "days": {
    "0": [{"start": "09:00", "end": "14:00"}], // Monday
    "1": [],                                    // Tuesday
    "2": [{"start": "09:00", "end": "14:00"}], // Wednesday
    "3": [],                                    // Thursday
    "4": [{"start": "09:00", "end": "14:00"}], // Friday
    "5": [],                                    // Saturday
    "6": []                                     // Sunday
  }
}
```

#### Evaluation Logic (Scheduler Engine):
The API Gateway hosts a periodic 10-second timer to check the calendar [cite: 18]:
1.  **Inside Allowed Window:** If the current day and time fall within an active slot, the system checks if the robot is Idle (state 0), not raining, and not in drying delay. If all clear, it calls the `/omnimow/undock` service to deploy [cite: 18].
2.  **Outside Window:** If the robot is actively mowing (state 1) but the schedule window closes, it immediately calls the `/omnimow/dock` service to bring the robot home [cite: 18].

### 5.5 Cutter Motor Control & Overload Protection
The Cutter ESP32 micro-ROS node subscribes to `/cutter/speed` and publishes telemetry to `/cutter/status`. It continuously polls VESC ID 3 via CAN-bus status packets to read real-time RPM and motor current.

#### Overload Latch Protection:
If the cutter blade strikes an obstacle (such as a thick branch, dense grass clump, or a toy), the motor current spikes. To prevent thermal damage and protect the motor, the firmware implements an immediate shutdown latch:

```cpp
// VESC Status 1 Packet Parsing (CAN CMD ID 0x09)
int32_t rpm = (rx_msg.data[0] << 24) | (rx_msg.data[1] << 16) | (rx_msg.data[2] << 8) | rx_msg.data[3];
float current = ((int16_t)((rx_msg.data[4] << 8) | rx_msg.data[5])) / 10.0;

actual_rpm = rpm / 10; // 10-pole brushless motor conversion
actual_current = current;

// Overload check: Active command, stall detected (< 100 RPM) and high current draw (> 15.0A)
if (expected_erpm > 1000 && abs(rpm) < 100 && current > 15.0) {
    cutter_blocked = true;
    set_cutter_rpm(0); // Cut motor output in milliseconds to protect hardware!
    actual_rpm = 0;
    actual_current = 0.0;
}
```

---
### 5.6 BNO085 9-DoF IMU & Collision/Tilt Safety Core
To prevent catastrophic accidents on steep slopes, garden drop-offs, or when the robot is lifted by curious hands while the cutter blade is spinning, OmniMow integrates a high-performance **BNO085 9-DoF IMU** over I2C [cite: 18].
*   **Physical Wiring & Dedicated I2C Port:** Since the standard ESP32 Hardware I2C pins (GPIO 21/22) are dedicated to the CAN-bus (TWAI) communication running at 500 kbps to the VESCs, the BNO085 is connected to software I2C-configured pins: **SDA on GPIO 25** and **SCL on GPIO 26**.
*   **Sensor Fusion & Frequency:** The IMU utilizes built-in hardware-accelerated sensor fusion algorithms via the SparkFun library. It is polled at 20Hz (50ms intervals), calculating highly stable and drift-free Roll, Pitch, and Yaw angles under severe mower deck vibration.
*   **Failsafe Cut-off Logic:** The Drive ESP32 continuously monitors the absolute tilt angle. If either **Roll** or **Pitch** exceeds **35.0 degrees**, the micro-ROS thread triggers a hard stop. It drives the **40A main automotive safety relay LOW within 50 ms**, completely shutting down battery power to all three VESCs and stopping CAN-bus traffic (`twai_stop()`) to prevent any motor rotation [cite: 18].
*   **micro-ROS Fusion Publisher:** To feed high-accuracy rotation data into the FusionCore navigation filter, the Drive ESP32 publishes a standard IMU message to `/imu/data_raw` (of type `sensor_msgs/msg/Imu`) containing quaternions (orientation), angular velocities, and linear accelerations at 20Hz.

### 5.7 Digital Rain Sensor & Rain Bypass Integration
Mowing wet grass clogs the mower deck, strains the cutter VESC, and tears delicate lawn turf. OmniMow uses a highly sensitive resistive **digital rain sensor** with an LM393 comparator to detect rain [cite: 18, 19].
*   **Hardware Pinout:** The digital output of the rain sensor is wired to **GPIO 32** on the Drive ESP32, configured with an internal `INPUT_PULLUP`. When rain drops bridge the sensor traces, the LM393 comparator pulls the pin **LOW**.
*   **ROS 2 Publisher:** The Drive ESP32 polls this pin every second and publishes the state to `/mower/rain` (type `std_msgs/msg/Bool`, where `true` = rain detected).
*   **Rain State 8 & Drying State 9:** The API Gateway node subscribes to `/mower/rain`. Upon receiving `true`, the system transitions to state 8 (`RAIN`), kills the cutter blade, and triggers the `/omnimow/dock` service. When the sensor dries up, the system enters state 9 (`DRYING`) and stays docked for a user-defined delay timer (e.g. 2 hours) with a live countdown broadcasted to the app [cite: 18].

---