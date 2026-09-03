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

### 5.3 Cutter Motor Control & Overload Protection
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