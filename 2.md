
Here is the complete overview of all components, controllers, and wiring used for the mower and the RTK base station.

## 1. Hardware & Components (Bill of Materials)
*(PARTS LIST IS NOT FINAL!)*

| Category | Component / Model | Qty | Purpose in Project | Link |
| :--- | :--- | :---: | :---: | :--- |
| **GNSS / RTK** | Quectel LC29H(BS) | 1 | Fixed base station module (generates RTCM3). | [Link](https://www.aliexpress.com/item/1005009996916880.html) |
| **GNSS / RTK** | Quectel LC29H(DA) | 1 | Mounted in the rover for cm-precise positioning. | [Link](https://www.aliexpress.com/item/1005009996916880.html) |
| **GNSS / RTK** | Harxon Helix HX-103B | 2 | L1/L5 Dual-Band antennas (1x Base, 1x Rover). | [Link](https://www.aliexpress.com/item/1005011805699218.html) |
| **Communication** | EBYTE E32-900T20D-V8 | 2 | LoRa Transceiver (868/915 MHz transparent UART link). | [Link](https://www.aliexpress.com/item/1005001781777362.html) |
| **Motor Control** | Autoro Single ESC V6.7 BLDC FOC | 1 | Controls the mower motor. | [Link](https://www.aliexpress.com/item/1005012438738094.html) |
| **Motor Control** | Autoro Dual ESC V6.7 BLDC FOC | 1 | Controls the wheels motors. | [Link](https://www.aliexpress.com/item/1005010188792018.html) |
| **Power & Logic** | DC/DC 5v converter | 3 | Steps down battery voltage (12-28V) to clean 5V/3.3V. | [Link](https://www.aliexpress.com/item/1005005986412127.html) |
| **Power & Logic** | 230V to 5V USB Power Supply | 1 | Permanent power supply for the indoor base station. | - |
| **Power** | YOUME 5200mAh LiPo 5S 18,5V XT60 | 1 | Main battery power for the robot. | [Link](https://www.aliexpress.com/item/1005009973865436.html) |
| **Power & Logic** | Daly Smart BMS 60A | 1 | Battery Management System for safe charging/discharging. | [Link](https://www.aliexpress.com/item/1005010106629071.html) |
| **Safety** | 40A Car Relay + Blade Fuse Holder | 1 | Hardware E-Stop (cuts main power when Worx shield is hit). | - |
| **Cables & Plugs** | XT60 + 12-14 AWG Silicone Wire | 1 | High-current power distribution from battery to motors. | - |
| **Cables & Plugs** | Dupont / JST Wires (24-26 AWG) | 1 | Signal lines and data connections (UART, TX/RX, I2C). | - |
| **Enclosure** | IP65/IP67 Plastic Junction Box | 1 | Waterproof housing for the outdoor base station electronics. | - |
| **Navigation** | 8MP IMX219 Binocular Camera | 1 | Camera module used for visual navigation/obstacle detection. | [Link](https://www.aliexpress.com/item/1005006368329357.html?spm=a2g0o.order_list.order_list_main.10.59e71802k666IK) |
| **Navigation** | BNO085 IMU | 1 | 9-axis motion sensor for accurate heading and odometry. | [Link](https://www.aliexpress.com/item/1005008036466921.html) |
| **Logic** | ESP32 Microcontroller | 2 | Low-level hardware controller (VESC communication & sensors). | [Link](https://www.aliexpress.com/item/1005009127564554.html) |
| **Logic** | SN65HVD230 CAN Communication Module | 3 | ESP TWAI Can bus converter. | [Link](https://www.aliexpress.com/item/1005009260778505.html) |
| **Logic** | Radxa Dragon Q6A | 1 | The central brain running ROS 2, Nav, video processing and yolo image recognition | [link](https://www.aliexpress.com/item/1005010224206962.html?spm=a2g0o.order_list.order_list_main.5.59e71802k666IK) |
| **Tools / Test** | CP2102 USB-to-UART Adapter | 1 | Used for initial PC configuration of GPS and LoRa modules. | [Link](https://www.aliexpress.com/item/1005008880984585.html) |

### Hardware Selection Notes

1. Storage (SD Card Warning): An A2/U3 MicroSD card can be used for initial testing, but it is prone to I/O bottlenecks and filesystem corruption during sudden power cuts or heavy Docker/ROS 2 logging.

2. Recommended Storage: An NVMe SSD or eMMC module is strongly recommended for long-term stability and reliability.

3. Main Brain (SBC): The Radxa Dragon Q6A was selected due to its integrated M.2 slot and dedicated NPU for AI offloading.

4. Architecture Alternative: A small Mini PC (e.g., Intel N100) or an SBC with integrated M.2 is preferred over a Raspberry Pi setup, as the Pi requires too many add-on HATs (for NVMe, CAN-bus, etc.), increasing wiring clutter and failure points.

---

## 2. System Diagrams

### 🔌 Power Distribution (Power Bus)
```text
=================================================================================
                            POWER DISTRIBUTION (POWER BUS)
=================================================================================

  [ 6S LiPo Battery (22.2V nominal / 25.2V full) ]
               │
               ▼
      [ Daly 6S BMS (60A) ]
               │
               ▼
      [ 40A Main Fuse ]
               │
      ┌────────┴────────────────────────┬─────────────────────────────────┐
      │ (22.2V Main Bus)                │                                 │
      ▼                                 ▼                                 ▼
 [ Autoro Dual ESC ]          [ Automotive Relay / E-Stop ]     [ Optional 3A-5A Fuse ]
 (Drive Motors L + R)                   │                                 │
                                        ▼                         ┌───────┴──────────────┐
                              [ Autoro Single ESC ]               ▼                      ▼
                              (Mower Motor)               [ 5vdc converter ]       [ 5vdc converter ]
                                                           (For Radxa Dragon Q6A)     (Electronics)
                                                                  │                      │
                                                                  ▼                      ▼
                                                          [ Radxa Dragon Q6A (5V) ]   [ ESP32/Sens ]
```

### 🔀 Data & Signal Flow
```text
=================================================================================
                      DATA & SIGNAL FLOW (ROS 2 & SENSORS)
=================================================================================

 BASE STATION (Stationary in garden/house):
 [ 230V -> 5V ] ──> [ Quectel LC29H (BS) ] ──> [ E32 LoRa Tx ] ──( 868 MHz Radio )──┐
                          │                                                       │
                     (Harxon Ant.)                                                │
                                                                                  │
──────────────────────────────────────────────────────────────────────────────────│
 ROVER / ROBOT:                                                                   │
                     (Harxon Ant.)                                                │
                          │                                                       │
 [ EBYTE E32 LoRa Rx ] ───┴──> [ Quectel LC29H (DA) ]                             │
                                       │                                          │
                                  (USB / NMEA)                                    │
                                       ▼                                          │
 [ Camera IMX219 ] ──(CSI Cable)──> [ Radxa Dragon Q6A ] <──────────────────────┘
 [ BNO085 IMU ] ───────(I2C - Pin 3,5)─>   (ROS 2 / Nav2)
 [ 2x VL53L5X ToF ] ───(I2C + XSHUT)──>      │
                                             │ (USB Serial - micro-ROS @ 921600 baud)
                                             ▼
                                    [ ESP32 Drive MCU ]
                                             │
                                       (CAN-bus / TWAI)
                                             │
                                ┌────────────┴────────────┐
                                ▼                         ▼
                       [ Autoro Dual ESC ]       [ Autoro Single ESC ]
                       (Wheels L+R Encoder)       (Mower Telemetry)
```

---

## 3. Hardware Wiring Reference & Pinouts

### ESP32 to VESC (CAN-bus via SN65HVD230 Transceiver 3.3V)
*   `ESP32 3.3V`  -> `Transceiver VCC`
*   `ESP32 GND`   -> `Transceiver GND`
*   `ESP32 GPIO 5`-> `Transceiver TX`
*   `ESP32 GPIO 4`-> `Transceiver RX`
*   `Transceiver CAN H & L` -> `VESC 1` -> `VESC 2` *(Daisy chained)*

### Radxa Dragon Q6A to USB Devices
*   `8MP IMX219 Binocular Camera` -> `MIPI CSI`
*   `ESP32` -> `USB 2.0 Port`
