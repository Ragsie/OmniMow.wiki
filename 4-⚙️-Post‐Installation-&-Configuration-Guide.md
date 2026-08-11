
Once your hardware is wired and the Docker containers are running, you need to configure and calibrate each subsystem. This step-by-step guide walks you through setting up the VESCs, verifying the sensors, and configuring ROS 2 Nav2.

---

## Step 1: VESC Motor Controller Calibration
Before sending commands via ROS 2, the VESC controllers must be tuned to your specific Worx wheel motors. **Do this with the mower raised on blocks so the wheels can spin freely!**

1. **Connect to PC:** Connect a USB cable directly from your PC to the primary VESC.
2. **Download VESC Tool:** Open the [VESC Tool](https://vesc-project.com/vesc_tool) on your PC and connect to the VESC.
3. **Motor Detection:**
   * Go to **Motor Settings > Motor Setup Wizard**.
   * Choose **FOC (Field Oriented Control)**.
   * Run the detection. The wheels will spin and make noise. Apply the calculated parameters.
4. **Current Limits (Crucial for safety):**
   * Go to **Motor Settings > General > Current**.
   * Set `Motor Current Max` to a safe value for the Worx motors (e.g., `15A` to `20A` to prevent burning them out).
5. **App Configuration (CAN-Bus):**
   * Go to **App Settings > General**.
   * Set `App to Use` to **UART and CAN**.
   * Set `VESC ID` to `1` for the **Right Wheel**.
   * Connect to the second VESC and set its `VESC ID` to `2` for the **Left Wheel**.
   * Ensure `Send CAN Status` is enabled on both.

---

## Step 2: Verify Micro-ROS & ESP32
Now we need to ensure the main brain (Raspberry Pi/Mini PC) is talking to the ESP32.

1. SSH into your host machine.
2. Check if the micro-ROS agent sees the ESP32 node:
   ```bash
   docker exec -it ros2_nav ros2 node list
   ```
   *Expected output:* `/esp32_drive_controller`
3. **Test the Drive System:**
   Send a manual ROS 2 command to spin the wheels slowly forward:
   ```bash
   docker exec -it ros2_nav ros2 topic pub -1 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
   ```
   *Note: If the physical bumper switch is pressed, or if the wheels don't move, check the bumper wiring (GPIO 15).*

---

## Step 3: ToF Sensors (Near-Field Vision)
Verify that the VL53L5X sensors are properly multiplexed and publishing data.

1. **Check I2C Devices:**
   Verify the TCA9548A multiplexer and the sensors are detected on the I2C bus:
   ```bash
   sudo i2cdetect -y 1
   ```
   *You should see address `0x70` (Multiplexer) and `0x29` (ToF Sensor).*
2. **Verify ROS 2 Topic:**
   Listen to the LaserScan data coming from the ToF Docker container:
   ```bash
   docker exec -it tof_sensors ros2 topic echo /tof_scan
   ```
   *Put your hand in front of the mower; you should see the `ranges` array values drop from `inf` to a metric distance (e.g., `0.15` meters).*

---

## Step 4: YOLO26 AI & Emergency Stop
The YOLO container is running headless. We need to verify it detects hazards and triggers the E-stop.

1. **Check the Node Logs:**
   Watch the YOLO container's output:
   ```bash
   docker logs -f yolo_safety
   ```
2. **Trigger a Detection:**
   Stand in front of the mower's camera (Class 0: Person) or place your dog/cat in front of it (Classes 15/16). 
   *Expected log output:* `[WARN] E-STOP TRIGGERED! Object in front of mower: PERSON`
3. **Verify the ROS 2 E-Stop Topic:**
   Open a second terminal and echo the topic:
   ```bash
   docker exec -it yolo_safety ros2 topic echo /e_stop
   ```
   *Data should change from `False` to `True` when you stand in front of it.*

---

## Step 5: RTK-GPS Configuration
To achieve centimeter precision, the Quectel LC29H(DA) rover module needs to feed NMEA data to ROS 2.

1. Verify the GPS is outputting data over USB:
   ```bash
   cat /dev/ttyUSB1
   ```
   *You should see raw `$GNGGA` and `$GNRMC` sentences.*
2. **Check RTK Fix Status:**
   Look at the GNGGA sentence. The 6th comma-separated value is the fix quality. You need it to be `4` (RTK Fixed) for the mower to operate accurately.
   *(Example: `$GNGGA,123519,4807.038,N,01131.000,E,4,08,0.9,545.4,M,46.9,M,,*47`)*

---

## Step 6: Nav2 Configuration (Smac Planner)
Since the Landroid chassis cannot easily turn on a dime (Zero-radius turns tear up the grass), we use the **Smac Planner** in Nav2 to allow for reversing and smooth curves.

1. **Create/Edit `nav2_params.yaml`:**
   In your host machine, mount this configuration file into your Nav2 container. Key parameters for the Worx chassis:

   ```yaml
   amcl:
     ros__parameters:
       use_sim_time: False
       alpha1: 0.2
       alpha2: 0.2
       alpha3: 0.2
       alpha4: 0.2

   planner_server:
     ros__parameters:
       expected_planner_frequency: 2.0
       use_sim_time: False
       planner_plugins: ["GridBased"]
       GridBased:
         plugin: "nav2_smac_planner/SmacPlannerHybrid"
         minimum_turning_radius: 0.40  # 40 cm turning radius to prevent turf tearing
         reverse_penalty: 2.0          # Allow reversing (Y-turns), but penalize it slightly

   controller_server:
     ros__parameters:
       use_sim_time: False
       controller_plugins: ["FollowPath"]
       FollowPath:
         plugin: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
         desired_linear_vel: 0.35      # Safe mowing speed (m/s)
         max_angular_accel: 1.5
         allow_reversing: true
   ```
2. **Disable Spin Recovery:**
   In the same parameter file, ensure the `Spin` behavior is removed from the `behavior_server` to prevent the mower from digging holes if it gets stuck.

---

## Step 7: First Drive (Field Test)
1. Place the mower in an open, safe area on the lawn.
2. Boot the system and wait for RTK-GPS fix (green LED on Quectel module / Fix quality 4).
3. Use a joystick (via `joy_node` and `teleop_twist_joy`) to drive a perimeter and map the geofence.
4. Launch Nav2 and send a test waypoint via RViz or your custom Web UI!